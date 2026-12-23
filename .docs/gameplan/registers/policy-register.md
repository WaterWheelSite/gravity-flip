# Policy Register — Gravity Flip — The World Upside Down

Schema: `schemas/policy-register.schema.json`.
Owned by `modules/release-and-legal.md`; every platform-specific rule in the package points here. Source URLs were reachability-checked on **2026-12-23** (HTTP 200 via `curl -L`) before recording; numeric limits are deliberately recorded as conservative values with "verify current platform policy".

| POL ID | Platform | Rule | Source URL | Date checked | Conservative value used | Owner | Next review date |
|---|---|---|---|---|---|---|---|
| `POL-001` | Google Play | Developer Program Policies (content, privacy, deceptive behaviour, families) | https://play.google/developer-content-policy/ | 2026-12-23 | No ads, no IAP, no personal data; 13+ target; truthful store listing; verify current platform policy | Producer / legal reviewer | 2027-03-23 (and on submission day) |
| `POL-002` | Google Play | Target API level requirement for new apps and updates | https://developer.android.com/google/play/requirements/target-sdk | 2026-12-23 | Target the API level currently required by Google Play at build time; minSdk 26 (Android 8.0); verify current platform policy | Unity developer | 2027-03-23 |
| `POL-003` | Apple App Store | App Review Guidelines (safety, performance, business, design, legal/privacy) | https://developer.apple.com/app-store/review/guidelines/ | 2026-12-23 | Complete age rating and app privacy details; no tracking; no ads/IAP; verify current platform policy | Producer / legal reviewer | 2027-03-23 |
| `POL-004` | Google Play + App Store | Age rating questionnaire via IARC | https://www.iarc.cc/ | 2026-12-23 | Answer truthfully (no violence, no gore, no ads, no IAP, no UGC, no data sharing/tracking); expect Teen/12+ equivalent; verify rating outcome | Producer | 2027-03-23 |
| `POL-005` | Google Play | Data safety section requirements | https://support.google.com/googleplay/android-developer/answer/10787469 | 2026-12-23 | Declare optional analytics only (usage data: room progress, runs/rewinds/hints counts, settings categories, sanitised error codes; not linked to user; not shared; encrypted in transit; deletable); no data collected if declined; verify current platform policy | Producer / legal reviewer | 2027-03-23 |
| `POL-006` | Apple App Store | App privacy details (privacy nutrition label) | https://developer.apple.com/app-store/app-privacy-details/ | 2026-12-23 | "Data Not Linked to You": Usage Data (product interaction) optional, not used for tracking; no ATT prompt; verify current platform policy | Producer / legal reviewer | 2027-03-23 |
| `POL-007` | Google Play | Store listing requirements (assets and metadata) | https://support.google.com/googleplay/android-developer/answer/9866151 | 2026-12-23 | Provide icon 512×512, feature graphic 1024×500, ≥2 phone screenshots (plan: 6 landscape), short/long description within current limits; verify current platform policy | Producer / artist | 2027-03-23 (and on submission day) |
| `POL-008` | Apple App Store | Product page asset requirements (screenshots, icon, previews) | https://developer.apple.com/app-store/product-page/ | 2026-12-23 | Provide screenshots for currently required device sizes (captured from release build), 1024×1024 icon, optional app preview; verify current platform policy | Producer / artist | 2027-03-23 (and on submission day) |
| `POL-009` | ESRB | Rating categories and content descriptors | https://www.esrb.org/ratings-guide/ | 2026-12-23 | Use IARC questionnaire for digital storefronts; family-safe content descriptors (no violence, no gore, no gambling, no ads, no IAP); verify | Producer | 2027-03-23 |
| `POL-010` | PEGI | Age rating categories | https://pegi.info/ | 2026-12-23 | IARC PEGI questionnaire; expect PEGI 7/12 (ASM); verify outcome | Producer | 2027-03-23 |

Rules:
- One row per platform rule, limit, age rating, privacy rule, store asset requirement or portal constraint.
- Source URL must be a real link to the policy page checked; include the date checked.
- Use the conservative value where a limit or rule is uncertain; say "verify current platform policy" in the consuming section.
- Owner and next review date are required; expired rows are re-checked before release.
- If a policy changes before build, update the row, any affected requirement and test, and record a `DEC` entry.

Notes:
- Desktop distribution at launch is direct download (no storefront fixed, ASM-002); if a desktop storefront or web portal is chosen later, add `POL` rows before submission.
- Regional privacy laws (GDPR, CCPA/CPRA, COPPA) are flagged for legal review in `release-legal.md` §5.2; no `POL` row is recorded until legal review confirms the source page.
- Check method: 2026-12-23 `curl -s -o /dev/null -L -w '%{http_code}'` returned HTTP 200 for all 10 URLs. Policy content was not legally interpreted; conservative values are carried forward for legal review before submission.
