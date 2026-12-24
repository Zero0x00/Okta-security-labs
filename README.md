# Okta Security Labs

Hands-on labs for **identity & security engineering** — built by actually logging in,
capturing real protocol traffic, breaking things on purpose, and investigating the result.
Each lab is self-contained with step-by-step instructions, screenshots, decoded artifacts,
and a Q&A / self-test section.

The goal: be able to *operate* these systems and reason about their failure modes, not just
describe them from memory.

## Labs

| # | Lab | Covers |
|---|---|---|
| 01 | [SAML 2.0 SSO](lab-01-saml-sso/) | SAML app build, decode an assertion, break Audience/NameID, read & query the System Log, PII/GDPR |
| 02 | OIDC (planned) | Auth code + PKCE, JWT vs SAML assertion, `/userinfo` |
| 03 | SCIM & lifecycle (planned) | Groups, provisioning/deprovisioning, joiner-mover-leaver |
| 04 | MFA & auth policies (planned) | Factors, phishing-resistant MFA, step-up |
| 05 | Incident response (planned) | System Log investigation, session pivot, containment |

## How to use

1. Start with [Lab 01](lab-01-saml-sso/). Each lab lists its own prerequisites.
2. Most labs run on the free **Okta Integrator Free Plan** ([developer.okta.com](https://developer.okta.com)).
3. Do the steps yourself — the value is in the capture/break/investigate loop, not the reading.

## Privacy note

All artifacts come from a **throwaway Okta Integrator (dev) org**. Text artifacts are sanitized
(real email → `jane.doe@example.com`; the sample log has IPs, geo, and session IDs replaced with
placeholders).

**Screenshots are intentionally excluded from this repository** — the originals contained PII
(email, IP/geolocation, browser bookmarks, and Okta session cookies). Follow each lab's steps to
reproduce them in your own org. The remaining dev-org identifiers in the XML (app ID, the public
SAML signing certificate) are from a disposable free org and are safe to share.
