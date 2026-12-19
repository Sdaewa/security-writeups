# Trace Labs Search Party — Write-up: Network Analysis on a Low-Footprint Subject

**Case type:** Missing adult, open case  
**Event:** Trace Labs Search Party, 2026  
**Team role:** OSINT collection and analysis  
**Data handling:** All persons, accounts, places, organizations, dates and case IDs are replaced by placeholders. Medical, behavioral and address details are removed. The full evidence set stays inside the event, as the ROE requires.

---

## 1. Summary

SUBJECT had almost no personal online presence. A direct search on SUBJECT gave very little. We changed the approach to **network analysis**: we used public records to set identity anchors, then collected context from family members' public comments on missing-persons pages.

| # | Category | Finding | Confidence |
|---|---|---|---|
| 1 | Employment | Employer and job title, from two sources | Likely |
| 2 | Advanced Subject Info | An address not in the case brief, consistent with the last-seen area | Roughly even |
| 3 | Family | Two family members, verified by their public comments about SUBJECT | Likely |
| 4 | Advanced Subject Info | A known long-distance travel habit, from a family member | Roughly even |
| 5 | Advanced Subject Info | A destination that the family suspected (LOCATION-6) | Roughly even |
| 6 | Advancing the Timeline | A reported contact from SUBJECT after DLS, from LOCATION-5 | Roughly even |
| 7 | Advanced Subject Info | A route hypothesis that joins 5 location data points on one corridor | Roughly even |

Item 6 was sent to Staff for approval, because it shows activity after DLS. The source of item 6 was disclosed to the coach (see section 5).

The most important analytical result is the **route hypothesis** (section 4). Three independent sources, each weak alone, fit one travel corridor from the last-seen location to LOCATION-5.

---

## 2. Rules we worked under

- Passive collection only. No contact with SUBJECT, family, friends, witnesses or organizations.
- No follows, likes, comments, messages or friend requests.
- Logged-out viewing, or sock-puppet accounts only.
- News, law-enforcement sites and missing-persons aggregators used for context only, not as submission sources.
- Any sign of activity after DLS: send to the coach for a ruling before submission.

---

## 3. Method

1. **Identity anchors.** Cross-match name, age and date of birth across a public-records aggregator and a professional-network profile. Result: employer, job title, address history.
2. **Corroboration.** Confirm the employer and job title on the professional profile (logged out).
3. **Network analysis.** Find family members and associates in public comment threads on missing-persons pages. Verify each relationship from the content of the comments, not from the name alone.
4. **Geographic analysis.** Put every location data point on one map. Test whether the points fit one route, with public road-network data.

**Why this approach:** a low digital footprint means the subject's own accounts give little. The people who search for the subject publish new context in public. That context is often not in the case brief.

---

## 4. Route hypothesis

| # | Location | Source | Confidence |
|---|---|---|---|
| 1 | LOCATION-1 (last seen) | Case brief | Confirmed |
| 2 | LOCATION-2 (transit hub) | Case brief | Confirmed |
| 3 | LOCATION-3 (possible sighting) | WITNESS-1, public comment | Unlikely |
| 4 | LOCATION-4 (highway interchange) | Public road-network data | Verified infrastructure |
| 5 | LOCATION-5 (city in a neighboring state) | FAMILY-2, public comment | Roughly even |

**Analysis:** the road at LOCATION-3 ends at the interchange at LOCATION-4. That interchange connects directly to LOCATION-5 on one highway. Each reported point is further along this same corridor. The pattern is consistent with the travel habit that FAMILY-1 described.

**Submitted as:** Advanced Subject Info — "information about where the MP might have gone". It combines three independent sources into one hypothesis.

**Proposed tests for law enforcement (handed over through the event only):** traffic-camera footage on the corridor for the date window, transit and rideshare records toward LOCATION-5, and hospital and custody registries at LOCATION-5 checked through official channels.

### Limitations
- Items 5 and 6 each come from a single secondhand family report.
- WITNESS-1 said they were not sure of the identification. No follow-up reply was found.
- A route that fits the data does not rule out other routes. We did not find evidence that disproves the hypothesis, but we also had little data to test it with.

---

## 5. Sourcing issue: comments on an official page

Family comments were posted on a missing-persons organization's page. Missing-persons aggregators are on the source blacklist. But the content came from a family member, not from the organization.

We did not decide this ourselves. We disclosed it to the coach and asked for a ruling before the submission counted.

**Lesson:** when a source is in a grey area under the ROE, disclose it and let the coach decide. Do not decide in your own favor.

---

## 6. What we learned

1. **Low footprint → pivot to the network.** When SUBJECT's own accounts are quiet, the family and associates are the best source of new context.
2. **Combine weak points into one tested hypothesis.** Several weak data points that fit one verified route are stronger than any one point alone. Label the confidence of each point separately.
3. **Flag timeline leads before submission.** Anything that suggests activity after DLS goes to the coach first.
4. **Keep family reports separate from facts.** A family member's report is a single source, not a confirmation.

---

## 7. After the event

- All findings handed over through the event only.
- Local case files secured or deleted according to event rules.
- No further investigation or contact outside the official process.
