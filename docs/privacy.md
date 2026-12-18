---
title: OWELL Privacy Policy
layout: site
lang: en
permalink: /privacy/
---

# OWELL – Privacy Policy

**Expanded-scope draft for review before publication – 18 December 2026**

## 1. Who is responsible?

OWELL (development project HUAIFIT) is an independent personal fitness and wellness application for the Omarchy Linux desktop. It is developed by Paul Lapierre, an individual developer in France. Contact for privacy questions and requests: [paul.lapierr69@protonmail.com](mailto:paul.lapierr69@protonmail.com).

The initial version is a non-commercial, single-user test project. The existing alpha uses synthetic data. Access to real HUAWEI Health data is not yet approved or active. This notice describes the intended limited test configuration; it must be confirmed against the implemented configuration before real data is processed.

## 2. What information is processed and why?

After the user has authorized access, the proposed HUAWEI Health Service Kit integration will retrieve only approved read permissions for the following categories. The existing alpha has been validated on synthetic steps, sleep, measured/resting heart rate and recorded-workout summaries. The broader categories listed below are proposed for development and testing, not represented as implemented or available today. Availability depends on the device, account, approved scopes and Huawei's data openness rules.

| Information | Purpose |
| --- | --- |
| Step counts, distance, ascent/altitude (no GPS coordinates), energy-expenditure estimates, medium/high-intensity activity, active hours, daily activity summaries | Display daily activity, movement patterns, and historical descriptive trends. Reconcile overlapping records without double counting. |
| User-set exercise goals and personal sport achievements | Display progress against the user's own existing goals and milestones without modifying them. |
| Recorded workout dates, types, durations and permitted details (e.g. pace, cadence, speed and recorded heart rate) | Display session history and compare recorded training volume and intensity. No location routes. |
| Supported sport-ability/fitness estimates, such as running ability and VO₂ max where available | Describe endurance and personal performance changes over time. |
| Weight and available body-composition measures | Display personal trends, without prescribing weight-loss targets. |
| Recorded/resting heart rate and heart-rate variability if permitted by the heart-rate scope | Display separate summaries and descriptive recovery trends, without ECG or diagnostic interpretation. |
| Sleep duration, stages/details and stress score/level | Display descriptive sleep, rest and stress patterns and compare with recorded activity. |
| Wearable oxygen saturation, body/skin temperature, and supported non-diagnostic breathing or oxygen-uptake measurements | Display recorded historical estimates and wellness trends, not clinical evaluations or medical alerts. |
| Voluntarily recorded nutrition information and totals, where supported | Display existing nutrition records alongside activity patterns without prescribing diets. |
| Measurement timestamps, source and sync status | Maintain accurate day boundaries, provenance, coverage and missing-data indicators. |
| OAuth authorization credentials and necessary account/session identifiers | Maintain the authorized read-only connection and manage its renewal and revocation. |

OWELL proposes up to one year of initial historical data before authorization, only for the selected, approved categories. This enables immediately available 7-, 30- and 90-day summaries, comparisons of consecutive 90-day periods and planned monthly/seasonal trends. Ingestion uses bounded time windows and retrieves shorter periods when sufficient; records with overlapping sources are reconciled locally. No annual view is represented as currently implemented. Read scopes will be enabled only for implemented and validated purposes accepted by Huawei. The application does not request write access, geographic routes, extended personal profile or device information, reproductive data, clinical ECG/arrhythmia records, blood pressure, blood glucose or uric acid for this test. It does not collect data for advertising, employee monitoring, insurance decisions or medical diagnosis. It does not sell personal data.

The source of the measurements is HUAWEI Health through the official Health Service Kit REST interface. If the required permissions are not granted, the app continues to work with synthetic demonstration data. Incomplete or unavailable information is identified rather than treated as zero.

## 3. Legal basis and choice

For the proposed personal-wellness features, the intended legal basis is the user's consent (GDPR Article 6(1)(a)) and explicit consent where health data is processed (Article 9(2)(a)). The user must authorize the selected Huawei permissions and explicitly agree to this stated use before real-data ingestion. The user can refuse or withdraw permission; the demonstration mode remains available. Withdrawal does not invalidate processing that lawfully occurred beforehand.

The developer will use contact information voluntarily sent by email only to respond to questions and manage requests. The intended legal basis for routine support is legitimate interest in responding to user requests, subject to applicable rights, and compliance with legal obligations when applicable. Do not send health records, account passwords or access tokens by email.

## 4. Where information is stored and who receives it

The proposed initial deployment stores authorized health observations in SQLite on the user's own computer or private server under the user's control. The local read-only analytics interface is accessible to the application through a private Unix socket or local MCP channel. Credentials are separated from analytics access. No centrally operated OWELL health-data collection service is planned for this test.

HUAWEI processes information as required by the Health Service Kit connection and user account. Its own notices and permissions apply to its services. The user's computer administrators and processes running with the same permissions may be able to access local files. The developer does not receive local health records unless the user deliberately shares them; users should not share such records for support.

The optional ChatGPT integration has been validated using synthetic data only. It is separate from the local analytics and is disabled by default. Under this proposed Huawei test scope, **no HUAWEI-derived health data will be sent to OpenAI or another AI provider**. If the optional cloud assistant is used for synthetic/demo questions, the user reviews and approves the exact outgoing request before transmission; the chosen provider receives the approved content and processes it according to its own terms and privacy notice. Users should not include real personal or health information in such requests. A future option to transmit Huawei-derived data would require confirmation of Huawei's permission, a separate assessment of safeguards and any international transfers, an updated notice, and separate explicit consent before activation.

See the relevant external notices: [Huawei privacy information](https://consumer.huawei.com/en/privacy/privacy-policy/) and [OpenAI privacy policy](https://openai.com/policies/privacy-policy/). The proposed local-only Huawei processing does not involve onward international transfer by OWELL; the separate OAuth/cloud services and the website host may process data according to their applicable notices. The optional cloud provider may process requests outside the EEA; no real health data may be transmitted under this application. Hosting-provider details must be confirmed before posting this notice publicly.

## 5. Retention and deletion

Local measurements are intended to remain in the user-controlled database only for the period needed for the chosen historical reports, including the proposed annual comparisons, or until the user deletes them. The initial Huawei historical-access scope is not itself a retention policy; retention controls and deletion must be validated before real-data ingestion. Revoking Huawei access stops further authorized ingestion but does not automatically erase existing local copies or backups. To erase local records, stop the application and follow the documented database and backup removal procedure. Contact the developer for help with this procedure. Local credentials should also be removed when disconnecting. Support correspondence is retained only as long as necessary to resolve the request and meet applicable obligations. Verify the implemented retention, deletion and revocation procedures before enabling real data.

## 6. Your rights and control

Subject to applicable law, users can request access, rectification, erasure, restriction, portability, and object to processing where the right applies. They may withdraw consent at any time and complain to a supervisory authority, including the French data protection authority [CNIL](https://www.cnil.fr/). Users may revoke Huawei permissions in their Huawei account and disable ingestion. To request assistance, contact the developer at the email address above. The developer will not ask for passwords or tokens. Local files in the user's possession remain under their control, including backups.

## 7. Security, limitations and updates

OWELL's architecture uses read-only scopes for health analytics, private local access and restricted operating-system permissions. These measures reduce exposure but do not protect against a compromised user account, insecure host or unprotected backups. The application is intended for adults, does not make legally significant automated decisions, and is not a medical device or emergency monitoring system. This notice will be updated before any material change to the authorized scopes, recipients or purposes.

## Sources for review

- [Huawei Health Service Kit application requirements](https://developer.huawei.com/consumer/en/doc/HMSCore-Guides/apply-kitservice-0000001050071707/)
- [Huawei reading historical data](https://developer.huawei.com/consumer/en/doc/HMSCore-Guides/historydata-open-0000001209921350/)
- [Huawei cloud-side open data types](https://developer.huawei.com/consumer/en/doc/hmscore-guides/data_description-0000001467889369/)
- [Huawei Health Service Kit personal data processing information](https://developer.huawei.com/consumer/en/doc/hmscore-guides/personal-data-0000001488852434/)
- [GDPR, Articles 6, 9 and 12–22](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- [CNIL transparency guidance](https://www.cnil.fr/fr/conformite-rgpd-information-des-personnes-et-transparence)
