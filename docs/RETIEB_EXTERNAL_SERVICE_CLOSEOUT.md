# RETIEB — External Service and Operational Closeout

**RUNBOOK / EVIDENCE TEMPLATE — NO LIVE SERVICE TEST IS CLAIMED BY THIS DOCUMENT**

## 1. Credential exposure incident
The historical public status.html in main contained a hard-coded administrative credential and made requests to private administrative endpoints. A later work branch removes those behaviours from the public page and adds a regression test.

Required containment:
- [ ] Identify the exact exposed credential and all environments where it was used.
- [ ] Rotate it at the backend provider immediately and revoke the old value.
- [ ] Review access logs from earliest possible exposure through rotation.
- [ ] Review Git history, forks, caches, deployment artifacts, logs, and screenshots.
- [ ] Store replacement credentials only in provider secret storage.
- [ ] Verify public status page contains no credential, admin route, private metric, or privileged response.
- [ ] Record incident owner, UTC timestamps, evidence, and closure approval.

Do not paste credentials into Git, issues, pull requests, chat, or this file.

## 2. SMTP live verification
Requires authenticated access to the actual SMTP provider or hosting dashboard. Record secret names only, never secret values.
- [ ] Confirm host, port, TLS mode, sender identity, and secret configuration.
- [ ] Verify sender domain and SPF/DKIM/DMARC as supported.
- [ ] Send verification and password-reset emails to controlled test mailboxes.
- [ ] Confirm TLS certificate validation, provider acceptance, message ID, and inbox delivery.
- [ ] Test invalid credentials, provider outage, timeout, retry limits, and duplicate-send handling.
- [ ] Verify message bodies and logs contain no secrets or unnecessary personal data.
Record provider, environment, UTC time, redacted test alias, message ID, delivery result, and reviewer.

## 3. FastSpring merchant and payment verification
Requires the account owner or authorised merchant operator. Country eligibility, identity approval, payout access, and live payment capability cannot be inferred from source code.
- [ ] Confirm merchant account and identity/business verification status.
- [ ] Obtain written confirmation that the merchant and country of residence are eligible.
- [ ] Confirm settlement currencies, payout method/country, fees, reserves, taxes, and restrictions.
- [ ] Confirm product catalogue and checkout domain approval.
- [ ] Configure sandbox credentials only in provider secret storage.
- [ ] Test purchase, cancellation, refund, failed payment, duplicate webhook, signature validation, idempotency, and reconciliation.
- [ ] Obtain provider approval before enabling live mode.
- [ ] Only then perform a controlled low-value live transaction and verify an actual payout.

Never claim live payment readiness from sandbox tests. Never commit FastSpring secrets or customer payment data.

## 4. Deployment and recovery
- [ ] Identify current production API, frontend, database, DNS, and account owners.
- [ ] Record deployed commit SHA and deployment timestamp.
- [ ] Verify secrets are in provider secret storage and absent from Git.
- [ ] Verify health, readiness, logs, errors, database connectivity, and migrations.
- [ ] Create an encrypted provider-supported database backup.
- [ ] Restore it into isolated non-production infrastructure.
- [ ] Run migration checks and application smoke tests against restored data.
- [ ] Measure actual recovery point objective (RPO) and recovery time objective (RTO); do not invent targets/results.
- [ ] Document rollback and authorised operator.

## 5. Monitoring and incident response
- [ ] Alert on API availability, 5xx rate, latency, database saturation, failed jobs, SMTP failures, payment/webhook failures, and backup failures.
- [ ] Assign a monitored alert destination and named on-call owner.
- [ ] Define severity, acknowledgement targets, escalation, customer communications, and closure.
- [ ] Trigger one end-to-end test alert and preserve redacted evidence.
- [ ] Verify logs exclude secrets, tokens, payment credentials, and unnecessary personal data.
- [ ] Verify time synchronisation and retention/access controls.

## 6. Privacy and commercial claims
- [ ] Verify actual data flows, subprocessors, retention, deletion, export, and cross-border processing.
- [ ] Existing public policy text mentions Stripe and Resend. Do not claim FastSpring or another email provider is in production unless verified.
- [ ] Verify every published security claim against current implementation and tests.
- [ ] Obtain qualified review of governing law, consumer terms, privacy notices, tax, sanctions, and merchant eligibility.

## 7. Evidence record
| Workstream | Evidence reference | Timestamp UTC | Result | Reviewer | Status |
|---|---|---|---|---|---|
| Credential rotation | [PRIVATE INCIDENT RECORD] | | | | Open |
| SMTP delivery | [REDACTED TEST REPORT] | | | | Open |
| FastSpring eligibility | [WRITTEN PROVIDER CONFIRMATION] | | | | Open |
| Sandbox payments | [TEST REPORT] | | | | Open |
| Live payment / payout | [PROVIDER + PAYOUT EVIDENCE] | | | | Open |
| Backup restore | [RESTORE REPORT] | | | | Open |
| Monitoring alert | [ALERT EVIDENCE] | | | | Open |
| Privacy / legal review | [SIGNED REVIEW] | | | | Open |

A workstream is complete only when its evidence is securely referenced, reviewed, and checked. Templates and code commits are not proof of provider approval, email delivery, payment acceptance, payout, restoration, or legal compliance.
