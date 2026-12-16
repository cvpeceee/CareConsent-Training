# CareConsent privacy office and release guide

English training, build 88af583. All patients, staff and incidents shown are invented practice examples.

## 01. Start here: guided tours and new safeguards

Role: All privacy office and admin staff

### 00:00:00.000 — Using Guide me and per-screen videos

Welcome to the CareConsent privacy office and release guide. On every screen, click Guide me in the top bar for an interactive spotlight tour of the workspace or just the screen you are on. Open Need help with this screen to read plain-language steps, common questions, and open the short video chapter for that screen. These cards explain the workflow using invented practice records; live use still requires hospital commissioning and approved policies.

- Click Guide me for a spotlight tour
- Open Need help with this screen for steps and FAQs
- Jump directly to the chapter for your screen

Keep in mind: Tours explain the app and never change records.

## 02. Patients and guardian age-token sessions

Role: Reception and privacy officers

### 00:00:30.500 — Verifying a child's guardian with a single-use session

When a patient is under eighteen, a parent or lawful guardian must be verified before recording consent. For virtual age tokens under DPDP Rule ten, start a short-lived single-use verification session from the patient's guardian panel. CareConsent binds the trusted issuer, intended audience, one-time nonce, and the signed adult's identity to that session, consumes it once, and stores only an opaque reference, never an Aadhaar number. Confirm the relationship explicitly, and verify any DigiLocker issuer contract in an authorised sandbox first.

- Start a short-lived single-use verification session
- Submit the signed adult age token matching the guardian
- Confirm relationship; never enter an Aadhaar number

Keep in mind: Mismatched, expired, or replayed sessions fail closed.

## 03. Consents and unified Consent Manager withdrawals

Role: Reception and privacy officers

### 00:01:09.375 — One withdrawal path with strict event ordering

Whether a patient withdraws consent inside CareConsent or through a registered DPDP Rule four Consent Manager, both paths now run the exact same transaction. Withdrawing a purpose revokes approved external shares for that purpose, withdraws scoped hospital permissions, suppresses marketing where applicable, and notifies connected systems. CareConsent enforces event ordering so a delayed grant can never undo a newer withdrawal, keeps identical retries safe, and rejects conflicting content under the same artifact identifier.

- Review or withdraw each purpose separately
- Consent Manager withdrawals revoke shares and scoped rights
- Stale grants and conflicting artifact IDs are blocked

Keep in mind: Withdrawal stops future use; legal retention rules still apply.

## 04. Incidents, dual clocks, containment and tickets

Role: Privacy officers

### 00:01:44.500 — Distinct DPDP and CERT-In triggers with human approval

Open Incidents to log a privacy or security event as soon as the organisation becomes aware. CareConsent separates DPDP Rule seven personal data breach triggers from CERT-In six-hour cybersecurity triggers, and tracks sector clocks including RBI DAKSH with root-cause analysis, SEBI, exchanges, depositories, and IRDAI. Detailed Board reports and consequential cloud containment actions for SharePoint, AWS S3, Microsoft Entra, and IAM keys require independent second-officer approval and verified receipts.

- Record awareness time and separate DPDP and CERT-In decisions
- Get independent second-officer approval for reports and containment
- Attach verified containment receipts and attested filing proof

Keep in mind: Human approval remains mandatory for filings and containment.

### 00:02:22.292 — Zero-PII direct Jira and ServiceNow ticketing

When IT containment needs an external ticket, open the incident and create a Jira Cloud or ServiceNow ticket through your vaulted connector. Outbound payloads send only an opaque incident reference, correlation key, and closed allowlisted category and severity values, never free-text titles or patient details. CareConsent saves a durable request first and reconciles against the remote system on retry so a timeout cannot create duplicate tickets.

- Choose your vaulted Jira or ServiceNow connector
- Pick an allowlisted category instead of free text
- Use Reconcile if a timeout leaves a pending request

Keep in mind: Zero raw personal data is sent to ticketing tools.

## 05. Audit trail and integrity verification

Role: Privacy officers and auditors

### 00:02:53.167 — Reviewing history and checking the hash chain

The Audit trail records every consent decision, guardian check, incident update, and configuration change in append-only history. Filter routine views or show all actions, inspect safe evidence details without exposing hidden personal values, and download readable copies for auditors. Click Verify audit chain to confirm that earlier entries have not been altered.

- Review recent actions and inspect evidence details
- Download a readable copy when an auditor asks
- Click Verify audit chain to confirm integrity

Keep in mind: Earlier audit entries can never be edited or deleted.

## 06. Privacy workspace, readiness and DPBI packs

Role: Privacy officers and auditors

### 00:03:19.125 — Sector onboarding, live oversight and inquiry packs

In the Privacy workspace, select your sector profile—Healthcare, BFSI, or Enterprise—to see priority onboarding checklists and applicable breach clocks. Check Live operational oversight for overdue rights, unconfirmed consent withdrawals, failed notices, and children approaching age eighteen. Track versioned staff policy attestations, maintain approved DPDP registers, and export a signed zero-PII DPBI inquiry evidence pack when responding to regulators.

- Pick your sector profile and review onboarding steps
- Monitor live operational alerts and policy attestations
- Maintain registers and export signed DPBI inquiry packs

Keep in mind: Internal readiness is not independent legal certification.

## 07. Platform tools: connectors, redactor, legacy notices and SDF

Role: Privacy officers and administrators

### 00:03:52.625 — Connector vault, local PII redactor and legacy delivery states

Open Platform tools to store encrypted credentials for Azure Blob, Google Cloud Storage, AWS S3, SaaS schemas, Jira Cloud, and ServiceNow; secrets are never shown again after saving. In Data discovery, scan files and download redacted copies with a certificate entirely inside your browser, or run metadata-only cloud scans that flow into DPIA and RoPA. In Section five two legacy re-notice campaigns, CareConsent tracks queued, delivered, and failed counts separately so queueing is never mistaken for confirmed delivery.

- Save and test encrypted external connectors
- Scan and redact files locally in your browser
- Record explicit delivered or failed proof for legacy notices

Keep in mind: Raw files stay in your browser; queued never means delivered.

### 00:04:30.500 — Consent Managers, cookie banners and Rule 13 SDF

Register DPBI-approved Rule four Consent Managers with their public signing keys, customize no-code cookie banners with a Reject-all option and one-line website embed, and export cookie consent logs. For Significant Data Fiduciaries under Rule thirteen, record algorithmic and AI risk assessments with independent two-person privacy officer sign-off, and track annual Independent Data Auditor reports and findings.

- Register Consent Manager public keys for verification
- Customize cookie banner layout and export logs
- Record Rule 13 algorithmic risks and annual independent audits

Keep in mind: Sensitive governance approvals require a second reviewer.
