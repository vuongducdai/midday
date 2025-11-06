# Session Management Documentation

This document describes how the Midday application manages user authentication and signed-in sessions.

## Overview

Midday uses **Supabase Auth** as its primary authentication provider, leveraging server-side rendering (SSR) capabilities for secure session management. The authentication system supports multiple sign-in methods including OAuth providers (Google, GitHub, Apple) and email-based OTP (One-Time Password).

## Table of Contents

- [Architecture](#architecture)
- [Session Storage](#session-storage)
- [Authentication Flow](#authentication-flow)
- [Route Protection](#route-protection)
- [Session Lifecycle](#session-lifecycle)
- [API Authentication](#api-authentication)
- [Multi-Factor Authentication](#multi-factor-authentication)
- [Security Features](#security-features)

## Architecture

### Core Technologies

- **Authentication Provider**: Supabase Auth with `@supabase/ssr` for server-side support
- **Framework**: Next.js 15 with App Router
- **Session Storage**: Secure HTTP-only cookies
- **JWT Verification**: `jose` library for token validation
- **API Framework**: Hono (REST API) and tRPC (type-safe RPC)

### Key Packages

```
├── packages/supabase/          # Supabase client and utilities
│   ├── src/client/
│   │   ├── client.ts          # Browser client
│   │   ├── server.ts          # Server client (SSR)
│   │   └── middleware.ts      # Session refresh middleware
│   └── src/queries/
│       └── cached-queries.ts  # Session retrieval with caching
```

## Session Storage

### Cookie-Based Authentication

Sessions are stored using secure HTTP-only cookies managed by Supabase SSR. The cookie handlers are configured in `packages/supabase/src/client/middleware.ts`:

```typescript
cookies: {
  get(name: string) {
    return request.cookies.get(name)?.value;
  },
  set(name: string, value: string, options) {
    request.cookies.set({ name, value, ...options });
    response.cookies.set({ name, value, ...options });
  },
  remove(name: string, options) {
    request.cookies.set({ name, value: "", ...options });
    response.cookies.set({ name, value: "", ...options });
  }
}
```

### Session Data Structure

Each session contains:
- `access_token`: JWT access token for API authentication
- `refresh_token`: Token used for automatic session renewal
- `user`: User object with metadata (id, email, full_name, etc.)
- `expires_at`: Token expiration timestamp

### Additional Application Cookies

Located in `apps/dashboard/src/utils/constants.ts`:
- `preferred-signin-provider`: Remembers user's preferred OAuth provider
- `mfa-setup-visited`: Tracks MFA setup prompt state
- `tracking-consent`: User's analytics consent preference

## Authentication Flow

### Sign-In Methods

#### 1. OAuth Sign-In (Google, GitHub, Apple)

**Components:**
- `apps/dashboard/src/components/google-sign-in.tsx`
- `apps/dashboard/src/components/github-sign-in.tsx`
- `apps/dashboard/src/components/apple-sign-in.tsx`

**Flow:**
```
1. User clicks OAuth provider button
   → supabase.auth.signInWithOAuth({ provider, options })

2. Redirect to provider's authentication page

3. Provider redirects back to /api/auth/callback with auth code

4. Callback handler exchanges code for session
   → supabase.auth.exchangeCodeForSession(code)

5. Session established and cookies set
```

#### 2. Email OTP Sign-In

**Component:** `apps/dashboard/src/components/otp-sign-in.tsx`

**Flow:**
```
1. User enters email address
   → supabase.auth.signInWithOtp({ email })

2. User receives OTP code via email

3. User enters OTP code
   → verifyOtpAction({ email, token, type: "email" })

4. Session established after verification
```

### Authentication Callback

**Location:** `apps/dashboard/src/app/api/auth/callback/route.ts`

After successful authentication, the callback handler:

1. **Exchanges code for session**
   ```typescript
   await supabase.auth.exchangeCodeForSession(code);
   ```

2. **Verifies session establishment**
   ```typescript
   const { data: { session } } = await getSession();
   ```

3. **Checks team membership**
   ```typescript
   const { count } = await supabase
     .from("users_on_team")
     .select("*", { count: "exact" })
     .eq("user_id", userId);

   if (count === 0) {
     return NextResponse.redirect("/teams/create");
   }
   ```

4. **Redirects to appropriate page** (dashboard or specified return URL)

### Sign-Out

**Component:** `apps/dashboard/src/components/sign-out.tsx`

```typescript
const handleSignOut = async () => {
  await supabase.auth.signOut({ scope: "local" });
  router.push("/login");
};
```

Sign-out clears the session cookies and redirects to the login page.

## Route Protection

### Middleware Configuration

**Location:** `apps/dashboard/src/middleware.ts`

The middleware runs on every request and:

1. **Updates and refreshes the session**
   ```typescript
   const response = await updateSession(request, I18nMiddleware(request));
   ```

2. **Retrieves current session**
   ```typescript
   const supabase = await createClient();
   const { data: { session } } = await supabase.auth.getSession();
   ```

3. **Protects authenticated routes**
   ```typescript
   if (!session && !publicPaths.includes(path)) {
     return NextResponse.redirect(new URL("/login", request.url));
   }
   ```

### Public Routes

The following routes are accessible without authentication:
- `/login` - Login page
- `/verify` - Email verification
- `/all-done` - Completion pages
- `/i/*` - Team invitation links
- `/s/*` - Shareable content links
- `/desktop/search` - Desktop app search

### Route Matcher

```typescript
export const config = {
  matcher: ["/((?!_next/static|_next/image|favicon.ico|api).*)"],
};
```

All routes except static assets and images are checked by middleware.

## Session Lifecycle

### Session Creation

Sessions are created after successful authentication via OAuth or OTP verification. Supabase automatically:
- Generates JWT access and refresh tokens
- Sets secure HTTP-only cookies
- Stores session data in the cookie store

### Session Retrieval

**Location:** `packages/supabase/src/queries/cached-queries.ts`

```typescript
export const getSession = cache(async () => {
  const supabase = await createClient();
  return supabase.auth.getSession();
});
```

Uses React's `cache()` function for per-request deduplication, ensuring session is only fetched once per server request.

### Automatic Token Refresh

**Location:** `packages/supabase/src/client/middleware.ts`

The `updateSession()` function:
- Checks if access token is expired or near expiration
- Automatically refreshes tokens using the refresh token
- Updates cookies with new tokens
- Maintains seamless user experience without re-authentication

### Session Validation

#### Client-Side Validation (Dashboard)

Server components and server actions validate sessions through:
- `getSession()` in server components
- `authActionClient()` middleware in server actions

**Location:** `apps/dashboard/src/actions/safe-action.ts`

```typescript
export const authActionClient = actionClient
  .use(async ({ next, ctx }) => {
    const user = await getCurrentUser();
    const supabase = await createClient();

    if (!user.data?.id) {
      throw new Error("Unauthorized");
    }

    return next({
      ctx: { user: user.data, supabase },
    });
  });
```

#### Server-Side Validation (API)

**Location:** `apps/api/src/utils/auth.ts`

JWT tokens are verified using the Supabase JWT secret:

```typescript
export async function verifyAccessToken(accessToken?: string): Promise<Session | null> {
  const { payload } = await jwtVerify(
    accessToken,
    new TextEncoder().encode(process.env.SUPABASE_JWT_SECRET),
  );
  return payload as Session;
}
```

## API Authentication

The application supports multiple API authentication methods:

### 1. Session-Based Authentication (Dashboard → API)

**Location:** `apps/dashboard/src/trpc/server.tsx`

tRPC calls from the dashboard include the session token:

```typescript
const session = await getSession();
headers.set("Authorization", `Bearer ${session?.access_token}`);
```

### 2. API Key Authentication

**Location:** `apps/api/src/rest/middleware/auth.ts`

For external API access, API keys are validated:

```typescript
const keyHash = hash(token); // Token starts with "mid_"
let apiKey = await apiKeyCache.get(keyHash);

if (!apiKey) {
  apiKey = await getApiKeyByToken(db, keyHash);
  await apiKeyCache.set(keyHash, apiKey);
}
```

Features:
- API keys are hashed before storage
- Results are cached for performance
- Last used timestamp is tracked
- Keys are scoped to specific teams

### 3. OAuth Access Tokens

**Location:** `packages/db/src/queries/oauth-flow.ts`

For OAuth integrations:

```typescript
// Token starts with "mid_access_token_"
const tokenData = await validateAccessToken(db, token);
```

Returns:
- Team ID
- User information
- OAuth application details
- Granted scopes

### Authorization Header Format

```
Authorization: Bearer {token}
```

Where token can be:
- Supabase session access token (from authenticated users)
- API key (starting with `mid_`)
- OAuth access token (starting with `mid_access_token_`)

## Multi-Factor Authentication

### MFA Enforcement

**Location:** `apps/dashboard/src/middleware.ts`

After initial sign-in, middleware checks MFA requirement:

```typescript
const { data: mfaData } = await supabase.auth.mfa.getAuthenticatorAssuranceLevel();

if (mfaData?.nextLevel === "aal2" &&
    mfaData.nextLevel !== mfaData.currentLevel) {
  return NextResponse.redirect(new URL("/mfa/verify", request.url));
}
```

### MFA Verification

**Location:** `apps/dashboard/src/actions/mfa-verify-action.ts`

```typescript
const { data } = await supabase.auth.mfa.verify({
  factorId,
  challengeId,
  code,
});
```

MFA uses Authenticator Assurance Levels (AAL):
- **AAL1**: Single-factor authentication (password/OAuth)
- **AAL2**: Multi-factor authentication verified

## Security Features

### 1. Secure Cookie Configuration

- **HTTP-Only**: Cookies are not accessible via JavaScript
- **Secure**: Cookies are only transmitted over HTTPS in production
- **SameSite**: CSRF protection via SameSite cookie attribute
- **Path and Domain**: Scoped appropriately for the application

### 2. Token Security

- **JWT Signing**: All tokens signed with `SUPABASE_JWT_SECRET`
- **Short-lived Access Tokens**: Tokens expire and require refresh
- **Automatic Rotation**: Refresh tokens automatically rotated
- **Server-Side Verification**: All tokens verified server-side

### 3. API Security

- **Timing-Safe Comparison**: OAuth secrets validated without timing leaks
- **Rate Limiting**: Hono rate limiter middleware available
- **CORS Configuration**: Controlled cross-origin access
- **API Key Hashing**: API keys hashed before storage

### 4. Request Caching

```typescript
export const getSession = cache(async () => {
  const supabase = await createClient();
  return supabase.auth.getSession();
});
```

React's `cache()` ensures:
- Session fetched only once per request
- Prevents redundant database queries
- Improves performance while maintaining security

## Environment Variables

Required environment variables for session management:

```bash
# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
NEXT_PUBLIC_SUPABASE_ID=your-project-id
SUPABASE_SERVICE_KEY=your-service-key
SUPABASE_JWT_SECRET=your-jwt-secret
```

## File Reference

### Session Management Core Files

| File | Purpose |
|------|---------|
| `packages/supabase/src/client/server.ts` | Server-side Supabase client with cookie management |
| `packages/supabase/src/client/client.ts` | Browser-side Supabase client |
| `packages/supabase/src/client/middleware.ts` | Session update and refresh logic |
| `packages/supabase/src/queries/cached-queries.ts` | Cached session retrieval |
| `apps/dashboard/src/middleware.ts` | Route protection and MFA enforcement |
| `apps/dashboard/src/app/api/auth/callback/route.ts` | OAuth callback handler |
| `apps/dashboard/src/actions/safe-action.ts` | Server action authentication middleware |
| `apps/api/src/rest/middleware/auth.ts` | REST API authentication middleware |
| `apps/api/src/utils/auth.ts` | JWT verification utilities |

### Authentication Components

| Component | Location |
|-----------|----------|
| Google Sign-In | `apps/dashboard/src/components/google-sign-in.tsx` |
| GitHub Sign-In | `apps/dashboard/src/components/github-sign-in.tsx` |
| Apple Sign-In | `apps/dashboard/src/components/apple-sign-in.tsx` |
| OTP Sign-In | `apps/dashboard/src/components/otp-sign-in.tsx` |
| Sign Out | `apps/dashboard/src/components/sign-out.tsx` |

## User Data Schema

### Users Table

```typescript
users: {
  Row: {
    id: string;
    email: string | null;
    full_name: string | null;
    avatar_url: string | null;
    timezone: string | null;
    locale: string | null;
    date_format: string | null;
    time_format: number | null;
    week_starts_on_monday: boolean | null;
    timezone_auto_sync: boolean;
    team_id: string | null;
    created_at: string | null;
  }
}
```

### Team Membership

The `users_on_team` table links users to teams:
- Checked during authentication callback
- Determines if new team creation is needed
- Used for team-scoped data access

## Best Practices

### For Developers

1. **Always use server-side session retrieval**
   ```typescript
   const { data: { session } } = await getSession();
   ```

2. **Use authActionClient for protected server actions**
   ```typescript
   export const myAction = authActionClient
     .schema(mySchema)
     .action(async ({ parsedInput, ctx }) => {
       // ctx.user and ctx.supabase are available
     });
   ```

3. **Verify API tokens server-side**
   ```typescript
   const session = await verifyAccessToken(token);
   if (!session) throw new Error("Unauthorized");
   ```

4. **Use cached queries to avoid redundant fetches**
   ```typescript
   import { getSession } from "@midday/supabase/cached-queries";
   ```

5. **Handle session expiration gracefully**
   - Middleware automatically refreshes tokens
   - Always check for null sessions in components

### For Security

1. Never expose `SUPABASE_SERVICE_KEY` in client-side code
2. Always verify JWT tokens server-side for sensitive operations
3. Use API keys with appropriate scopes for external integrations
4. Implement rate limiting on authentication endpoints
5. Monitor failed authentication attempts

## Troubleshooting

### Common Issues

**Session not persisting:**
- Verify cookie settings allow third-party cookies (if applicable)
- Check that `NEXT_PUBLIC_SUPABASE_URL` is correctly set
- Ensure middleware is running on all protected routes

**Token expiration errors:**
- Middleware should automatically refresh tokens
- Check that `updateSession()` is called in middleware
- Verify refresh token is present in cookies

**Unauthorized errors in API:**
- Confirm `Authorization` header is being sent
- Verify JWT secret matches between dashboard and API
- Check token hasn't been revoked or expired

**MFA redirect loop:**
- Ensure MFA is properly configured in Supabase
- Check `mfa-setup-visited` cookie is being set
- Verify AAL levels are correctly evaluated

## Additional Resources

- [Supabase Auth Documentation](https://supabase.com/docs/guides/auth)
- [Supabase SSR Guide](https://supabase.com/docs/guides/auth/server-side/overview)
- [Next.js Middleware Documentation](https://nextjs.org/docs/app/building-your-application/routing/middleware)
- [JWT Best Practices](https://datatracker.ietf.org/doc/html/rfc8725)
