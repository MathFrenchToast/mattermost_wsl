✅ Assumptions (confirmed / required)

Mattermost Enterprise (Professional) licence active

Keycloak already deployed and reachable

You now have:

✅ 2 System Admins

✅ ≥1 local (non-SSO) admin

Mattermost version: recent (7.x / 8.x UI)

Goal:

Central auth via Keycloak

Delegated governance (trusted animators manage invites)

No accidental lock-out

If any of this is false → stop here. Otherwise, proceed.

Phase 0 — Enterprise-specific baseline (do this first)
0.1 Lock down what should NEVER be delegated

Even in Enterprise:

System Admin

❌ Do NOT manage via SSO

❌ Do NOT sync from IdP

✅ Manual only

This is straight from Mattermost Enterprise best practice.

0.2 Decide where authority lives (important)

With Enterprise, you have three layers of governance:

Layer	Tool	Recommendation
Authentication	Keycloak	Yes
Authorization (teams/channels)	Mattermost	Yes
Global admin power	Mattermost	Manual

➡️ Keycloak ≠ source of truth for permissions
Keycloak = who you are
Mattermost = what you can do

This avoids complexity and is 100% supported.

Phase 1 — Keycloak client (Enterprise-safe configuration)
1.1 Create OIDC client in Keycloak

Client type: OpenID Connect
Client ID: mattermost

Settings (important)

Client authentication: ✅ ON

Standard flow: ✅ ON

Implicit flow: ❌ OFF

Direct access grants: ❌ OFF

Service accounts: ❌ OFF

Authorization: ❌ OFF

This matches Mattermost’s official OIDC expectation.

1.2 Redirect URIs (exact)
https://community.thesufficiencylab.org/login/openid/complete
https://community.thesufficiencylab.org/signup/openid/complete


No wildcards. Enterprise docs recommend explicit URIs.

1.3 Scopes & claims

Ensure these standard claims are present:

email

preferred_username

given_name

family_name

Do not add custom claims yet.

Phase 2 — Mattermost OpenID Connect (Enterprise UI)

Go to System Console → Authentication → OpenID Connect

2.1 Enable OIDC

OpenID Connect: ✅ ON

2.2 Configuration (reviewed)
Field	Value
Discovery Endpoint	https://auth.thesufficiencylab.org/realms/<realm>/.well-known/openid-configuration
Client ID	mattermost
Client Secret	(from KC)
Scope	openid profile email
Username Attribute	preferred_username
Email Attribute	email
First Name Attribute	given_name
Last Name Attribute	family_name
2.3 Enterprise-specific toggles

❌ Enforce SSO = OFF

❌ Disable Email Login = OFF

❌ Disable Guest Accounts = as you prefer (not relevant yet)

Save.

Phase 3 — Controlled SSO testing (Enterprise discipline)
3.1 Create a test user (recommended method)

Use Mattermost invitation, not signup:

Invite user via email

Accept invite

Choose “Login with OpenID”

This is the supported Enterprise flow.

3.2 Validate behavior

Confirm:

User auto-provisions on first login

Email matches KC

Username stable

User joins the correct team

No elevated permissions

If anything is wrong → fix before continuing.

Phase 4 — Invitations & trusted animators (Enterprise-grade)

This is where Enterprise really matters.

4.1 Invitations policy

System Console → User Management → Invitations

Recommended:

❌ Members can invite: OFF

✅ Team Admins can invite: ON

❌ Guests invite others: OFF

4.2 Delegate power safely

Promote trusted people to:

Team Admin (preferred)

Can invite

Can manage channels

Cannot break the system

Avoid mass Channel Admin unless needed.

This satisfies WSL’s requirement without touching Keycloak roles.

Phase 5 — Only when everything is boring and stable
Optional hardening steps (later)

Enforce SSO

Disable email login

Map KC groups → MM teams (Enterprise supports it, but it adds coupling)

Session lifetime alignment KC ↔ MM

SCIM (only if you really need lifecycle automation)

⚠️ None of these are required for launch.

What changed compared to my earlier steps (important)

✔ Adjusted for Enterprise governance model
✔ Removed assumptions about signup flows
✔ Invitations are now the primary mechanism
✔ Explicitly excluded system admin from IdP control
✔ Aligned with current MM UI & docs

Recommended next action (concrete)

👉 Next safest step:
Open your GitHub configuration.md in canvas and refactor it so it reflects:

Enterprise assumptions

Invitations-first model

Clear “DO NOT Enforce SSO until…” warnings

If you want, say “open the doc and align it” and I’ll do a proper Enterprise-grade rewrite with callouts and checkpoints.