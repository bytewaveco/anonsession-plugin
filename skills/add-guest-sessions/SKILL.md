---
name: add-guest-sessions
description: Add anonymous guest sessions and progressive account upgrades to an application using AnonSession. Use when the user asks to add guest sessions, anonymous users, try-before-signup drafts/carts, or agent-to-human claim handoffs alongside WorkOS, Clerk, Auth0, Better Auth, Auth.js, Supabase, Firebase, custom auth, or no auth.
when-to-use: "Adding guest sessions, anonymous users, try-before-signup flows, or AnonSession SDK integration to an app."
user-invocable: true
metadata:
  author: "Bytewave"
  short-description: "Wire AnonSession guest sessions and account upgrades"
---

# Add Guest Sessions with AnonSession

Add try-before-signup guest sessions (`prn_...`) to the current repository without replacing its existing authentication provider.

## 1. Inspect the codebase first

Detect before writing code:
1. **Language / runtime & framework** (TypeScript/Next.js/Nuxt/SvelteKit/Express/Hono, Python/FastAPI/Django/Flask, Rust/Axum, Go, Ruby/Rails, Java, Kotlin, C#/.NET, PHP/Laravel, Swift, Elixir/Phoenix, Dart/Flutter, C++20).
2. **Existing auth provider**, if any: WorkOS (`@workos-inc/authkit-*`), Clerk (`@clerk/*`), Auth.js (`next-auth` / `@auth/*`), Better Auth (`better-auth`), Auth0 (`@auth0/*`), Supabase (`@supabase/*`), Firebase, custom OIDC/JWT, or none.
3. **Guest-owned tables or state** (drafts, carts, projects, uploads, preferences) and the column storing the owner ID (e.g., `owner_id` or `user_id`).

## 2. Use the AnonSession MCP when available

Use the bundled `anonsession` server for existing account projects. Without an account, use `anonsession-guest` for `get_integration_guide`, `create_project`, and `get_guest_project_status`. If both servers are connected, fetch the guide from the server you're using for the project.

For an account project, use the connected `anonsession` server as follows.
1. Call `get_context` first to inspect available projects, roles, and granted scopes.
2. Call `get_integration_guide` for the exact matching topic (`quickstart`, `browser`, `server`, `claims`, `merge-guest-data`, `clerk-anonymous-users`, `workos-guest-sessions`, `authjs-guest-users`, or any SDK slug such as `python`, `rust`, `go`, etc.).
3. If the user grants `projects:ops:read`, inspect `get_project_settings` to verify `allowed_origins` includes the app's local dev and production origins.
4. If the user asks to add an allowed origin or tune session TTLs and grants `projects:write` + `projects:ops:read`, use `update_project_settings` (two-step confirmation with `idempotency_key`).
5. Never ask the user to paste `sk_...` or `whsec_...` into chat. Reference `ANONSESSION_PROJECT_ID`, `ANONSESSION_SECRET_KEY`, `ANONSESSION_WEBHOOK_SECRET`, and public `ANONSESSION_PK` (e.g., `NEXT_PUBLIC_ANONSESSION_PK` / `NUXT_PUBLIC_ANONSESSION_PK`) via environment variables.

If the user does not have an AnonSession account yet, connect to the unauthenticated **Guest MCP** at `https://anonsession.com/mcp/guest` (or `POST https://manage.anonsession.com/guest/projects`) and call `create_project` to get a sandboxed claimable guest project (100 sessions, 7-day expiry), a `publishable_key`, and a `claim_url` (`https://anonsession.com/dashboard/#claim=...`) for the user to claim later with zero key changes. `secret_key` is `null` by default. Pass `include_secret_key: true` only when you will write it straight to a server-side env file, because it is shown once and enters your context.

If the MCP is not connected, read the bundled references instead:
- Auth provider integration patterns: [references/providers.md](references/providers.md)
- All 13 official SDK packages and snippets: [references/sdks.md](references/sdks.md)

## 3. Wire the four pieces

1. **Install the official SDK** for the repository's language (see [references/sdks.md](references/sdks.md)).
2. **Client guest helper** (browser, mobile, CLI, or agent):
   - Use `createAnonSessionClient({ publishableKey })` (`anonsession/client` in TypeScript).
   - Call `ensureSession()` before the first guest write, and `getAccessToken()` before API calls.
   - Send `Authorization: Bearer <accessToken>` **only while the user is signed out** (critical for Clerk and avoids overriding provider cookies).
3. **Server resolver & verifier**:
   - Create one shared `createAnonSession({ projectId, secretKey, webhookSecret, onPromote, onMerge })` instance so JWKS public keys stay cached locally (zero network call per request).
   - On routes that accept both guests and signed-in users, call `anon.resolve(request, user ? { provider, userId } : null)` and scope reads/writes by `actor.principalId`.
   - Use one exact, case-sensitive `provider` slug everywhere (e.g. `workos`, `clerk`, `auth0`, `better-auth`, `authjs`, `supabase`). Name the system that issued `userId` (Google via Clerk is `"clerk"`, not `"google"`).
4. **Account claim & idempotent data merge**:
   - Add a same-origin claim endpoint (`POST /api/claim-guest`) that verifies the signed-in provider session, checks `Sec-Fetch-Site === "same-origin"` (or CSRF token), and calls `anon.claim(null, { provider, userId, claimCode })` (or embedded cookie claim if using `transport: "cookie"` behind a same-site proxy).
   - After sign-in completes in the UI, call `startHandoff()` → `POST /api/claim-guest` (with retries using the same `claimCode`) → `pollHandoff(handoff)` to clear local guest credentials.
   - The client stops after a claim. If sign-out does not reload the page, call `if (guest.isClaimed()) await guest.reset()` before you start a new guest. The check keeps the work of a guest whose claim failed.
   - Implement **idempotent** `onPromote` (moves any pre-existing rows saved under `userId` to `principalId`) and `onMerge` (moves guest rows from `fromPrincipalId` to `toPrincipalId`, handling unique key conflicts safely so retries never duplicate or fail).

## 4. Security invariants (never violate)

- **Never put `ANONSESSION_SECRET_KEY` (`sk_...`) or `ANONSESSION_WEBHOOK_SECRET` (`whsec_...`) in client bundles, browser storage, or `NEXT_PUBLIC_*` / `VITE_*` / `NUXT_PUBLIC_*` env vars.**
- **Never store JWTs in `as_refresh` cookies.** In cookie mode, `as_refresh` holds only the 32-byte opaque refresh token.
- **Always verify webhooks against raw unparsed request bytes** (`request.text()` / `await request.body()`) via `verifyWebhookSignature` or `handleWebhook`.
- **Never trust a client-supplied `principalId` or `userId`.** Always derive the guest ID from `anon.verifyRequest()` / `anon.resolve()` and the user ID from the verified server auth session.

## 5. Verify before finishing

1. Add the required env vars to `.env.example` (never `.env` with real secrets).
2. Run the project's typecheck, build, and test suite.
3. Verify the guest flow end-to-end: signed-out write saves under `prn_...` → sign-in triggers `/api/claim-guest` → existing guest rows remain accessible under the signed-in account (and merge cleanly if the account already existed) → sign-out starts a new, empty guest.
