# BeSafe Network Service Terms

**Document ID:** CST-TOS-002  
**Version:** 1.0  
**Last updated:** December 22, 2026  
**Effective date:** December 22, 2026  
**Applies to:** BeSafe Network  
**Contact:** administration@chillboiostudios.com  

## 1. Relationship to the Master Terms

These BeSafe Network Service Terms supplement the [CStudios Master Terms of Service](<000-CStudios-Master-Terms-of-Service.md>). They apply to the BeSafe website, dashboard, core Discord bot, custom Discord bot client hosting, VRChat scanner and group integrations, global and custom banlists, reputation systems, age-verification terminal, emergency controls, reporting and appeal systems, Developer API, and related services.

Privacy practices are described in the [BeSafe Network Privacy Notice](<../Privacy Policy/002-BeSafe-Network-Privacy-Notice.md>). Conduct rules are described in the [BeSafe Network Community and Content Guidelines](<../Community Guidelines/002-BeSafe-Network-Community-and-Content-Guidelines.md>).

## 2. Nature of the Service

BeSafe Network is a trust-and-safety system that provides cross-platform moderation intelligence, enforcement automation, reputation indicators, verification workflows, reports, evidence management, and safety alerts. BeSafe does not replace independent judgment by server owners, group owners, community moderators, or platform operators. Safety signals may be incomplete, outdated, or incorrect.

### 2.1 Distribution platforms

BeSafe Network may be offered through the web, Google Play, the Apple App Store, Windows desktop or development applications, and related administrative interfaces. Some features may be limited to web or operator-only applications. Distribution-platform rules, age ratings, privacy requirements, reporting requirements, payment rules, and account-deletion requirements apply to the relevant copy of the Service.

For an Apple-distributed copy, Apple's standard Licensed Application End User License Agreement governs the license to the application software unless we separately provide a complete custom end-user license agreement. These Service Terms continue to govern use of the BeSafe service, accounts, dashboards, APIs, bots, integrations, and backend features.

Local community operators retain sole responsibility for deciding how to configure and use BeSafe signals, whether to ban or unban a person, and how to comply with the rules of Discord, VRChat, websites, DawnChat, and other connected platforms.

## 3. Authority and Integration Eligibility

You may connect a Discord server, VRChat group, website, bot, API client, or other integration only if you are the owner or have authorization from the owner. You must accurately represent your authority and must not connect communities, accounts, groups, or credentials you do not control or lack permission to use.

## 4. Custom Discord Bot Tokens and Client Isolation

Guild operators may provide a custom Discord bot token to operate a custom-branded moderation or utility client.

- **Credential responsibility.** You represent that the token belongs to you or your server team and that you are authorized to use it. Tokens must be rotated immediately if compromised.
- **Permitted use.** Tokens are used solely to operate the configured Discord gateway connection, slash commands, moderation tasks, presence, and related features.
- **Privileged intents and permissions.** You are responsible for enabling required Discord Developer Portal intents and granting appropriate server permissions.
- **Presence and branding.** Custom statuses, activities, names, avatars, and command behavior must comply with Discord terms and must not be vulgar, deceptive, infringing, offensive, or misleading.
- **Isolation.** Custom bot configurations are logically isolated by the Service, but no system is perfectly secure. You must use least-privilege permissions and must not place unrelated secrets in bot configuration fields.

## 5. Global and Custom Banlists

Server administrators may create, link, or manage custom banlists containing Discord identifiers and VRChat user identifiers.

- **Good-faith list management.** Banlist entries must be based on genuine safety, security, fraud, exploitation, harassment, or community-protection concerns. Lists must not be used for personal harassment, discrimination, competitive exclusion, retaliation, brigading, or suppression of criticism.
- **Evidence and accuracy.** List creators should maintain accurate reasons and supporting evidence. False, misleading, or bad-faith entries may be removed and may result in enforcement.
- **Enforcement modes.** Connected servers may choose modes such as global-only, custom-only, or combined enforcement where offered. The linking administrator is responsible for the selected mode and resulting local actions.
- **No ownership of people.** A banlist entry is a moderation signal, not a determination of guilt, civil liability, or criminal conduct.

## 6. Automated Unban Pipelines and Appeals

Where automatic unban options are enabled, revocation, purge, or successful appeal of an eligible ban may trigger removal of that ban across participating Discord servers or VRChat groups. Automation may fail, be delayed, or be unavailable because of third-party platform limits, permissions, outages, or configuration errors.

Local operators may re-ban a person under lawful local rules, but must not use local re-bans to evade network decisions in bad faith or to continue harassment. Appeal decisions may be limited, delayed, or declined for severe abuse, exploitation, fraud, evasion, or legal risk.

## 7. VRChat Integrations and Group Automation

If you connect a VRChat group or account integration:

- **Banning and alerts.** If automatic banning is disabled or unavailable, the system may send staff warnings to configured channels instead of performing group bans.
- **Credentials and 2FA.** Credentials or TOTP keys used to maintain scanning or enforcement must be provided only by authorized operators and must be protected. Features may be rate-limited or suspended to comply with VRChat availability and rules.
- **Account linking.** Users may link accounts through friend-request verification, profile biography codes, or similar methods. You may only link accounts you own or control and must not manipulate verification codes or impersonate others.
- **Mutuals background checks.** Where enabled, friend-list or mutual-group information may be scanned for blacklist or safety matches. Matches are alerts for human review and do not by themselves justify automatic banning unless a separate feature is explicitly configured and lawful.
- **Emergency instance control.** Authorized moderators may be able to list or close active group instances during raids or security incidents. This power must be used only for legitimate safety reasons and not to grief, harass, or disrupt legitimate communities.

## 8. Reputation, Warnings, and Trust Classifications

Reputation scores, warning counts, Trust Index classifications, and similar signals are informational moderation tools. They are not factual findings, background checks for employment or housing, credit scores, criminal records, or professional certifications. You may not use them for unlawful discrimination, harassment, public shaming, or decisions outside legitimate community-safety purposes.

## 9. Clinical Watchlist and Evidence Dossiers

The Clinical Watchlist is a safety-monitoring label, not a medical or psychological diagnosis. Entries, investigator notes, screenshots, links, proof files, severity labels, and evidence dossiers are maintained for threat detection, audit verification, appeal review, and prevention of repeat abuse.

You may not access, distribute, alter, or misuse restricted evidence or investigator information. Submitting false evidence or attempting to manipulate investigators is a severe violation.

## 10. Developer API

Developers must comply with documented scopes, rate limits, authentication rules, and security requirements.

- API keys are sensitive credentials and must be stored securely server-side.
- API data may not be used to create a competing database, mirror, or safety service without written permission.
- Excessive scraping, abusive request patterns, credential sharing, unauthorized redistribution, or attempts to stress the network may result in key revocation.
- False data submitted through write or contribution endpoints may result in termination of the associated developer account, API keys, bots, and linked integrations.
- Developers must provide required privacy disclosures and must not use API data for unlawful surveillance, discrimination, harassment, or automated decisions unrelated to legitimate community safety.

## 11. Manual Age Verification and Anti-Fraud Rules

The BeSafe age-verification terminal is a manual review system intended to establish age status while minimizing retention of sensitive materials.

- **Eligible users may verify.** Users must satisfy the minimum-age rules in the Master Terms. Users under 18 must have parent or legal-guardian permission before submitting verification materials. Verified users under 18 may retain verified status but must not receive adult-only access or be represented as adults. Users whose verified date of birth establishes that they are 18 or older may receive adult verification where enabled.
- **VRChat synchronization.** Where supported, age status may synchronize with linked VRChat account signals.
- **Human review.** Verification submissions are reviewed by authorized human administrators. The Service does not use third-party biometric face matching for this workflow unless a future update expressly discloses it.
- **Truthfulness.** You must submit accurate, unaltered, current, lawfully possessed information. Fraudulent identification, deepfakes, stolen documents, another person's documents, manipulated images, or attempts to verify on behalf of someone else may result in permanent network restrictions, loss of appeal eligibility except where required by law or mistake is verified, and reporting to appropriate platforms or authorities.
- **No guarantee.** Completion of verification does not guarantee access to any particular server, group, role, or community. Local operators retain control over local membership, subject to law and platform rules.

## 12. Radio, Utility, and Ancillary Features

Features such as saved radio stations, utility commands, dashboards, or custom presence tools must be used lawfully and in compliance with third-party rights and platform rules. You are responsible for content streams or external media you choose to access through the Service.

## 13. Service Integrity and Suspension

We may suspend keys, tokens, scans, enforcement, custom bots, accounts, communities, or integrations where necessary to prevent abuse, comply with third-party demands, investigate fraud, protect evidence, or maintain network integrity. We may also impose rate limits, reputation thresholds, feature restrictions, or verification requirements.

## 14. Additional Liability Disclaimer

BeSafe Network is a safety tool, not a guarantee of safety. We are not responsible for local moderation decisions, server losses, community reputation, member conduct, appeal outcomes, third-party platform enforcement, or damages arising from reliance on safety signals, except as required by law. The Master Terms' disclaimers, liability limits, and indemnification provisions apply fully.
