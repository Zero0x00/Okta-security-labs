# Lab 01 — Okta SAML 2.0 SSO (hands-on)

> Build a SAML app in Okta, capture and **decode a real assertion**, break it on purpose,
> then investigate the login in the **System Log**. By the end you can read any SAML
> assertion cold and explain every failure mode like you've debugged it in production.

**Stack:** Okta Integrator Free Plan · [SAML-tracer](https://addons.mozilla.org/firefox/addon/saml-tracer/) browser extension · [httpbin.org/post](https://httpbin.org/post) (echo Service Provider) · an XML pretty-printer (jsonformatter.org / parser.nallim.cz)

**Time:** ~45 min · **Level:** foundational

---

## Why this lab

SAML SSO is the #1 thing an IAM / security engineer is expected to actually *operate*, not
just describe. "SSO is broken" tickets are a weekly reality, and almost all of them come
down to **three fields in the assertion**. This lab makes those fields muscle memory by
making you *break them and watch what happens*.

## Learning outcomes

After this lab you can:

- Stand up a SAML app integration in Okta from scratch.
- Capture a live assertion with SAML-tracer and decode the XML.
- Read any assertion in ~90 seconds using a 7-field checklist.
- Explain the signature block (SignedInfo / DigestValue / SignatureValue) in plain English.
- Say exactly where every field comes from (what *you* type vs. what Okta *generates*).
- Investigate the matching login in the Okta System Log and pivot by session.
- Query the System Log via the UI expression language **and** the API.
- Reason about what's sensitive in the logs (session IDs vs. secrets, PII / GDPR).

---

## Prerequisites

1. **Okta Integrator Free Plan** — sign up at [developer.okta.com](https://developer.okta.com). You get an org like `integrator-12345.okta.com`. Free forever; covers SAML, OIDC, SCIM, System Log, MFA/authenticators, groups, lifecycle.
2. **SAML-tracer** browser extension (Chrome/Firefox) — this is the tool real IAM engineers live in.
3. An XML pretty-printer to read the decoded assertion.

> **Note:** Okta Workflows and full Device Assurance require a Workforce Identity trial. They are **not** needed for this lab.

---

## Part 1 — Build the SAML app

**Admin Console → Applications → Applications → Create App Integration → SAML 2.0.**

Name it `Lab-SAML`, then on the **Configure SAML** step enter:

| Field | Value | Becomes (in the assertion) |
|---|---|---|
| Single sign-on URL (ACS) | `https://httpbin.org/post` | `Destination` + `Recipient` |
| Use this for Recipient/Destination | ✅ checked | — |
| Audience URI (SP Entity ID) | `urn:lab:saml` | `<Audience>` |
| Name ID format | `EmailAddress` | `<NameID Format=...>` |
| Application username | `Email` | the `<NameID>` *value* |

> `httpbin.org/post` is a free "echo" endpoint that acts as our Service Provider — it just
> prints back whatever it receives, so we can *see* the raw `SAMLResponse`.

> 📸 _Create SAML config_ — screenshot omitted from repo (reproduce by following the steps).
> 📸 _Set application username to Email_ — screenshot omitted from repo (reproduce by following the steps).

Finish the wizard. On the app's **Sign On** tab you'll find the **IdP-side values** Okta
hands to the SP — Metadata URL, Issuer, Sign-on URL, and the **Signing Certificate**:

> 📸 _Sign On metadata — IdP values_ — screenshot omitted from repo (reproduce by following the steps).

Scroll down to see the **SAML Signing Certificates** (note SHA-2 is *Active*, legacy SHA-1 is
*Inactive* — correct posture) and the app's **Authentication policy** (here: `Any two factors`,
assigned automatically by default — you didn't set it):

> 📸 _Signing certs and auth policy_ — screenshot omitted from repo (reproduce by following the steps).

Finally, **assign the app to yourself**: app → **Assignments → Assign → Assign to People**.

> 📸 _Assign app to user_ — screenshot omitted from repo (reproduce by following the steps).

---

## Part 2 — Capture & decode the assertion

1. Open **SAML-tracer**, then launch the `Lab-SAML` tile.
2. SAML-tracer shows the request chain; `httpbin` echoes the base64 `SAMLResponse`:

> 📸 _SAML-tracer network_ — screenshot omitted from repo (reproduce by following the steps).
> 📸 _httpbin shows the SAMLResponse_ — screenshot omitted from repo (reproduce by following the steps).

3. Decode the base64 and pretty-print the XML (SAML-tracer's SAML tab decodes it for you;
   or paste into an XML viewer):

> 📸 _Decoded assertion tree_ — screenshot omitted from repo (reproduce by following the steps).

➡️ The decoded result is saved as [`artifacts/assertion-valid.xml`](artifacts/assertion-valid.xml) (email redacted).

---

## Part 3 — Break it on purpose

This is the point of the lab. **Break one field, re-login, observe.**

### 3a. Audience mismatch (the #1 real-world ticket)

App → **General → SAML Settings → Edit** → change **Audience URI** to `urn:lab:WRONG`. Save, re-login, re-capture.

> 📸 _Broken audience config_ — screenshot omitted from repo (reproduce by following the steps).
> 📸 _httpbin broken SAMLResponse_ — screenshot omitted from repo (reproduce by following the steps).
> 📸 _Decoded broken audience_ — screenshot omitted from repo (reproduce by following the steps).

➡️ Saved as [`artifacts/assertion-broken-audience.xml`](artifacts/assertion-broken-audience.xml).

**The key observation (say this in an interview):**
Okta *still* issues a perfectly valid, **signed**, `StatusCode = Success` assertion. The break
is **invisible at the IdP**. A real SP rejects it at validation with an "AudienceRestriction /
audience mismatch" error — and the **Okta System Log shows success**. That's why ~90% of
"SSO is broken" tickets are *SP-side validation failures*, not Okta failures.

### 3b. NameID format mismatch (the #2 ticket)

Change **Name ID format** to `Transient`, re-login. The `<NameID Format=...>` attribute changes.

> 📸 _NameID transient + Force Auth_ — screenshot omitted from repo (reproduce by following the steps).
> 📸 _Decoded NameID transient_ — screenshot omitted from repo (reproduce by following the steps).

> Gotcha captured here: the Format changed to `transient`, but the **value is still the email** —
> because `Format` is only a *label*; the value comes from the **Application username** setting
> (still `Email`). A true transient NameID is a random, per-session pseudonym used for privacy.

---

## Reference — Read ANY SAML assertion in 90 seconds

Ignore the base64 signature wall. An assertion only answers **7 questions**, top to bottom:

| # | Question | Element | In our valid assertion |
|---|---|---|---|
| 1 | Who issued it? | `<Issuer>` | `http://www.okta.com/exk...` (the IdP entity ID) |
| 2 | Did auth succeed? | `<StatusCode>` | `...:status:Success` |
| 3 | Who is the user? | `<NameID>` | `jane.doe@example.com`, format `emailAddress` |
| 4 | Where is it allowed to be used? | `<Audience>` | `urn:lab:saml` (**must == SP entity ID**) |
| 5 | How long is it valid? | `<Conditions NotBefore / NotOnOrAfter>` | ~10-min window |
| 6 | Who may present it, and to where? | `<SubjectConfirmationData Recipient>`, method `bearer` | the SP's ACS URL |
| 7 | How did they authenticate? | `<AuthnContextClassRef>` | `PasswordProtectedTransport` |

**Failure mapping:** #4 wrong → *audience mismatch*. #3 wrong format → *user not found at SP*.
#5 outside window → *clock-skew failure*. Those three are the vast majority of real tickets.

---

## Reference — The signature block, demystified

It's just two parts:

- **`<SignedInfo>` + `<DigestValue>`** — a SHA-256 hash (fingerprint) of the signed content.
- **`<SignatureValue>`** — that fingerprint encrypted with Okta's **private key**.

The SP recomputes the hash, decrypts `SignatureValue` with Okta's **public cert**
(`<X509Certificate>`), and compares. Match = untampered **and** really from Okta.

- `SignatureMethod = rsa-sha256`, `DigestMethod = sha256` → modern (not SHA-1). Good.
- `enveloped-signature` transform = "the signature sits inside the thing it signs, so exclude
  itself when hashing."
- Okta signs **both** the `<Response>` *and* the `<Assertion>`. Some SPs only validate one;
  signing both is the safe default. "Which one is actually validated?" is a real debug question.

---

## Reference — Where does each field come from?

Every field comes from one of three places. Internalizing this kills all "which box do I fill?" confusion.

### 🅰️ You TYPE it in Okta (value supplied by the SP's docs)
ACS URL · Audience URI · Name ID format · Application username · Attribute Statements.

### 🅱️ Okta GENERATES it automatically at each login (not editable)
`IssueInstant` · **`NotBefore` / `NotOnOrAfter`** (now ± ~5 min clock-skew window) ·
`SignatureValue` / `DigestValue` · `SessionIndex` · Response/Assertion IDs ·
`Recipient` (copied from ACS) · `AuthnInstant` · `AuthnContextClassRef`.

> So **NotBefore/NotOnOrAfter are NOT dashboard fields** — you can't make an assertion valid for
> 2 hours by editing Okta. That's by design: forgeable validity windows would break SSO security.

### 🅲️ Okta GIVES to the SP (outbound, from the Sign-On tab / metadata)
Issuer · Sign-on URL · Signing Certificate.

---

## Part 4 — Read the Okta System Log event

Every login emits a `user.authentication.sso` event. A sanitized real one is in
[`artifacts/sample-system-log-event.json`](artifacts/sample-system-log-event.json). The fields that matter:

- **`securityContext.userBehaviors`** — each is `POSITIVE` (detected/anomalous) or
  `NEGATIVE` (not triggered). All `NEGATIVE` → known device/geo/IP → **LOW risk**.
  The **account-takeover pattern is the inverse**: `New Country=POSITIVE` +
  `New ASN=POSITIVE` + `Velocity=POSITIVE` together = impossible travel.
- **`securityContext.isProxy`** — `true` + new geo is a red flag (VPN/proxy).
- **`securityContext.risk.level`** — Okta's risk score.
- **`tlsFingerprint.ja4`** — modern client fingerprint; attacker tooling has distinct JA4s.
- **`debugContext.initiationType`** — `IDP_INITIATED` vs `SP_INITIATED` (different replay profiles).
- **`authenticationContext.externalSessionId`** — the **pivot key**: search it to see *every*
  action in that session. The single most useful move in Okta IR.
- **Cross-reference:** `authTime` earlier than `issuedAt` = an existing session was reused
  (no fresh MFA) → explains why `AuthnContextClassRef = PasswordProtectedTransport`.
  `expiryTime` matches the assertion's `NotOnOrAfter`.

---

## Part 5 — Query the Okta System Log

**Reports → Reports → System Log** (or **View Logs** on an app, pre-filtered).

### Filter expression language (UI search bar)
Operators: `eq`, `co` (contains), `sw` (starts with), `and`, `or`, `ge` / `le` (dates).

```
eventType eq "user.authentication.sso"
eventType eq "user.session.start" and outcome.result eq "FAILURE"
target.id eq "0oaEXAMPLEappinstance"
```

**eventTypes worth memorizing for IR:**

| eventType | Catches |
|---|---|
| `user.session.start` | logins (`outcome.result eq "FAILURE"` = brute force) |
| `user.authentication.auth_via_mfa` | MFA challenges |
| `user.mfa.okta_verify.deny_push` | push denials (MFA-fatigue signal) |
| `user.account.lock` | lockouts |
| `user.lifecycle.*` | create/activate/deactivate (JML + rogue accounts) |
| `application.user_membership.add` | app access granted |
| `system.mfa.factor.deactivate` / `policy.*` | security-control tampering |

### System Log API (the automation answer)

```bash
curl -s "https://integrator-12345.okta.com/api/v1/logs?since=2026-12-24T00:00:00Z&filter=eventType eq \"user.session.start\" and outcome.result eq \"FAILURE\"&sortOrder=DESCENDING" \
  -H "Authorization: SSWS ${OKTA_API_TOKEN}"
```

Params: `since` / `until` (ISO), `filter` (same expression language), `q` (free text),
`sortOrder`, `limit`. Pagination via the `Link: ...rel="next"` header. Token: **Security → API → Tokens** (`SSWS` scheme).

> **Senior framing:** don't live in the Okta GUI for detection — stream the System Log via Log
> Streaming / API into a SIEM (Datadog Cloud SIEM, Panther) and write detections there
> (impossible travel, MFA-denial bursts, new-ASN logins, admin-role grants). Okta for the
> deep-dive on one event; the SIEM for alerting at scale.

---

## Does the log contain sensitive data? (PII / GDPR)

**Yes — and know the distinction:**

- **Session *identifiers* are present** (`externalSessionId`, `jti`, `transaction.id`, `dtHash`)
  — but these are **correlation IDs, not session *secrets***. The log does **not** contain the
  session cookie / bearer token, and `dtHash` is a *hash* of the device token. Someone reading
  the logs still can't replay the session.
- **PII is present** — email, IP address, precise geolocation, ISP/ASN, device, JA4 fingerprint.

**Security-engineer takeaway:** the System Log itself is personal data. Log access is a
privileged, audited action; retention/export falls under **GDPR** data-handling and **SOC 2**
logging controls, and any SIEM pipeline inherits those requirements. (Identity → logging → GRC
in one breath.)

---

## Q&A / self-test

> Try to answer before reading. "Name the element → name the control it enforces → name how you'd prove it."

**Q1. SP says "audience mismatch." Which line do you check, and what does the Okta log show?**
Check `<saml2:Audience>` vs. the SP's entity ID. **The Okta System Log shows `SUCCESS`** — the
failure is SP-side validation, so you debug from the SP's logs, not Okta's.

**Q2. What stops a stolen *bearer* assertion from being replayed next week?**
The `<Conditions NotBefore/NotOnOrAfter>` ~5-min window (expired by next week) **and** the
`Recipient` in `SubjectConfirmationData`, which pins it to one ACS URL (can't be replayed to a
different SP even inside the window). Two locks, not one.

**Q3. The policy says MFA but the assertion says `PasswordProtectedTransport`. Why, and how force real MFA?**
An existing Okta session was reused (note `AuthnInstant` earlier than `IssueInstant`), so the
policy never re-fired — it's evaluated **at login time, not at assertion-issuance time**. Force
real MFA via **Force Authentication** on the app, or the SP sending a `RequestedAuthnContext`
demanding a stronger class. *(The policy was auto-assigned by default, not manually configured.)*

**Q4. Where does the Audience value come from — you or the SP?**
The SP. `Audience = SP Entity ID`, published in the SP's setup docs / metadata; you paste it into
Okta's Audience URI field. It's an identifier string, not a URL — must match exactly on both sides.

**Q5. Can you make an assertion valid for 2 hours by editing a field in Okta?**
No. The validity window is 🅱️ auto-generated by Okta at login (now ± ~5 min). It's not a
dashboard field — by design, so validity can't be forged.

**Q6. Two Okta places decide authentication — name them.**
**Global Session Policy** (establishing the Okta session) and the per-app
**Application Authentication Policy** (access to that specific app). Separate layers.

---

## Security-engineer review notes (config findings)

Reviewing the `Lab-SAML` config *as a threat*, not just as an admin:

- **Assertion Encryption: Unencrypted** — fine here (signed + TLS to a trusted SP); for sensitive
  attributes to a third party you'd consider encryption. Know *why* it's usually unnecessary (TLS).
- **SAML Single Logout: Disabled** — session lingers at the SP after Okta logout. Risk on shared machines.
- **SHA-1 cert present but Inactive** — correct; confirm nothing still trusts it before deleting (cert rotation is a classic SSO-outage cause).
- **AuthnContext = PasswordProtectedTransport despite an MFA policy** — don't assume policy == what's in the assertion.
- **"MCP Servers" app type** in the Okta nav — relevant to securing AI agents / MCP servers (worth exploring).

---

## Artifacts

| File | What it is |
|---|---|
| [`artifacts/assertion-valid.xml`](artifacts/assertion-valid.xml) | A valid decoded assertion (`Audience = urn:lab:saml`) |
| [`artifacts/assertion-broken-audience.xml`](artifacts/assertion-broken-audience.xml) | The same login with `Audience = urn:lab:WRONG` — still signed & `Success` |
| [`artifacts/sample-system-log-event.json`](artifacts/sample-system-log-event.json) | Sanitized `user.authentication.sso` System Log event |

> All artifacts are from a throwaway Okta **Integrator (dev) org**; the real email in the
> original capture has been replaced with `jane.doe@example.com`. **Screenshots are
> intentionally excluded from this repository** — the originals contained PII (email,
> IP/geolocation, Okta session cookies). Reproduce them yourself by following the steps above.
