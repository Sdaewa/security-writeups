# Trace Labs Search Party — Write-up (1st Place, October 2026)

**Case type:** Bonus case (missing adult, follow-up from a previous Search Party)  
**Date:** 2026-10-24  
**Result:** Team 1st place — 17 submissions, 2,720 points ([badge](https://factory.cancred.ca/obv3/credentials/03a0ae2697c7f00f07e7cbaa3d649894b800cc5c))  
**Team role:** OSINT collection and analysis  
**Data handling:** All persons, accounts, IDs and URLs are replaced by placeholders. The full evidence set stays inside the event, as the ROE requires.

---

## 1. Summary

The case started with a NamUs entry and a law-enforcement case number. Public sources identified the case quickly. The previous Search Party had already found and listed the main accounts, the family, friends, employer and school. Intel on that list gave no points.

We focused on what the list did **not** contain. Three of our submissions were accepted:

| # | Category | Finding |
|---|---|---|
| 1 | BASIC_SUBJECT_INFO | A travel-platform account of SUBJECT (ACCOUNT-1), linked by name, city and school |
| 2 | BASIC_SUBJECT_INFO | A Google Maps contributor profile (ACCOUNT-2), linked through the verified email |
| 3 | ADVANCED_SUBJECT_INFO | A review on ACCOUNT-2 that shows a repeated routine place (LOCATION-1) on earlier trips to the city, 1.7 km from her last accommodation |

Other submissions (a résumé profile with 2 previous employers, and a no-point lead about music-account records) were made late; their status is not recorded here.

The most important analytical result came at the end: an **undocumented 5-day gap** at the start of the trip, and an unconfirmed claim that explains four facts which did not fit together. It was handed over as an open lead.

---

## 2. Rules we worked under

- Passive collection only. No contact with SUBJECT, family, friends, witnesses or businesses.
- No follows, likes, comments, messages, friend requests or donations.
- Logged-out viewing, or sock-puppet accounts only. No profile views on platforms that show viewers.
- No password resets or account-recovery flows to test emails. No tools that use those flows.
- No downloads of breach data or stealer logs.
- No face comparison by the assistant. Account links were based on non-facial evidence only.
- Any sign of activity after the last confirmed sighting: report to the judges at once.

---

## 3. Method

1. **Plan.** Key questions per flag category, and 4–5 hypotheses (environmental/medical incident, departure to another city, third-party involvement, alive and unreported).
2. **Collect.** News and official sources first, then forums, then account enumeration.
3. **Process.** One timeline with content dates and sources. Conflicts listed, not hidden.
4. **Analyze.** For each hypothesis, look for evidence that disproves it. Confidence words only: Almost certain, Likely, Roughly even, Unlikely, Remote.
5. **Submit.** One fact per submission, with the link to SUBJECT stated in the evidence.

**Evidence capture for every item:** source URL, archive URL, capture time (UTC), screenshot file name, SHA-256, and the **content date** (not only the capture date).

---

## 4. What worked

### 4.1 Read the case brief for gaps, not only for facts
The brief listed account URLs, family, friends, one employer and one school. It did not list content, routine places, earlier employers, or anything between the first flight and the first hostel. Every accepted submission came from these gaps.

### 4.2 Email → Google account ID → Maps contributions
A passive email lookup returned the Google account ID of the verified email. The Maps contributor page for that ID was not on the list. It held one review and one photo:
- The review showed a routine place on earlier trips (accepted, 250 pts).
- The photo matched a trip described on ACCOUNT-1, which gave a second, independent link between the two accounts.

### 4.3 School and employer as link evidence
A same-name account is not enough. ACCOUNT-1 named the same school as the verified intel. A résumé profile named the same current employer and school. These matches turned "same name" into "Almost certain".

### 4.4 Decoding upload times from public image URLs
Profile-image IDs on one social platform are time-based IDs, and banner URLs contain a Unix timestamp. Decoding them shows when the account was created and when the images last changed — without any interaction with the account. Result here: all images were set on the account creation day, ten months before the disappearance. Negative, but fast and conclusive.

### 4.5 Public playlist "date added"
A music account showed public playlists with "date added" values. The newest addition was two days before the trip. Negative for the timeline, but it showed the account was active in 2026, which is a records lead for law enforcement.

### 4.6 Distance analysis on verified coordinates
Straight-line distances between verified places tested claims in the brief and in the news:
- The last confirmed point is 8.7 km north of the hill named in her last message, and the bus she took has no stop near that hill.
- The mountain trailhead named in early reports is 27.8 km from the last confirmed point — not reachable on foot that afternoon.
- The routine place from submission 3 is 1.7 km from the hostel.

---

## 5. What did not work (and why)

| Approach | Result | Lesson |
|---|---|---|
| Username enumeration on generic handles | ~140 hits, none linked | Common first-name handles are noise. Enumerate only distinctive handles. |
| Enumeration on verified handles | Most hits were other people or false positives | Check display name, country and language before you record a hit. A 200 status is not an account. |
| Hiking and fitness platforms | One same-handle profile showed another first name; others had no link | Search engines index these platforms poorly. Absence in search is not absence. |
| Phone-number scanner | Only generated search queries | Run the queries yourself; the tool does not. |
| Code-hosting search on the verified email | 0 users, 0 commits | Test assumptions ("she is into tech") before you spend time on them. |
| Sourced news facts absent from the brief | Probably low value | Law enforcement already has facts from its own report. New intel means new to law enforcement, not only new to the list. |

### False-positive patterns we saw
- A site listed as "Claimed" with HTTP 400, 404 or 500.
- A "hit" whose URL is only the site's home page.
- Very fast responses (<1.5 s) from sites that answer 200 for any name.
- A tool extracting a different username that only **contains** the searched string.
- Services that closed years ago.

---

## 6. Analysis notes

### 6.1 Conflicts we resolved or flagged
- **Recording date of a key video.** The brief gave three dates. The earliest upload of identical footage limits the latest possible recording date. Proposed as a 10-minute test.
- **Message date.** The "hike" message was sent the evening before, close to the place named in it. The next day she travelled past that place to the end of the bus line.
- **Copy chains.** Many regional articles were the same syndicated story. Counted as one source.
- **A sidebar date** on an old article made an unrelated 2018 event look like 2026. Discarded.

### 6.2 The open lead handed over
- The first flight and the first hostel are five days apart. Nothing documents those days.
- One secondhand source claims she stayed in the mountain area during that time. Confidence: Roughly even (single, secondhand source).
- If true, it explains four facts at once: the "last shared photo" location, an early scent track at a trailhead, the later police statement that she was not there on the last day, and early "last seen near the mountain" reports.
- It also means she knew the area, and on the last day she was at its gateway with no car. That raises the question of a ride.
- **Tests proposed:** post date of the "last shared photo", terrain geolocation of a known photo background, the original source of the claim, and a list of local lodging for law enforcement (no contact).

---

## 7. Mistakes and corrections

- **Wrong store on the map.** Two stores of the same chain are 270 m apart. The first choice was wrong; the brief corrected it.
- **Overrated submissions.** A batch of news-sourced facts was drafted as "points". They were probably known to law enforcement. Corrected before submission.
- **Placeholder in a script.** A template value was left in a command and failed. Use real values in commands sent to teammates.
- **Shell escapes.** A `\;` inside a loop broke the shell. macOS needs `shasum -a 256`, not `sha256sum`.

---

## 8. Checklist for the next case

1. Read the brief and list what is **not** in it.
2. Build one timeline with content dates and sources. Mark every conflict.
3. Pivot from verified identifiers (email, phone, IDs) before you enumerate usernames.
4. For each account: one strong link, or two medium links. Same handle alone is never enough.
5. Prefer data that law enforcement does not have.
6. Decode IDs and timestamps before you scroll.
7. Record negative results — they save your team time.
8. Keep facts, inferences and assumptions separate in every note.
9. Look for a hypothesis that explains several conflicting facts at once.
10. Capture first, analyze second.

---

## 9. After the event

- All findings handed over through the event only.
- Local case files secured or deleted according to event rules.
- Sock-puppet sessions closed.
- No further investigation or contact outside the official process.
