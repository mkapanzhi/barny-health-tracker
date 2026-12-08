# Google Play Data safety: proposed answers

Status: DRAFT. Do not submit until the checks in `privacy-audit.md` (section "Unknown") are closed. Google defines "collect" as transmitting data off the device, including by libraries and SDKs. Data processed only on the device does not need to be disclosed as collected. Google's review does not verify answers; the developer is responsible for accuracy.

| Form section / question | Proposed answer | Rationale | Needs confirmation |
|---|---|---|---|
| Does your app collect or share any of the required user data types? | No | Pet name, species, photo, measurements and events are stored locally; no transmission found; no ads, analytics or crash SDK in direct dependencies | Merged manifest, release runtime dependency tree, traffic capture |
| Is all collected data encrypted in transit? | Not asked when the first answer is No. Do not answer "N/A" manually | Question applies only if data is collected or shared | Appears only if the answer above changes |
| Do you provide a way to request data deletion? | Not asked when the first answer is No | Same | Same |
| Data types, usage and handling | Skipped | Nothing collected or shared | Same |
| Photos, health info, calendar events | Not declared | Photos: user-selected file copied to private storage. "Health info" means the user's own health; the app stores pet records. "Calendar" means the device calendar; the app uses its own database | Re-check if a future version transmits any of it |
| Support emails | Not declared in the form | Sent by the user outside the app; described in the Privacy Policy | None |
| Account creation and account deletion URL | Not applicable | No accounts | None |
| Privacy policy URL | `https://mkapanzhi.github.io/barny-health-tracker/privacy-policy/en.html` after Pages is enabled and the page opens without login | Required to complete the form | Verify URL is public, not a PDF, not geo-restricted |
| Local deletion vs deletion request | Local deletion exists for single measurements and events; no developer-held user data exists | Do not mark "deletion request: Yes" mechanically | n/a |

If any SDK that sends data off the device is added later, redo this form and update the policy first.
