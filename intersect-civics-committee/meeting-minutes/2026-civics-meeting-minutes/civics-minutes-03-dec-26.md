# Civics Minutes 03 Dec '26

### Attendance

| Name                  | Attendance | Role      | Voting Seat (Y/N) | Election Term |
| --------------------- | ---------- | --------- | ----------------- | ------------- |
| Nicolas Cerny         | Yes        | Chair     | Y                 | April 2028    |
| Larisa Mcfarlane      | Yes        | Intersect | N                 | N/A           |
| Megan Dyamond         | No         | Member    | Y                 | October 2026  |
| Thomas Lindseth       | Yes        | Secretary | N                 | N/A           |
| Ken-Erik Ølmheim      | Yes        | Member    | Y                 | April 2028    |
| Simon Fleck           | No         | Member    | Y                 | October 2026  |
| Ian Hartwell          | Yes        | Member    | Y                 | October 2026  |
| Musa Ridwan Itopa     | Yes        | Member    | Y                 | October 2026  |
| Beatrice Anihiri      | Yes        | Member    | Y                 | April 2028    |
| Jose Miguel De Gamboa | Yes        | Member    | Y                 | April 2028    |
| Nana Safo             | Yes        | Member    | Y                 | April 2028    |

### Sources

Recording: [CIVICS Committee (Intersect) Meeting - 2026/12/03 14:00 CET - Recording](https://drive.google.com/file/d/1-sa7dO6RXElUgCcNJBvAp0A7WqeMq_90/view)

Notes: [CIVICS Committee (Intersect) Meeting - 2026/12/03 14:00 CET - Notes by Gemini](https://docs.google.com/document/d/1y1vaOVPCmX8wGpGSHai8YOVuuA-URfsjHO80ZXfut_I/edit)

### Agenda Items

* Annual member survey and meeting schedule
* Committee reform and 2027 election requirements
* 2027 objectives and net change limit proposal timeline
* CAP portal security and CAP 12 update
* Constitution update submission timing
* CC election voting mechanism proposal (DRep and SPO participation)
* Division of powers and governance culture

### Decisions/Actions

#### Decisions Made

* The committee voted 6 in favour to 1 to recommend that the constitution update governance action (CAP 12) be submitted no sooner than after the holiday break, in early January, rather than as soon as it is signalled ready. Submitting over the holidays risks missing the 75% DRep active voting stake threshold within the six epoch governance action lifetime.

#### Action Items

* NC: Keep the committee updated on the committee reform and the board feedback expected by 14 to 17 December.
* The Group: Write personal recommendations on the CAP portal on whether CAP 12 is ready for submission.
* TL: Bring the poll recommendation (submit after the holiday break) to the hard working group call.
* TL: Reshare the voting mechanism document link in Discord for an asynchronous discussion.
* TL: Create a Civics copy of the voting mechanism document, with comment and suggestion access for Civics members and view access for everyone else.
* JDG: Put together thoughts on identity verification and division of powers for discussion in January, including the potential creation of a new working group.

### Topic Notes

| Topic                                         | Discussion                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Notes                                                                                                                                                                                                                                                                                                                                                 |
| --------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. Survey and meeting schedule                | Nicolas Cerny reminded members to complete the ongoing annual member survey in the Intersect Discord. Next week's regular meeting is cancelled for the annual members meeting; instead the committee will gather informally in the members virtual hub at the same time to talk governance with the community.                                                                                                                                                                                                                                                                               | Intersect is on a holiday break from 18 December to 4 January, and all meetings in that window have been cancelled.                                                                                                                                                                                                                                   |
| 2. Committee reform and election requirements | The ISC discussed the April 2027 committee election and the committee reform proposed by the governance working group. The board is reviewing the initial ideas and will give feedback to the ISC and the working group between 14 and 17 December, after which an official proposal will be drafted. Civics would not merge with another committee but would take a new remit and name in 2027 if approved, though Thomas Lindseth noted a possible overlap with the budget committee remit.                                                                                                | Proposed election requirements: Intersect voting membership for over three months, a personhood verification check in the members area, and prior working group or committee experience (the third is still being debated).                                                                                                                           |
| 3. 2027 objectives and NCL timeline           | Nicolas Cerny encouraged members to review the 2027 objectives, domain allocation and net change limit proposal on the Cardano 2030 GitHub page, making comments in the shared document since Lorenzo and others merge them into the page each week.                                                                                                                                                                                                                                                                                                                                         | The net change limit info action, carrying all the domains, targets submission in epoch 672 or 673 (the week of 8 December), running its full lifetime to expire around 10 to 14 January, then a new limit if approved by DReps.                                                                                                                      |
| 4. CAP portal security and CAP 12             | Thomas Lindseth reported the CAP portal was hit by several generic AI attacks over the past two weeks, all blocked by existing security. As a precaution he moved the alpha repository to a private personal GitHub repo and set hourly backups to a second private repo, so at most an hour of data could be lost. CAP 12 has reached version 7 and is close to completion, with Carlos finalising tweaks.                                                                                                                                                                                  | The updated constitution and guardrails have been loaded on the preview and Dystranet networks for testing. Dystranet is on protocol version 12 after a hard fork; preview is still on protocol version 11, so the new parameters are not yet active there.                                                                                           |
| 5. Constitution update submission timing      | Larisa Mcfarlane asked whether Civics wanted to recommend a submission time for the constitution update relative to the holidays. Thomas Lindseth and Nicolas Cerny noted the 75% threshold is hard to reach over Christmas when Intersect staff and the community are away, and that the new parameters still need adequate testing across networks. Beatrice Anihiri recalled a similar holiday submission a few years ago that was poorly received. Ken-Erik Ølmheim suggested Civics endorse that the process was followed and leave the final on-chain call to the parameter committee. | Ian Hartwell shared an unofficial chart mapping the six epoch governance action lifetime against the holiday weeks. Several members favoured announcing a January submission date in advance so DReps and CC members can prepare and review the materials. A poll returned 6 votes to wait until after the break and 1 to submit as soon as ready.    |
| 6. CC election voting mechanism               | Thomas Lindseth presented a five step voting mechanism from Adam Dean for CC elections with both DReps and SPOs on a single ballot as two separate bodies, DReps weighted by delegated power and SPOs by active stake, from a snapshot at an agreed epoch. It uses approval voting with no candidate limit, and each candidate's score is the lower of its two approval shares, with a minimum approval floor (50% in the example) below which a candidate is not seated.                                                                                                                    | The proposal leaves the floor, tie-breaks, shortfall rules, slate-check divergence and snapshot epoch for Civics to set. Nicolas Cerny stressed the need for a secret ballot to prevent gaming. Thomas Lindseth will create a restricted Civics copy of the document for asynchronous review and a later Discord poll on whether to adopt the method. |
| 7. Division of powers                         | Jose Miguel De Gamboa raised concern about the lack of division of powers in Cardano governance, noting the growing acceptance of the same participants acting as SPOs, DReps and CC members, which he argued undermines the spirit of CIP-1694 and the constitution. He proposed mapping these dynamics and considering preventative measures or incentives in January.                                                                                                                                                                                                                     | Nicolas Cerny noted an existing CIP on disclosing governance roles. Thomas Lindseth supported Jose Miguel De Gamboa collecting data and continuing the discussion after the holidays, possibly as a new working group.                                                                                                                                |

<br>
