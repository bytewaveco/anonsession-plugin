# Auth Provider Integration Patterns

AnonSession runs beside your existing auth provider without calling it or changing your login UI. Read this file when wiring `resolve()` and `claim()` for a specific provider.

## Shared client helper (`lib/guest.ts`)

```ts
import { createAnonSessionClient } from "anonsession/client";

const storageKey = "guest.refresh";
export const guest = createAnonSessionClient({
  publishableKey: process.env.NEXT_PUBLIC_ANONSESSION_PK!,
  storageKey,
});

let claim: Promise<void> | undefined;
export function claimGuest() {
  if (!localStorage.getItem(storageKey)) return;
  claim ??= redeem().finally(() => {
    claim = undefined;
  });
  return claim;
}

async function redeem() {
  const handoff = await guest.startHandoff();
  for (let attempt = 0; attempt < 3; attempt++) {
    const response = await fetch("/api/claim-guest", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ claimCode: handoff.claimCode }),
    });
    if (response.ok) {
      await guest.pollHandoff(handoff);
      return;
    }
    await new Promise((done) => setTimeout(done, 500 * 2 ** attempt));
  }
  throw new Error("The guest session was not claimed");
}
```

## Shared server helper (`lib/anon.ts`)

```ts
import { createAnonSession } from "anonsession/server";
import { moveOwner } from "./owners";

export const anon = createAnonSession({
  projectId: process.env.ANONSESSION_PROJECT_ID!,
  secretKey: process.env.ANONSESSION_SECRET_KEY!,
  webhookSecret: process.env.ANONSESSION_WEBHOOK_SECRET,
  // First claim for an account that already created rows under its provider userId:
  onPromote: ({ userId, principalId }) => moveOwner(userId, principalId),
  // Returning account that already has a linked prn_... principal:
  onMerge: ({ fromPrincipalId, toPrincipalId }) =>
    moveOwner(fromPrincipalId, toPrincipalId),
});
```

Make `moveOwner(from, to)` transactional and idempotent (e.g., `INSERT ... ON CONFLICT DO UPDATE` + `DELETE` for unique-keyed tables like carts, `UPDATE ... SET owner_id = $to WHERE owner_id = $from` for drafts).

## WorkOS AuthKit (`provider: "workos"`)

- Resolve in API routes:
  ```ts
  import { withAuth } from "@workos-inc/authkit-nextjs";
  const { user } = await withAuth();
  const owner = await anon.resolve(request, user ? { provider: "workos", userId: user.id } : null);
  ```
- Claim route (`POST /api/claim-guest`): verify `Sec-Fetch-Site === "same-origin"`, require `user` from `withAuth()`, call `anon.claim(null, { provider: "workos", userId: user.id, claimCode })`.
- Client trigger: inside `AuthKitProvider`, call `claimGuest()` in `useEffect` when `user` becomes truthy.

## Clerk (`provider: "clerk"`)

- **Critical gotcha:** Clerk inspects the `Authorization` header before its session cookie. Only attach `Authorization: Bearer <guestToken>` when `!isSignedIn`.
- Ensure `clerkMiddleware()` runs on your API routes and does **not** call `auth.protect()` on routes that allow guests.
- Resolve in API routes:
  ```ts
  import { auth } from "@clerk/nextjs/server";
  const { userId } = await auth();
  const owner = await anon.resolve(request, userId ? { provider: "clerk", userId } : null);
  ```
- Claim trigger: inside `ClerkProvider`, watch `useAuth().isSignedIn` and call `claimGuest()`.

## Auth.js / NextAuth v5 (`provider: "authjs"` or `account.provider`)

- **Critical gotcha:** Without a database adapter, NextAuth v5 assigns a random `user.id` on each sign-in. Persist `account.provider` and `account.providerAccountId` in the `jwt` callback and expose `session.account = { provider, userId }` in the `session` callback.
- With a database adapter, `user.id` is stable — pass `{ provider: "authjs", userId: session.user.id }`.

## Better Auth, Auth0, Supabase, Firebase, or Custom OIDC

- **Better Auth:** `provider: "better-auth"`, `userId: session.user.id`.
- **Auth0:** `provider: "auth0"`, `userId: session.user.sub`.
- **Supabase:** `provider: "supabase"`, `userId: user.id`.
- **Firebase:** `provider: "firebase"`, `userId: decodedToken.uid`.
- **Multi-tenant / self-hosted issuers:** scope the slug to the issuer (`keycloak:acme`, `authentik:prod`).

## Guest-only / No Auth Yet

Pass `null` to `anon.resolve(request, null)` (or call `anon.verifyRequest(request)`). When you add an auth provider later, existing `prn_...` rows stay intact — `promoted` accounts keep the exact same `principalId`.
