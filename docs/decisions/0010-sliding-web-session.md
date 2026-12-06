# ADR 0010: Sliding Web session

Status: proposed for V1-060.

The Web provides five days of inactivity after the most recent foreground
return or trusted interaction. It retains OIDC user state in browser storage
scoped to the Web origin so a person can close and reopen their browser. The
OIDC authorization transaction remains tab-scoped. The adapter exposes identity
metadata to UI code and gives access tokens only to the scoped API clients.

Keycloak remains the authority for access and revocation and rotates each
refresh token. The Web client uses a one-hour access token. The Web uses
the token's expiry reported by its OIDC library and renews on actual use only
after expiry. It shares concurrent renewal requests in a tab and uses Web
Locks across tabs. Background reads can use a valid access token while the
inactivity window is open. They never renew or extend it.

The local CareerOS realm allows five days and one hour of SSO inactivity
so keystrokes or navigation during a still-valid access token cannot shorten
the Web deadline. The realm default access token remains five minutes. It gives a single
SSO session a one-year maximum because this Keycloak version falls back to its
default maximum when configured with zero. User sign-out ends the browser
session across tabs and requests Keycloak logout. A denied renewal ends local
access. Temporary provider failure keeps the stored session available for a
later retry.

Update the realm policy before deploying the Web image. Browser sessions already
stored only in a tab may have to sign in once to establish the persistent session.
Executable business coverage is tracked by BR-ACC-007.
