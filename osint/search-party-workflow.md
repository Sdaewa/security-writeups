# Trace Labs Search Party — Investigation Workflow
*Version: October 2026*

Use this workflow for each SUBJECT in a Trace Labs Search Party. Every step is passive. The official ROE for the event has priority over this document.

## ROE gate

Do this check before every action. If one answer is "yes", do not do the action. Ask your coach in the private Discord thread.

1. Can the action send a notification, view record, or request to a person?
2. Does the action write, change, or register data on a service (login, password reset, sign-up with the SUBJECT's email or phone)?
3. Does the action contact the SUBJECT, family, friends, law enforcement, or media?
4. Does the action need a payment or a download from an illegal source?
5. Does the action share case data outside the event?

| Action | Status | Note |
|---|---|---|
| View a public profile while logged out | Permitted | Preferred method |
| View a profile with a sock puppet | Permitted, with a check | Not on platforms that show viewers (for example LinkedIn with visibility on). Set the account to private mode first. |
| Search engines, archives, cached pages | Permitted |  |
| Reverse image search, EXIF review | Permitted | Use copies, not the original account |
| Archive a public page (Wayback, archive.today) | Likely permitted | Does not alert the person. Confirm with the coach if not sure. |
| Data behind a free login (no trial, no payment) | Permitted | Official ROE accepts it |
| Breach data lookups | Check event rules | Do not download breach files from illegal sources |
| Like, follow, friend, tag, comment, message | Prohibited | Immediate disqualification |
| Password reset or "forgot account" lookup | Prohibited | Includes entering an email to see if an account exists |
| Register the SUBJECT's email or phone on a service | Prohibited |  |
| Call, text, or email any person | Prohibited |  |
| Paywalled data | No points | Cannot be verified by judges |
| Report findings directly to LE or media | Prohibited | Trace Labs sends the report. Exception: immediate danger, see Escalation. |

**Source restriction**: Do not use news/media, law enforcement sites, or missing persons aggregators as submission sources. Use them only for context. Exception in the official ROE: news about previous disappearances is allowed.

## Phase 0 — Preparation

Complete these items before the event starts. Do not create accounts during the event.
- [ ] Read the official ROE and scoring page for this event again. Rules change between events.
- [ ] Aged sock puppet accounts for each main platform. No real data. No link to team members.
- [ ] Kali VM with the Trace Labs OSINT tools: update the tools, take a clean snapshot, and use one browser profile per sock puppet.
- [ ] VPN with an exit in the SUBJECT's region (local search results).
- [ ] Screenshot tool that records full pages (for example Hunchly, FireShot, or browser full-page capture).
- [ ] Folder structure per SUBJECT: case-ID/SUBJECT/{raw,screenshots,notes,submitted}.
- [ ] Evidence log file and hash script from Phase 3 ready and tested.
- [ ] Team roles assigned (see Team roles).
- [ ] Coach thread requested once for the team in Discord.

**Tool ROE check (VM)**: a tool on the VM is not automatically passive. Before you run a tool, read what it sends.
- Prohibited: tools that test if an email or phone is registered through sign-up, login, or password-reset pages (for example holehe and similar "account checker" modules). The ROE bans exactly this.
- Permitted: username tools that only request public profile URLs (Sherlock, Maigret, WhatsMyName). Confirm each hit by hand.
- Check first: tools that log in with a sock puppet session to a platform. The platform can record the view, and some platforms show viewers.
- Revert the VM to the clean snapshot between events.

**Data handling**: case data stays on team devices and inside the event. After the event, delete or encrypt the case folders. Do not post case details, screenshots, or names in write-ups.

## Phase 1 — Plan

Read the case brief first. Write down only what the brief states (FACT). Then write questions and hypotheses. Time: 15 minutes per SUBJECT.

**Baseline from the brief (FACT)**: name variants, age, Day Last Seen (DLS), LOCATION-1 last seen, physical description, known accounts. Do not submit data that is already in the brief.

| Category | Points | Key questions |
|---|---|---|
| Location | 5,000 | Where was SUBJECT in the last 24 hours, or where will SUBJECT verifiably be? (Leadership approval) |
| Advancing the Timeline | 1,000 | Is there activity by SUBJECT after DLS? Which account, which date? Why is it SUBJECT and not another person? (Staff approval) |
| Day Last Seen | 250 | What clothing, hair, mood, or events on DLS are not in the brief? |
| Advanced Subject Info | 250 | Tattoos, scars, medical conditions, vehicles, dating profiles, previous disappearances, posts about where SUBJECT may be |
| Basic Subject Info | 50 | Which aliases, handles, emails, phone numbers, profiles does SUBJECT use? |
| Employment | 50 | Which employer or school? Supervisor? Date range? Feelings about it? |
| Romantic Partners | 50 | Is there a verified partner? What proves the relationship? |
| Family | 10 | Who is verified family? What proves the legal or close connection? |
| Friends | 10 | Who has meaningful interaction with SUBJECT (photos together, tags, events), not only likes? |

**Hypotheses**: write at least 3 that compete. Example set:
- H1: SUBJECT left voluntarily and is with a known associate (FRIEND-1 or a partner).
- H2: SUBJECT moved to a new area (LOCATION-2) and uses a new or old account.
- H3: SUBJECT is in danger or under the control of another person.
- H4: SUBJECT has no online activity after DLS.
For each hypothesis, write: what evidence would support it, and what evidence would disprove it. Collect for both.

**Next 3 pivots**: (1) Confirm the primary handles and name variants. (2) Find the account with the most recent activity. (3) Identify the closest associates from interaction, not from follower lists.

## Phase 2 — Collect

Work from the most reliable source to the least reliable. Timebox each pivot to 10 minutes. If one hour gives no result on a SUBJECT, change approach or SUBJECT.

1. Primary accounts of SUBJECT (from the brief or found in step 2). Look at the most recent post first, then the post dates near DLS.
2. Username and name pivots: search the handles on other platforms (username enumeration tools that only read public pages, for example WhatsMyName or Sherlock). Manually confirm each hit. A matching username is not proof.
3. Associates: tagged photos, comments with replies, shared events. Record FRIEND-1, FRIEND-2 with the proof of the connection.
4. Associate accounts: look for posts about SUBJECT after DLS, posts with SUBJECT in the photo, and "have you seen" posts with new detail.
5. Images: reverse image search (Google Lens, Yandex, Bing, TinEye). Check EXIF on original files only. Look for landmarks, signs, uniforms, vehicles, plates.
6. Employment and education: professional profiles (logged out), staff pages, school team rosters, local business posts.
7. Public records and registries that are free and legal in the jurisdiction: court records, business registries, marketplace listings, wish lists.
8. Archives: Wayback Machine and cached copies for deleted posts or old profile data.
9. Infrastructure (if SUBJECT has a site or domain): WHOIS history, DNS, certificate transparency (crt.sh), hosting.

**Pivot rules**:
- Every new identifier (handle, email, phone, photo) starts a new pivot. Log it before you follow it.
- Record the content date and the capture date for each item.
- Stop a branch if it moves away from the SUBJECT and the associates by more than two steps.

**Next 3 pivots after collection**: (1) The newest dated item that can be SUBJECT after DLS. (2) Associates with posts near DLS. (3) Images with location clues.

## Phase 3 — Process

Record every item in the evidence log at the time of capture. Do not wait until the end of the event.

| Field | Format | Example |
|---|---|---|
| Item ID | SUBJECT-NNN | SUBJECT-014 |
| Source URL | full URL | (live link) |
| Archive URL | Wayback or archive.today | (archive link) |
| Content date | YYYY-MM-DD, as shown on the page | date of the post |
| Capture date | YYYY-MM-DDTHH:MM:SSZ (UTC) | time you saved it |
| Screenshot file | SUBJECT-NNN_platform_YYYYMMDD.png |  |
| SHA-256 | 64 hex characters |  |
| Claim type | FACT / INFERENCE / ASSUMPTION |  |
| Category | flag category | Basic Subject Info |
| Independent source 2 | Item ID or "none" |  |

**Capture script** (local, writes the hash and UTC time for each new screenshot to the log):
```python
# capture_log.py — usage: python capture_log.py <file> <source_url> [archive_url]
import csv, hashlib, sys, pathlib
from datetime import datetime, timezone

f = pathlib.Path(sys.argv[1])
row = {
    "file": f.name,
    "sha256": hashlib.sha256(f.read_bytes()).hexdigest(),
    "capture_utc": datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"),
    "source_url": sys.argv[2],
    "archive_url": sys.argv[3] if len(sys.argv) > 3 else "",
}
log = pathlib.Path("evidence_log.csv")
new = not log.exists()
with log.open("a", newline="") as fh:
    w = csv.DictWriter(fh, fieldnames=row.keys())
    if new:
        w.writeheader()
    w.writerow(row)
print(row)
```

**Process rules**:
- Remove duplicates: one item of evidence is submitted once only, in the highest relevant category.
- Make all dates ISO 8601. Convert time zones to UTC and record the original zone.
- Mark two sources as NOT independent if one copies the other (repost, screenshot of a post, same origin article).
- Label each claim FACT, INFERENCE, or ASSUMPTION. A claim with no source is UNVERIFIED.

**Next 3 pivots**: (1) Items with only one source. (2) Items where the content date is not clear. (3) Gaps in the timeline around DLS.

## Phase 4 — Analyze

Test each hypothesis against all evidence. Look for evidence that disproves it, not only evidence that supports it.

| Evidence item | H1 | H2 | H3 | H4 |
|---|---|---|---|---|
| SUBJECT-NNN | Consistent / Inconsistent / Neutral |  |  |  |

**Rules**:
- The hypothesis with the fewest "Inconsistent" marks is the strongest. The number of "Consistent" marks is less important.
- Account attribution (is ACCOUNT-1 really SUBJECT?) needs at least 2 independent links: for example same photo, same associates, same location, same writing style, cross-links between accounts.
- Activity after DLS is not proof that SUBJECT is active. Another person can use the account. Look for selfies, unique details, or replies only SUBJECT can give.
- Confidence words: Almost certain, Likely, Roughly even, Unlikely, Remote. Use only these.

**Bias checks**:
- Confirmation bias: did you search for evidence against your favorite hypothesis?
- Anchoring: did the first finding control the direction of the search?
- Same-name error: is this a different person with the same name or username?
- Recycled media: is the photo older than its post date? Use reverse image search to find the first copy.

**Next 3 pivots**: (1) Evidence that can disprove the strongest hypothesis. (2) A second independent source for each key claim. (3) The date of any image that supports activity after DLS.

## Phase 5 — Submit

Write each flag so that a coach with no context can approve it in one minute. Coaches often review several teams and do not see your earlier submissions.

**Template**:

```text
Category: <flag category>
URL: <direct link; for a video, link with timestamp>
Finding: <one sentence: what the evidence shows>
Link to SUBJECT: <how this connects to SUBJECT — tag, photo, cross-link, relationship proof>
Relevance: <why it helps find SUBJECT>
Dates: content <YYYY-MM-DD>, captured <YYYY-MM-DDTHH:MMZ>
Screenshot: <file name, claim visible and highlighted>
```

**Review checklist (each submission)**:
- [ ] Relevance: it helps find SUBJECT.
- [ ] Proof: the screenshot shows the claim clearly.
- [ ] Explanation: a judge understands it without other context.
- [ ] Link: the connection to SUBJECT is shown, not stated only.
- [ ] Category: correct category, not a higher one to get more points.
- [ ] Source: not news, law enforcement, or a missing persons aggregator.
- [ ] Not already in the case brief and not submitted before.

**Do not**: submit every follower as a friend, submit speculation, or re-submit a rejected flag without new evidence. Dispute low-value flags (under 150 points) only if they hold critical information.

## Team roles, timebox and escalation

| Role | Task |
|---|---|
| Lead | Keeps the hypothesis table, assigns pivots, does the final review of each flag |
| Collector 1 | SUBJECT accounts and username pivots |
| Collector 2 | Associates, family, partners, employment |
| Verifier | Images, dates, second sources, ROE check before risky actions |

A team has 4 members maximum. With fewer people, the Lead also does the Verifier task.

**Timebox**:
- Plan: 15 minutes per SUBJECT.
- Each pivot: 10 minutes, then log and move.
- No result in 1 hour on a SUBJECT: change approach or change SUBJECT.
- Every hour: Lead reviews progress, the hypothesis table, and submissions not yet reviewed by the coach.

**Escalation — immediate danger**: if a finding shows immediate danger to a person, stop. Tell the coach and the event staff at once in the coach thread. Do not contact the person and do not act yourself. If a life is at risk now and staff do not respond, call the local emergency number.

**Stuck**: write down which data would solve the problem (for example: a confirmed handle, a photo dated after DLS, the employer name). Then search for that data only.

## Tool matrix

Use the data type you hold to select the tool. Each output is the input for the next row. The VM tool set changes between releases, so check which tools your VM has before the event: which sherlock maigret phoneinfoga h8mail theHarvester instaloader exiftool yt-dlp spiderfoot.

| Input you hold | Tools | Use case | ROE | Output → next pivot |
|---|---|---|---|---|
| Full name, name variants | Search engine operators ("first last" + city, school, team), skiptracer, free people-search sites | Find profiles, records, associates, employer | Permitted. Paywalled results give no points. | Usernames, locations, family names → Username, Associates |
| Username, handle | Sherlock, Maigret, WhatsMyName | Find the same handle on other platforms | Permitted: they request public profile URLs only. Confirm each hit by hand. | New accounts, profile photos, bios → Photo, Associates, Activity |
| Email address | h8mail (breach lookup through APIs), Infoga, theHarvester, search engines | Find breaches, linked usernames, linked domains | h8mail and Infoga: permitted. theHarvester: passive sources only, no DNS brute force. Any account-checker that uses sign-up or reset pages (holehe type): prohibited. Buster: check what each module sends first. | Usernames, old passwords not used, linked names → Username, Domain |
| Phone number | PhoneInfoga (local, search, and API scanners), search engines | Country, carrier, line type, public posts with the number | Permitted. Do not call or text. Do not add the number to a messaging app (it can show you as a contact). | Region, linked names, ads → Location, Name |
| Photo, video | Google Lens, Yandex Images, TinEye, Bing; exiftool, Exifprobe; yt-dlp for public video | First copy of an image, EXIF date and GPS on original files, place clues | Permitted. Do not download or view Stories on platforms that show viewers. | Date of first post, location clues, people in photo → Location, Activity, Associates |
| Location clue (sign, landmark, shadow) | Google Maps and Street View, Google Earth Pro, OpenStreetMap with Overpass Turbo, SunCalc | Geolocate the scene; estimate time from shadows | Permitted | Coordinates, area → Activity check against DLS; Location flag only with exact place in last 24 h |
| Domain or personal website | WHOIS history, crt.sh, Wayback Machine, Sublist3r, Shodan (database search), Metagoofil | Owner data, subdomains, old versions, document metadata (author names) | Permitted: database lookups. Sublist3r: no brute force (-b). No port scans or active scans. A direct visit to a site the SUBJECT controls logs your IP: use the VPN. | Emails, names, usernames → Email, Username |
| Associate account (FRIEND-1, family, partner) | Platform search while logged out, Instaloader on public profiles, Wayback Machine | Posts about SUBJECT, tags, photos with SUBJECT, "have you seen" posts with new detail | Permitted while passive. No follow, like, or comment. A sock puppet login can record a view: check the platform first. | New dates, clothing on DLS, places → Activity, DLS flag |
| Activity and dates | Platform timestamps, Wayback Machine, archive.today, Maltego or Obsidian for the timeline | Build the timeline; find activity after DLS | Permitted | Activity after DLS → Advancing the Timeline (needs proof it is SUBJECT) |
| Automation (several types) | SpiderFoot, recon-ng, sn0int | Bulk collection from one seed | Use SpiderFoot in Passive mode only. Check every recon-ng or sn0int module before you run it: some modules are active. | Many leads; confirm each by hand before you log it |

Start from the brief. Every account you confirm gives new identifiers: log each one and send it back to the identifier row before you follow it. Submit from any level when the evidence is complete; do not wait for the bottom row.

## Sources

- Search Party Rules of Engagement — Trace Labs Docs
- Categories & Scoring System — Trace Labs Docs
- Participant Guide — Trace Labs Docs (revision 1.3.1, October 9, 2026)
