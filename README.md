# Burn-Down Open Sign That Public Reports Can Dim but Only a Staff Press Can Relight

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital & Information Technologies](https://unpatentable.org/innovation/?domain=digital-information-technologies)
**Subdomain:** [Knowledge Discovery](https://unpatentable.org/innovation/?domain=digital-information-technologies&subdomain=knowledge-discovery)

---

### Why We Invented This Technology
People who look up whether a clinic, pharmacy, food bank, government office or shop is open cannot tell if the posted hours are true today or were left unattended years ago, so they cross-check several pages, phone ahead or risk a wasted trip. In US surveys, 76% of consumers said wrong online hours had made them mistime a visit within a year ([BrightLocal, 2021](https://www.brightlocal.com/research/business-listings-trust-report/)), and 66% said bad listing details of any kind had disrupted an actual or attempted visit ([Data Axle, 2026](https://www.prnewswire.com/news-releases/bad-data-is-costing-businesses-customers-and-the-numbers-prove-it-302746070.html)); both firms have a commercial interest in listing data, and global figures are not established. Most failures cost only minutes, but for someone who gave up a shift, paid a bus fare or needed medicine, one can mean lost pay or delayed care, and if nothing changes small under-staffed places will keep showing outdated hours that search engines and AI assistants repeat with confidence.

### The Innovation
## Abstract
A plug-in puck becomes the switch for a premises' existing OPEN sign, making the sign itself the online record. Each press buys a finite "burn". When the burn runs out, the sign blinks, then goes dark, and online "open" lapses to "not known". A visitor who finds a locked door cannot change the status. A report only makes the real sign blink, and one staff press restores it. The puck can emit only two pre-committed value sequences, "lit" and "resting", and silence always means unknown. The new element is this asymmetric rule, in which the public can dim and only the premises can relight. It targets stale hours without web staff, routine updates or tracking.

## Background & Prior Work
Online hours are statements that never decay. Existing remedies include owner-edited special hours, schema.org opening-hours markup, user-suggested edits and automated verification calls. Each needs an editor, trusts a crowd or interrupts staff.

The closest prior art found is the "Reporting open sign" family ([US 9,489,874](https://patents.google.com/patent/US9489874), US 9,626,883). It describes an internet-connected sign whose switching-on reports the store open and whose missed check-ins imply closure. A related application, [US 2018/0032946](https://patents.justia.com/patent/20180032946), adds alerts when a store fails to open on schedule. A sign that reports itself is therefore **not** claimed as new here.

This concept reverses two of that family's assumptions: silence never means closed, and a lit sign is not believed indefinitely. It also adds a public challenge channel that acts through the lamp, never directly on the record.

## Competitive Landscape & Strategic Edge
Map and directory platforms compete on inference from calls, edits, website crawling and aggregated location. Smart-plug and door-sensor vendors sell automation to owners. Both groups overlook that the premises already makes a daily, public, physical statement of intent by lighting its sign. Connected signs capture that statement but inherit its weakness, because a sign left on overnight reports "open" all night. Platforms have little reason to display "we don't know", yet that admission is what makes "open" believable. The advantage here is that street and web share one switch, errors expire by themselves, and disputes are settled at the counter with one press instead of by moderators.

## Core Concept
**Principle.** Bioluminescent organisms glow only while reactants last, flash when disturbed, and fall dark when spent. The design copies all three behaviours: *burn-down*, *disturbance flash* and *default darkness*. The inversion is that hours are not posted and then checked. Every claim is dying from the moment it is made, and an ordinary habit renews it.

**Hardware.** The puck sits between the wall socket and the sign, with a large push-button on it or on a short cord. The sign's own switch stays on, so the puck replaces one switch action with another. It contains:
- a solid-state relay (sign load up to 200 W)
- a mains power-metering chip resolving about 1 W
- a microcontroller
- an LTE-M/NB-IoT modem with prepaid SIM
- a real-time clock with coin cell

There is no camera, microphone or phone scanning, and no Wi-Fi setup. Sites without a lit sign receive a basic LED one.

**States.** One press lights the sign and another turns it off. After a power failure the sign never relights by itself, and wall timers are not used, so "open" always traces to a recent human press.

| Physical state | Puck emits | Public display |
|---|---|---|
| Pressed on, lamp power confirmed, burn remaining | Glow value | "Open: sign lit, checked 6 min ago" |
| Pressed off | Ember value | "Closed: sign off" |
| Burn spent, lamp failed, power or network lost | Nothing | "Not known: last lit Tue 17:50" |

Lamp power is confirmed when the highest reading in a 10-second window exceeds half the learned normal value (at least 1 W), which tolerates animated signs. Closed claims also decay: after 14 days without a glow, the display becomes "Not known".

**Burn-down rule.** Each lighting press grants a burn time:

B = min(16 h, max(2 h, L + 60 min))

L is the longest of the last 14 sessions that ended with a press. Before that history exists, B is 12 h. Sessions ended by burn-out are excluded, so forgotten signs cannot lengthen future burns. At the end of B, the sign blinks 4 s on and 1 s off for 10 minutes. A press during blinking always means "still here" and starts a new burn. Without a press, the relay opens and the puck falls silent. Most sites should see no extra presses. A 24-hour site needs one press per burn, at least every 16 hours.

**Disturbance rule.** The public page has one button, "I'm here and it's shut", active only while the display says open. The steps are:

1. The relay server counts reports against a threshold *k*, starting at 1 each day.
2. When *k* is reached, the server sets a one-bit challenge flag in its reply to the puck's next transmission, at most 10 minutes later. The display becomes "Open: being checked".
3. The puck blinks the sign for 10 minutes and pauses its transmissions.
4. If staff press, glow resumes at the next slot, *k* doubles for that day, and the puck ignores challenges for 2 hours.
5. If nobody presses, the sign goes dark and the last value ages out. The status becomes "not known", never "closed", within about 35 minutes of the report.

The puck itself enforces the 2-hour immunity, so even a hostile server or botnet can force at most four confirming presses in a ten-hour day. Attackers gain almost nothing while staff are present, whereas one honest report clears a forgotten sign. The prompt also follows a persuasive-technology principle: it appears where the action is possible, costs one press, and makes the consequence visible because the shop's own sign is flickering.

**Committed vocabulary.** Time is divided into 10-minute slots, numbered *i* = 1 to N, with N = 525,600 (ten years). At manufacture the puck generates two random 128-bit secrets, one each for chain *c* = glow and *c* = ember, and computes backwards:

v(i−1) = first 128 bits of SHA-256(id ‖ c ‖ i ‖ v(i))

Only the two end values v(0) are published. In slot *i* the puck releases v(i) from one chain or stays silent. Anyone can hash a value back to the last verified one, but nobody can compute a future one. Relays can therefore suppress a status, producing "not known", but cannot forge one. The server accepts one value per slot, within ±1 slot of true time, and only with an index above the last accepted, because later releases reveal earlier values. Storing a checkpoint every 1,024 slots needs about 8.2 kB per chain and at most 1,023 hashes per slot.

Because every possible value is fixed in advance, the status field has no room for visitor counts, worker identities or free text. Transmission occurs once per slot at a fixed offset, so exact press times are not sent.

**Reading.** A value is valid for 25 minutes, which tolerates one lost packet. For planning ahead, the page shows evidence instead of promises: "Lit at 15:00 on 7 of the last 8 Fridays". On public holidays that pattern is withheld and only the live state appears. History is published in 30-minute bins and deleted after eight weeks.

## Physics & Logical Feasibility
Each transmission carries about 24 bytes plus 28 bytes of UDP/IP headers. At 144 per day, that is 7.5 kB daily and about 27 MB over ten years, before replies and cellular overhead. A typical 5–30 W sign is well above the 1 W metering resolution. Blinking at 0.2 Hz is far below the roughly 3 Hz threshold used in photosensitivity guidance.

Clock integrity is critical, because a puck tricked into running fast would leak future values. A 20 ppm crystal drifts about 1.7 s per day, so the puck accepts network corrections of no more than 5 s per day. A 128-bit chain of this length retains a security margin of roughly 109 bits.

Prerequisites are mains power, cellular coverage and staff who treat the sign as meaning "serving now". A normal press reaches the network within 10 minutes, plus delivery delay.

## Implementation Readiness & Key Constraints
All components are commercially available. An indicative roadmap, estimated for a small engineering team:
- **Months 0–4:** firmware, open relay server, prototypes on common LED and neon signs
- **Months 4–9:** mains-safety, EMC and radio approvals using a pre-certified modem
- **Months 9–15:** a 200-site pilot covering clinics, pharmacies, food banks and shops
- **Months 15–24:** production, published specification and map integrations

Enrolment is by delivery. The puck is posted to the premises' publicly listed address, already bound to that listing, so staff only plug it in and press. The main dependencies are cellular certification and persuading map providers to display "not known". A standalone page and door QR code work without them. Challenge behaviour needs particular testing in noisy, busy premises where staff may not see the sign.

## Utility & Purpose
The design removes the need to double-check at participating places, because each status carries its age and cause. Sudden closures and holidays need no announcement: if nobody lights the sign, the web does not say open. The first beneficiaries are people for whom a wasted trip is costly, such as patients, food-bank users, carers, and those relying on public transport. Volunteer-run sites benefit because pressing the sign is their entire web presence. Under the brief's illustrative assumption of 11 million hours lost daily, each 1% removed would return about 110,000 hours per day. That is a scaling calculation, not a forecast.

## Potential Applications & Impact
Immediate uses include pharmacy networks, food-bank directories, council offices, libraries, public toilets and vaccination clinics. Directory operators could use lit places as ground truth to measure how quickly ordinary posted hours decay, improving estimates for sites without pucks.

The wider contribution to knowledge discovery is a reusable pattern for facts that go stale: claims burn down, outsiders may only shorten them, and only the source may renew them. It could apply to equipment availability, shelter vacancies, water-point function or dataset maintenance, wherever a physical act already accompanies the truth. If widely adopted, a visible "not known" could become normal in search results, shifting competition from appearing confident to showing evidence.

## Market/Adoption Feasibility (If Applicable)
Estimated component cost is about $25 per puck, or roughly $45 delivered with multi-year connectivity. LED signs add an estimated $20–30 where needed. Development, approvals and a 10,000-site rollout are estimated at $3–5 million, far below the $100 million ceiling. Health agencies, food-bank networks or directory companies could fund units, since wasted visits and incorrect listings cost them directly. Each puck is useful alone, so no critical mass is needed. Existing maps can consume an open feed alongside standard opening-hours markup. The largest barrier is distribution to small premises, and posting a device that needs no account reduces it.

## Risk & Counterarguments
A lit sign shows intent, not service: a pharmacist may be absent while the shop is lit. Staff who forget to press on will show "closed" while open, though the street sign is equally wrong. A sign forgotten without any report can mislead until its burn ends, typically an hour or more after closing. Opening records may expose a sole worker's punctuality. Coarse bins and deletion help, but third parties can archive public values, so staff must be told. Challenge blinking could be used for harassment, bounded by the immunity period. Misdelivered pucks could misrepresent a site. The system cannot help non-participating places except by labelling them honestly.

## Open Questions & Future Research Directions
Pilots should measure how often signs are forgotten, how quickly staff answer blinking, and whether the 60-minute margin and doubling threshold are well chosen. Researchers should test whether people interpret "not known" correctly or treat it as "closed". A two-lamp version could separate "building open" from "pharmacist present". A gentle button pulse at the usual opening time might reduce forgotten presses without becoming a nag. Sites without mains power need a solar or battery variant with fewer transmissions. Advance notice of planned holiday closures remains unsolved here. It should be studied without reintroducing an update chore.

## Novelty Threshold Justification
**Medium Novelty.** The closest prior art, [US 9,489,874](https://patents.google.com/patent/US9489874) and its family, already covers a sign that reports opening when lit and infers closure from missed contact. Hash chains and expiring proofs are also known. New relative to these, as far as recall and three searches show, is the combination of: (1) a learned burn time that extinguishes both the physical sign and the online claim; (2) public reports that can only trigger blinking of that sign, with local immunity and escalating thresholds; and (3) separate committed values for lit and resting, making silence strictly "unknown". Only patent excerpts were reviewed, so a full claims search is still needed.

## References & Prior Art Checks
- [US 9,489,874, "Reporting open sign"](https://patents.google.com/patent/US9489874)
- [US 9,626,883, "Reporting open sign"](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9626883)
- [US 2018/0032946, real-time business information](https://patents.justia.com/patent/20180032946)
- [US 2004/0263340, "Sign sentry"](https://patents.google.com/patent/US20040263340A1/en), lighting-fault monitoring
- Recall: L. Lamport, "Password Authentication with Insecure Communication" (1981)
- Recall: S. Micali, NOVOMODO certificate validation
- Recall: B.J. Fogg, *Persuasive Technology*
- Recall: schema.org OpeningHoursSpecification

**Prior art searched:**
1. *patent illuminated "open" sign switched on automatically transmits open/closed status of business to internet server online listing real-time*. Used: US 9,489,874; US 9,626,883; US 2004/0263340.
2. *business open status verification user report of closed triggers confirmation prompt to merchant, status expires to unknown unless physically reconfirmed, connected sign or button device patent*. No relevant results.
3. *crowdsourced report that store is closed or hours wrong causes device or sign at premises to blink and require staff button press to keep "open" status, internet-connected open sign timeout patent*. Used: US 9,489,874; US 2018/0032946. No report-triggered blinking or expiry appeared in the excerpts.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/burn-down-open-sign-that-public-reports-can-dim-but-only-a-staff-press-can-relight)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-burn-down-open-sign-that-public-reports-can-dim-but-only-a-staff-press-can-relight)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-burn-down-open-sign-that-public-reports-can-dim-but-only-a-staff-press-can-relight)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Burn-Down-Open-Sign-That-Public-Reports-Can-Dim-but-Only-a-Staff-Press-Can-Relight.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Burn-Down-Open-Sign-That-Public-Reports-Can-Dim-but-Only-a-Staff-Press.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Burn-Down-Open-Sign-That-Public-Reports-Can-Dim-but-Only-a-Staff-Pre.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/RlckpVxMahqfNB57X9CY0bwmsPK2vxIJ8dbvqgorTA0)
- [View Implementation Guide on Arweave](https://arweave.net/JfUU2jcAclAFb1PACSm94USUbZ2fp963nh3Mk51j8mQ)

**Suggested Citation:**
> Unpatentable.org (2026). *Burn-Down Open Sign That Public Reports Can Dim but Only a Staff Press Can Relight.* Defensive Publication Series.
> https://unpatentable.org/innovation/burn-down-open-sign-that-public-reports-can-dim-but-only-a-staff-press-can-relight

---

```json
{
  "domain": "Digital & Information Technologies",
  "subdomain": "Knowledge Discovery",
  "published": "2026-12-26",
  "arweave_main_tx": "RlckpVxMahqfNB57X9CY0bwmsPK2vxIJ8dbvqgorTA0",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "JfUU2jcAclAFb1PACSm94USUbZ2fp963nh3Mk51j8mQ",
  "value_unlocked": "$0.4B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
