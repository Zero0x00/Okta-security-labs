# Lab 02 — OIDC + OAuth 2.0 (Authorization Code + PKCE, reading a JWT)

> Build an OIDC app in Okta, run a real **Authorization Code + PKCE** flow, **debug three
> back-to-back failures** (empty policy → missing rule → DPoP), then decode both the
> **id_token** and **access_token** and contrast them against the SAML assertion from Lab 1.
> By the end you can read any JWT cold and explain exactly how OIDC differs from SAML.

**Stack:** Okta Integrator Free Plan · [oidcdebugger.com](https://oidcdebugger.com) (OIDC client / echo relying party) · a JWT decoder (decode locally — don't paste live tokens into a hosted site)

**Time:** ~60 min (incl. 3 real debugging detours) · **Level:** foundational → intermediate

---

## Why this lab

OIDC is the modern login protocol — it's what you reach for over SAML on anything new. But the
value here isn't the happy path; it's that a brand-new app threw **three different `access_denied`
/ error pages in a row**, each a real-world ticket type. Debugging those *is* the hands-on skill
an IAM/security engineer is hired for. This lab keeps every failure in, with the fix and the
interview framing for each.

## Learning outcomes

After this lab you can:

- Stand up an OIDC **SPA (public client)** in Okta and explain why that forces PKCE.
- Narrate the full **Authorization Code + PKCE** dance (code_challenge → code → code_verifier).
- Debug the **three OIDC policy gates** (App Auth → Global Session → **Authorization Server Access Policy**).
- Explain **DPoP** (sender-constrained tokens) and when `token_type` is `Bearer` vs `DPoP`.
- Read any JWT in 60 seconds and verify its signature against the **JWKS** endpoint.
- Explain the **id_token vs access_token** split via the `aud` claim (the #1 OIDC interview trap).
- Explain the **two-session model** (IdP session vs app/SP session) that underpins all SSO.
- Map every OIDC claim back to its SAML equivalent.

---

## Prerequisites

1. **Okta Integrator Free Plan** (same org as Lab 1).
2. **[oidcdebugger.com](https://oidcdebugger.com)** — builds the `/authorize` request, generates the PKCE pair, catches the `code`, and does the token exchange in-browser. The OIDC analogue of SAML-tracer.
3. A **JWT decoder** — decode locally (`cut` + `base64`) rather than pasting a live token into a hosted site.

---

## Part 1 — Build the OIDC app

**Admin Console → Applications → Create App Integration → OIDC - OpenID Connect → Single-Page Application (SPA).**

> **Why SPA?** A SPA is a *public client* — it can't keep a secret — so Okta **forces PKCE**. That's
> exactly the modern flow you want to demonstrate. (A "Web" app would get a client secret; a SPA gets none.)

| Field | Value | Becomes |
|---|---|---|
| App name | `Lab-OIDC` | — |
| Grant type | **Authorization Code** (PKCE auto-on) | the `code` flow |
| Sign-in redirect URI | `https://oidcdebugger.com/debug` | where the `code` returns |
| Assignments | assign to yourself | (gate 1 below) |

From the **General** tab, grab the **Client ID** (e.g. `0oa1bclz…`). Say this in an interview: **a
Client ID is not a secret** — it's public by design; a SPA has *no* client secret, which is the whole
reason PKCE exists.

Your issuer is `https://<your-org>.okta.com/oauth2/default`.

---

## Part 2 — The three-gate debugging chain (the heart of this lab)

A brand-new app failed three times. Each failure is a different gate. **OIDC token issuance passes
three policy gates** (SAML had only two):

1. **App Authentication Policy** — can this user sign in to the app?
2. **Global Session Policy** — establish the Okta session.
3. **Authorization Server Access Policy** — can *this client* mint a token for *these scopes*? ← **new in OIDC, no SAML equivalent.**

### Failure #1 + #2 — "Policy evaluation failed" (`access_denied`)

![Policy evaluation failed — 400](screenshots/02-policy-eval-failed-400.webp)

The `/oauth2/default` server evaluated *"should this client get a token?"* and found **no rule that says yes**.

![Access policy with no rule](screenshots/01-access-policy-no-rule.webp)

Two root causes, in order:
- **The app wasn't assigned to the user** (the access-policy rule's default condition is "user is assigned the app").
- **A client belongs to exactly one access policy.** Creating a custom policy scoped to `Lab-OIDC`
  silently **pulled it out of the Default Policy**, and the custom policy had **zero rules**. **A policy
  with no matching rule denies by default.**

**The System Log proves where it broke.** The `policy.evaluate_sign_on` event shows:

```
outcome.result: "ALLOW"   reason: "...resulted in AUTHENTICATED"
authMethodFirstType: "webauthn"
```

You **authenticated successfully** (gates 1 + 2 green) — yet the browser still got a 400. The failure
is at **gate 3**, the token endpoint, which runs *after* sign-on. **Exact parallel to Lab 1:** the
System Log shows success, but the thing downstream still rejects.

**Fix — add a rule** to the access policy:

![Access policy with the oidc rule added](screenshots/03-access-policy-rule-added.webp)

Access Policies → Lab-OIDC → **Add rule** → IF Grant type = **Authorization Code**, user = Any user
assigned the app, scopes = Any → **Create Rule**. (Deleting the custom policy also works — the client
falls back to the Default Policy — but adding the rule is the better muscle.)

### Failure #3 — `invalid_dpop_proof`

![DPoP proof JWT header is missing](screenshots/04-dpop-proof-missing.webp)

> `Error: invalid_dpop_proof — "The DPoP proof JWT header is missing."`

The flow now works through step 1 (code returned, state matches) but the **token exchange** fails.
The SPA has **DPoP required**, and oidcdebugger can't satisfy it.

**DPoP = Demonstrating Proof-of-Possession (RFC 9449)** — it makes a token **sender-constrained**
instead of **bearer**. When required, every `/token` call must carry a `DPoP:` header = a tiny JWT
signed by a key the client holds. oidcdebugger doesn't generate one → rejected. Okta now defaults
**DPoP ON for SPAs** (public clients = highest theft risk), which is why a new app hit this.

**Fix for the lab:** Applications → Lab-OIDC → **General** → **Proof of possession** → uncheck
*"Require Demonstrating Proof of Possession (DPoP) header in token requests"* → Save.

> **Deliberate lab simplification:** in production you'd **keep DPoP ON** — it's a security win. We
> only disable it because oidcdebugger can't produce the proof.

---

## Part 3 — Capture the flow (Authorization Code + PKCE)

In oidcdebugger, set Authorize/Token URIs to your `/oauth2/default/v1/authorize` and `/token`,
Client ID, scope `openid`, response type `code`, and **toggle PKCE ON** (it shows the
`code_verifier` and `code_challenge`). Send Request → authenticate → it exchanges the code for tokens.

![Tokens issued](screenshots/05-tokens-issued.webp)

**The two legs of the dance (narrate this in interviews):**
1. **`/authorize`** carries the `code_challenge` (= SHA-256 of the verifier) + `state` + `nonce`.
2. **`/token`** POSTs the `code` + the raw `code_verifier`. Okta re-hashes the verifier and checks it
   equals the stored challenge. Match → tokens. **That's PKCE** — a stolen `code` is useless without the verifier.

Result: `token_type=Bearer`, `expires_in=3600`, plus an `access_token` and `id_token` (both JWTs).

---

## Reference — Read ANY JWT in 60 seconds

A JWT is three base64url parts: **`header.payload.signature`**. Decode locally:

```bash
echo "$TOKEN" | cut -d. -f1 | base64 -d 2>/dev/null | python3 -m json.tool   # header
echo "$TOKEN" | cut -d. -f2 | base64 -d 2>/dev/null | python3 -m json.tool   # payload
```

7 things, header then payload:

| # | Field | Where | Means |
|---|---|---|---|
| 1 | `alg` | header | signing alg — must be **`RS256`**, never `none` (the classic JWT attack) |
| 2 | `kid` | header | which key signed it → matched at the **JWKS** endpoint |
| 3 | `iss` | payload | issuer — must equal your `/oauth2/default` |
| 4 | `aud` | payload | audience — **id_token `aud` = Client ID**; access_token `aud` = the API |
| 5 | `sub` | payload | the user |
| 6 | `exp` / `iat` | payload | expiry / issued-at |
| 7 | `nonce` | payload (id_token) | must equal the nonce you sent → replay/injection defense |

---

## Part 4 — The two tokens, decoded

Both are JWTs, `RS256`, **signature verified** against the JWKS public key.

### access_token
![access_token decoded](screenshots/06-access-token-decoded.webp)

```
jti: "AT.…"                  ← "AT." = Access Token (Okta convention)
iss: …/oauth2/default
aud: "api://default"         ← FOR the API / resource server
cid: "0oa1bclz…"             ← which client got it
uid: "00u1bc9d…"             ← the Okta user ID
sub: "jane.doe@example.com"  ← subject (here the email, from app username mapping)
scp: ["openid"]              ← scopes it's valid for
iat / exp                    ← 3600s apart (1-hour lifetime)
```

### id_token
![id_token decoded](screenshots/07-id-token-decoded.webp)

```
jti: "ID.…"                  ← "ID." = ID Token
iss: …/oauth2/default
aud: "0oa1bclz…"             ← FOR the app (= Client ID)
sub: "00u1bc9d…"             ← the STABLE Okta user ID (not email!)
amr: ["pop","mfa","pwd"]     ← how they authenticated (see below)
nonce: "…"                   ← echoes the nonce you sent → replay defense
at_hash: "…"                 ← a hash of the access_token → binds the two together
auth_time / iat / exp
```

### The one insight that matters most: `aud` differs

| | `aud` | Meaning |
|---|---|---|
| **id_token** | Client ID (`0oa1bclz…`) | **for the app** — proves who logged in |
| **access_token** | `api://default` | **for calling an API** |

**Never send an id_token to an API; never let an API accept an id_token.** You don't argue it — the
`aud` literally won't match. An API that checks `aud == api://default` rejects the id_token on sight.
**id_token = authentication receipt; access_token = API key.**

Two subtleties:
- **`sub` is the Okta user ID, not email.** `id_token.sub` == `access_token.uid` == `00u1bc9d…` — same
  person. Key your user records off the immutable **`sub`**, never email (email is an attribute, not identity).
- **`at_hash`** is a hash of the access token, carried **inside the signed id_token** so the client can
  detect an **access-token injection / substitution** attack.

---

## Reference — JWT signature & JWKS

- The signature is `RS256` over `header.payload`. The relying party fetches Okta's **public keys from
  the JWKS URL** (`/oauth2/default/v1/keys`), picks the key whose `kid` matches the token header, and
  verifies. Match = untampered **and** really from Okta.
- Discovery doc: `/.well-known/openid-configuration` lists every endpoint (authorize, token, userinfo, jwks).
- **SAML parallel:** JWS+JWKS replaces XML-DSig; instead of the signing cert being *embedded in the
  message*, OIDC *references* the public keys by URL + `kid`. Cleaner key rotation.

---

## Reference — Where does each field come from?

### 🅰️ You CONFIGURE it in Okta
Redirect URIs · grant types · allowed scopes · (optionally) custom claims · the access-policy rule · DPoP requirement.

### 🅱️ Okta GENERATES it at each login (not editable)
`code` · `access_token` / `id_token` · `jti` · `iat` / `exp` · `at_hash` · `amr` · signatures.

### 🅲️ Okta PUBLISHES (discovery / outbound)
Issuer · authorize/token/userinfo endpoints · **JWKS** public keys.

---

## Reference — The two-session model (the SSO keystone)

The token is **not** the session. It's a **one-time bearer credential** for the handoff. There are
always **two sessions**:

```
  You ──login──► OKTA (IdP)
                   │  ① OKTA SESSION  (cookie on okta.com) — the SSO session;
                   │     it's what makes the NEXT app not re-prompt you
                   │
                   │  ② mints a ONE-TIME token/assertion ─────► APP (SP / RP)
                                                                 │ ③ validates it (sig, aud, exp, nonce)
                                                                 │ ④ creates ITS OWN APP SESSION
                                                                 │    (cookie on the app's domain)
                                                                 ▼
                                                        token is now "spent"
```

The app validates the token **once**, builds its **own** session, and never looks at the token again.
This is true for **both SAML and OIDC**. It's why:
- **SSO works** — one Okta session lets every app skip re-login.
- **Single Logout is hard** — killing the Okta session doesn't kill the app sessions.
- The app session can outlive a fresh MFA (Lab 1 Q3), which is why `amr`/`AuthnContextClassRef` matter.

**SP-initiated vs IdP-initiated:**
- **SP-initiated** (what oidcdebugger did): start at the app → bounce to Okta → back with a `code`. Normal, safer (`state` + `nonce` round-trip).
- **IdP-initiated**: already in the Okta dashboard → click the app tile → Okta pushes an assertion. SAML supports it; it's riskier (no `nonce`/`state`). Pure OIDC doesn't do true IdP-initiated.

> In this lab, oidcdebugger (and httpbin in Lab 1) are **stand-in relying parties** — they stop at
> step ③ and just *show you the token*. They don't build a real app session; that's deliberate, so you
> can see the credential naked.

---

## Reference — SAML vs OIDC (same facts, both protocols)

| Question | SAML assertion (Lab 1) | OIDC id_token (Lab 2) |
|---|---|---|
| Format | XML | JWT (JSON) |
| Issuer | `<Issuer>` `http://www.okta.com/exk…` | `iss` `…/oauth2/default` |
| Audience | `<Audience>` `urn:lab:saml` | `aud` = Client ID `0oa1bclz…` |
| Subject | `<NameID>` email | `sub` = Okta user ID `00u1bc9d…` |
| Auth method | `AuthnContextClassRef` = `PasswordProtectedTransport` | `amr` = `[pop, mfa, pwd]` |
| Validity | `NotBefore` / `NotOnOrAfter` | `iat` / `exp` |
| Replay defense | `Recipient` + `NotOnOrAfter` | `nonce` + `exp` + `at_hash` |
| Signature | XML-DSig, cert embedded in message | JWS `RS256`, public keys from **JWKS URL** |

**`amr` answers Lab 1's hardest question.** In SAML the assertion said only
`PasswordProtectedTransport` (looked like no MFA). Here the id_token's **`amr` = `[pop, mfa, pwd]`**
states it outright: `pwd` = password, `mfa` = a second factor, **`pop` = proof-of-possession
(WebAuthn/passkey — phishing-resistant)**, matching the `webauthn` in the System Log. OIDC's `amr` is a
richer, honest MFA signal.

---

## Part 5 — Break it on purpose (try these)

1. **Tamper a claim:** change one char in the payload segment, keep the signature → verifier recomputes the signature → **mismatch, rejected.** (Proves the signature covers the claims.)
2. **Wrong PKCE:** exchange with a mangled `code_verifier` → `/token` returns `invalid_grant`. *PKCE catching a stolen code.*
3. **Expired / wrong `aud`:** explain what a resource server does (reject). You don't need to forge — just state the check.
4. **Re-enable DPoP** and watch `token_type` flip to `DPoP` and oidcdebugger fail again — then explain what an API would now require on every call.

---

## Q&A / self-test

> "Name the claim → name the control it enforces → name how you'd prove it."

**Q1. An API accepts your id_token in the `Authorization` header. Name the bug and the claim that should have stopped it.**
**Audience confusion.** The claim is **`aud`** — the id_token's `aud` is the Client ID, so a correct API
(which only accepts `aud == api://default`) rejects it. (PKCE is unrelated — it protects the *code* in transit.)

**Q2. What does `at_hash` defend against, and why does the id_token carry it?**
**Access-token injection / substitution** — an attacker swapping in a different access token. It lives in
the **id_token** because that's the artifact the client cryptographically verifies (signature + `nonce`),
so the client hashes the received access token and checks it against the trusted `at_hash`.

**Q3. Your app stores users by email and a user changes their email. What breaks, and which claim should it have used?**
The user looks like a brand-new person (loses history); a recycled email could even collide. Use **`sub`**
(the stable Okta user ID). **`sub` is identity; email is an attribute.**

**Q4. `token_type` came back `Bearer`. If DPoP were ON, what would it say, and what would every API call then need?**
**`DPoP`** — and every API call would need a fresh **`DPoP` proof JWT** signed by the client's private key,
which the API checks against the token's `cnf` key thumbprint. (Proof of *possession*, not proof of work.)

**Q5. Why PKCE, and what attack does it stop?**
Public clients can't hold a secret; PKCE stops **authorization-code interception** — a stolen `code` is
useless without the `code_verifier`.

**Q6. Name OIDC's three policy gates.**
**App Authentication Policy** → **Global Session Policy** → **Authorization Server Access Policy**. The
System Log's `policy.evaluate_sign_on` ALLOW only covers the first two; a token can still fail at gate 3.

---

## Security-engineer review notes (config findings)

- **DPoP defaulted ON for the SPA** — correct modern posture (sender-constrained tokens). We disabled it
  only for the lab tool; flag re-enabling it as the production state.
- **A custom access policy silently removes a client from the Default Policy** — classic "it worked
  yesterday" outage. Audit that every client lands in exactly one policy *with a rule*.
- **Default-deny on empty rules** — an access policy with no matching rule issues no token. Good posture, common self-inflicted outage.
- **`scp: ["openid"]` only** — least privilege; the access token can't reach APIs it didn't request scopes for.
- **`amr` includes `pop`** — phishing-resistant auth was used; prefer apps/policies that require it.

---

## Artifacts

| File | What it is |
|---|---|
| [`artifacts/id-token-decoded.json`](artifacts/id-token-decoded.json) | Decoded OIDC **id_token** claims (sanitized) |
| [`artifacts/access-token-decoded.json`](artifacts/access-token-decoded.json) | Decoded OIDC **access_token** claims (sanitized) |

> All artifacts and screenshots are from a throwaway Okta **Integrator (dev) org** on a free,
> disposable account; the tokens shown are long expired. In the decoded artifacts the email is replaced
> with `jane.doe@example.com`. Screenshots are the repo owner's own captures; a few show an
> already-public email or dev-org identifiers, which the owner has accepted. Don't reuse any identifiers
> shown — stand up your own org and follow the steps.
