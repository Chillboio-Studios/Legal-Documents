# BeSafe Network Privacy Notice

**Document ID:** CSP-PRI-002  
**Version:** 1.0  
**Last updated:** December 22, 2026  
**Effective date:** December 22, 2026  
**Applies to:** BeSafe Network  
**Contact:** administration@chillboiostudios.com  

This notice supplements the [CStudios Master Privacy Policy](<000-CStudios-Master-Privacy-Policy.md>) and explains privacy practices specific to BeSafe Network.

## 1. Information We Collect

To provide cross-platform safety and moderation services, we may collect and store:

- Discord user IDs, usernames, guild/server IDs, server configuration settings, staff channel settings, moderation preferences, and enforcement modes;
- custom Discord bot tokens and related client configuration supplied by guild operators;
- custom banlist records, including target Discord user IDs, VRChat user IDs (`usr_...`), list ownership, enforcement mode, and ban reasons;
- VRChat user IDs, group IDs, account-linking state, group bot credentials, and VRChat two-factor authentication TOTP secrets where required for authorized automation;
- Clinical Watchlist entries, internal investigator notes, severity classifications, evidence dossiers, screenshot links, proof files, and audit records;
- report reasons, evidence attachments, appeal communications, moderator messages, and case-history metadata;
- date-of-birth metadata, age-verification status, verification decision, reviewer decision timestamp, and related fraud-prevention metadata;
- VRChat account-linking information, including friend-request verification codes, profile-bio verification checks, and linkage timestamps;
- VRChat friend-list and mutual-group information scanned during mutuals background checks for new group members;
- radio station favorites and related utility preferences saved to an account;
- temporary age-verification submissions, including identity-document photos and live selfies; and
- Developer API applications, developer contact email addresses, key scopes, API usage metrics, audit logs, rate-limit events, and security events.

### Distribution-platform information

When BeSafe Network is accessed through Apple, Google, Microsoft, or another distribution platform, that platform may process account, purchase, entitlement, installation, crash, device, and platform-support information under its own privacy policy. We may receive limited information needed to support installation, validate entitlements, diagnose crashes, or comply with platform requirements.

## 2. How We Use the Information

We use this information to:

- identify, warn about, restrict, or ban malicious actors across global and linked custom banlists;
- operate custom Discord bot instances, statuses, activities, slash commands, and moderation automation;
- execute bidirectional unban automation when bans are revoked, purged, or successfully appealed;
- calculate reputation, warning counts, Trust Index classifications, and safety signals;
- send real-time warnings, audit logs, staff alerts, and role pings to configured channels;
- manually review age-verification requests and synchronize verified or adult status where enabled;
- vet new VRChat group members through mutuals or friend-list scans where enabled by group owners;
- execute authorized emergency VRChat instance closures during raids or security incidents;
- operate user-saved radio station features inside Discord voice channels;
- investigate reports, appeals, fraud, ban evasion, integration abuse, and security incidents;
- enforce Developer API scopes, rate limits, and acceptable-use rules; and
- comply with law, preserve evidence, and protect users, communities, and infrastructure.

Mutuals-scan matches are intended as human-review alerts. They are not designed to auto-ban solely because of a friend or mutual-group association unless a separate, clearly configured enforcement feature applies.

## 3. Public and Shared Safety Information

We do not sell personal information. However, public or semi-public safety information may be queryable through lookup tools, bot commands, connected dashboards, or Developer API endpoints. Depending on configuration, this may include whether a user is globally banned, public ban reasons, reputation indicators, warning counts, or trust classifications.

Custom banlists are restricted to linked servers or authorized nodes unless the list creator chooses an available public or shared mode. Server owners are responsible for using and displaying those signals lawfully and fairly.

Restricted investigator notes, private evidence files, credentials, API secrets, and age-verification images are not public.

## 4. Age-Verification Image Handling and Purge Protocol

Manual age verification is designed to minimize retention of sensitive images.

- Identity-document photos and live selfie payloads are reviewed by authorized human administrators.
- They are not intentionally exposed to server owners, guild operators, external advertisers, or public API endpoints.
- Upon an approval or rejection decision, the review image payloads are deleted or unset from primary database storage. The retained record is limited to information such as date-of-birth metadata, verification status, decision, reviewer/audit timestamp, and fraud-prevention metadata.
- Backup systems, security logs, legal-preservation records, or fraud investigations may delay complete removal from all systems for a limited period where technically necessary.
- No system can be guaranteed to be risk-free, but this workflow is designed to reduce retention and disclosure risk.

If the implementation changes, this notice must be updated before or when the change becomes effective.

## 5. Credential and Secret Protection

Custom Discord bot tokens, Developer API secrets, VRChat integration credentials, and VRChat TOTP keys are sensitive integration secrets. They are protected through access controls, authentication, audit restrictions, and encryption in transit.

You are responsible for rotating credentials you believe are compromised and for revoking integrations you no longer want active. Revoking or replacing a credential stops future use but does not erase historical audit or security logs.

## 6. Retention

We apply a minimum-necessary retention model, subject to safety and legal needs:

| Data category | Retention practice |
| --- | --- |
| Verification document and selfie images | Purged from primary storage immediately after an approval or rejection decision, subject to limited backup, security, legal, or fraud-investigation retention. |
| Verification codes and pending account-link requests | Expire after approximately 15 minutes unless the product states otherwise; deleted once verified, expired, or cancelled. |
| Mutuals background-check data | Processed transiently for matching and alerting where feasible; not intended for long-term storage except for alert/audit metadata and safety records. |
| Integration credentials and TOTP keys | Retained while the integration is active; deleted, overwritten, or rendered unusable after revocation, subject to backup rotation. |
| Reports, appeals, evidence, and investigator notes | Retained as needed for case review, enforcement, dispute resolution, audit, legal compliance, and prevention of repeat abuse. |
| Global ban records and severe-abuse evidence | May be retained indefinitely to prevent re-entry of malicious actors into protected networks. |
| API usage and audit metrics | Retained for operational, security, abuse-prevention, and billing periods as needed. |
| Radio favorites and utility settings | Retained until changed or deleted by the user, subject to backup retention. |

## 7. Access Controls

Administrative access is restricted to authorized personnel based on role and operational need. Controls may include multi-factor authentication, least-privilege access, audit logging, separation of duties, encryption, and internal approval requirements. We may limit or monitor access to evidence, credentials, verification systems, and enforcement tools.

## 8. Automated and Cross-Service Enforcement

BeSafe data may be used across CStudios Services for safety, fraud prevention, security, ban-evasion detection, and enforcement. Likewise, severe-abuse signals from other CStudios Services may affect BeSafe records. Automated systems may classify risk or prioritize review, but community operators remain responsible for independent decisions.

## 9. Your Choices and Rights

You may request access, correction, deletion, or review of personal information as described in the Master Privacy Policy. Requests involving safety records, evidence, ban entries, or fraud-prevention data may be limited where disclosure or deletion would compromise investigations, reveal enforcement methods, endanger others, or conflict with legal obligations.

You may revoke integrations, remove custom bot tokens, disconnect groups or servers, rotate keys, or stop using the Service. Some enforcement records may remain after disconnection.

Account deletion instructions, including the email-based external deletion method, are available in the [Account and Data Deletion resource](<../Account-Deletion.md>).

## 10. Contact

For BeSafe privacy questions, verification questions, or data requests, contact **administration@chillboiostudios.com** with the subject line **"BeSafe Privacy Request"**.
