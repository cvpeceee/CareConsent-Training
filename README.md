# CareConsent Learning Hub & Pilot Guide

[Open the Learning Hub](https://cvpeceee.github.io/CareConsent-Training/) · [5-Minute Pilot Quick-Start](https://cvpeceee.github.io/CareConsent-Training/guide/) · [Interactive Animated Architecture](https://cvpeceee.github.io/CareConsent-Training/architecture/) · [Live Pilot Demo](https://careconsent-demo.onrender.com/)

## Start by role

- **1-Minute Animated Introduction:** [English (54s)](https://cvpeceee.github.io/CareConsent-Training/animations/#english) · [தமிழ் (60s)](https://cvpeceee.github.io/CareConsent-Training/animations/#tamil)
- **Clinical & Front-Desk Staff (6:11 · 10 chapters):** [Watch the staff course](https://cvpeceee.github.io/CareConsent-Training/training/clinical-staff/) — plain-language walkthroughs for reception, nurses, and clinicians (getting help, registering patients, recording choices, corrections, rights requests, sharing, procedures, and what patients see).
- **Privacy Officers, DPOs & Hospital Admins (4:58 · 7 chapters · Dec 16, 2026):** [Watch the privacy office & new features guide](https://cvpeceee.github.io/CareConsent-Training/training/2026-12-16-privacy-office/) — guardian single-use age-token sessions (`#chapter-02`), unified Consent Manager withdrawals (`#chapter-03`), dual DPDP/CERT-In breach clocks, two-person containment & zero-PII Jira/ServiceNow tickets (`#chapter-04`), audit trail verification (`#chapter-05`), sector readiness & DPBI inquiry packs (`#chapter-06`), and platform tools including the encrypted connector vault, browser-local PII redactor, separate `queued`/`delivered`/`failed` legacy notices, cookie banners, and Rule 13 SDF governance (`#chapter-07`).

## What’s new in the latest pilot release (Dec 19–20, 2026)

Live on the pilot workspace (released after the Dec 16 recording):

1. **In-App Encrypted Configuration Vault** (`Settings → OTP Channels & Providers` and `Settings → In-App Operational & Host Settings`): configure all Email, SMS, and WhatsApp gateways, routing failover, public privacy contact, receipt verifier URL, telemetry, and fleet keys in-app (AES-256-GCM encrypted, write-only, live without restart).
2. **DPDP Rule 9 Public Privacy Contact**: cleanly positioned in the sign-in footer alongside *Check a receipt* and *Activate patient access*, pre-populated in demo mode and editable in-app.
3. **App-Wide Input Format Guidance**: concrete placeholders (`evidence://record-2026-01`, `123456`, `9876543210`), visible hints, and descriptive validation tooltips across all forms.
4. **23 Ready Indian Languages**: English + all 22 Eighth Schedule languages with repaired Odia, Bengali, Nepali, Sindhi, and Konkani catalogs and streamlined notice approval without translation-review prompts.
5. **Dispatch-Time Breach Guards, CERT-In Annexure I & SecurityMonitor**: mandatory two-person Board approval and non-breach re-checks at dispatch time, 20 structured CERT-In categories + unopened 6-hour clock alerts, explicit AWS IAM receipt matching, standalone hospital navigation (no external suite switcher links), and isolated `CareConsent.SecurityMonitor`.

## Deep-dive reference & earlier editions

- **48-Chapter Detailed Reference Course (Nov 5, 2026 · 1:30:21 · 151 scenes):** [Open player](https://cvpeceee.github.io/CareConsent-Training/training/2026-11-05/) · [Download MP4](https://github.com/cvpeceee/CareConsent-Training/releases/download/training-en-2026-11-05/CareConsent-English-Training.mp4) · [Download offline ZIP](https://github.com/cvpeceee/CareConsent-Training/releases/download/training-en-2026-11-05/CareConsent-English-Training-Package.zip) · [Transcript](https://cvpeceee.github.io/CareConsent-Training/training/2026-11-05/CareConsent-English-Training-Transcript.md) · [SHA256SUMS.txt](https://cvpeceee.github.io/CareConsent-Training/training/2026-11-05/SHA256SUMS.txt)
- **Previous release companions:** [10 November 2026 (4:06)](https://cvpeceee.github.io/CareConsent-Training/training/2026-11-10-update/) · [7 November 2026 (4:18)](https://cvpeceee.github.io/CareConsent-Training/training/2026-11-07-update/)
- **Historical archive:** [29 October 2026](https://github.com/cvpeceee/CareConsent-Training/releases/tag/training-en-2026-10-29) · [27 October 2026](https://github.com/cvpeceee/CareConsent-Training/releases/tag/training-en-2026-10-27)

All people and application records shown in training are synthetic. This repository contains public training media and companions only; application source remains private.
