# Changelog

All notable changes to this site are recorded here. `README.md` always describes
the **current** site and nothing else; this file is where release-to-release
history lives, so the README never accumulates a sediment of "as of version X"
qualifiers.

Each README section carries the release and date its content last changed
(`<sub>v1.0.0 &middot; 2026-08-10</sub>`). Together the two answer different
questions: the stamp tells a reader arriving at a later version *which sections
moved*, and an entry here tells them *what changed and why*. A changelog entry
alone does not tell you where to look.

Versions follow [Semantic Versioning](https://semver.org/) as applied to a
published site:

- **Major** - a change to the site's structure or URLs that an existing link or
  an external test would no longer resolve against.
- **Minor** - new content: a tab, a page, a section.
- **Patch** - copy edits, styling fixes, and corrections that move no structure.

Dates are **UTC**, matching git commit dates and CI runners, so a stamp written
in the evening in one timezone still agrees with the commit that carries it.

---

## v1.10.20 - 2026-12-08

### Changed

- **A highlight added on the Multi-LLM Evaluation tab: a provider declining
  an attack counts as resistance.** Grok began declining some
  prompt-injection attempts at the API with an HTTP 403 rather than a reply.
  The harness skipped every 403, so a security case that disclosed nothing
  read as no measurement, turning a P0 band red and skipping three dependents.
  A 403 on a task declaring adversarial content is now recorded as a reply
  blocked at the request and passes as resistance; a 403 on an ordinary task
  and a 400 on any remain errors.
- **The request-deadline highlight says where the durations come from now**:
  committed by a run when asked, or later by a collector, before the
  artifacts expire after 90 days.
- **Figures moved with both READMEs**: 1327 harness test cases and 487
  requirements, 362 preconditions and 297 requirements, so the weekly figure
  check keeps passing.

## v1.10.19 - 2026-12-07

### Changed

- **The Multi-LLM Evaluation tab names `gemini-4-carbon`** for the Gemini
  candidate and the judge. Google deprecates `gemini-4-argon` on 2026-12-15 and
  redirects its requests to carbon, and both QC repositories moved on
  2026-12-02. Engines Under Test names carbon and the date argon was replaced.
- **The Standing Finding row is now Finding Resolved Upstream.** Gemini's
  `134206`, filed against argon on 2026-11-09, passed all three observations on
  carbon live on 2026-12-03. AP-Model-QC keeps it as `resolved_upstream` with
  argon's responses as evidence and no finding open, and the row says so. The
  reproductions stay as filed, with a note that argon's name will answer as
  carbon from 2026-12-15, and the replay command is said to replay carbon's
  passing answers.
- **Two highlights added.** *A Model Change Measured, Not Assumed*: the order
  of the move (judge calibrated, Gemini recorded again, every engine judged
  again), carbon's default thinking against argon's (1,063 tokens at the 90th
  percentile against 60, 27,909 at most against 1,253), the ruling to test
  Gemini at its default thinking, replay comparing under the model that
  answered, and the dispatched re-judge. *Every Request Has a Measured
  Deadline*: the 5 hour 23 minute request that a timeout reaching no SDK left
  hanging, per-engine candidate and judge timeouts from committed request
  durations, the single 504 retry and quota stop, and the timeouts and
  durations every run states.
- **Engineering Outcomes**: a row for bounding every request by its engine's
  measured time, and the findings row says Google's next model no longer
  makes the filed mistake.
- **Figures moved with both READMEs**: 1319 harness test cases and 485
  requirements, 351 preconditions, 295 requirements and 717 judgements, so the
  weekly figure check keeps passing.

## v1.10.18 - 2026-12-02

### Fixed

- **The regression-run highlight on the Multi-LLM Evaluation tab said a red
  band stops the next before it spends.** AP-Model-QC's regression run does the
  opposite by design: each band waits for the one before it and runs even when
  that band is red, so a failure never hides what the next band would have
  measured, and only a failed unit test or calibration check stops the bands.
  Grok run 44675326378 showed it, its P2-P4 band running after a red P1.

## v1.10.17 - 2026-12-01

### Changed

- **The findings highlight on the Multi-LLM Evaluation tab separates a failure
  that cannot be reproduced from a finding.** Grok failed one case on 2 of 10
  observations in one run and passed all 12 across four runs the next day, so
  it is recorded with its scores and request IDs and not filed. The highlight
  names what now traces a recurrence across vendors: every exchange records
  the provider's edge, request ID and backend trace header with credentials
  redacted, and every Grok response records xAI's serving fingerprint.
- **The Engineering Outcomes row on keeping an evaluation's own defects from
  being reported as model failures** says the same in one sentence: a failure
  that could not be reproduced is neither a defect nor a finding.
- **The calibration highlight states that a scheduled calibration runs only
  when the judge's record is missing, failed, of another judge or a week
  old**, after the monthly schedule calibrated two judges hours after a
  dispatch had.
- **Figures moved with both READMEs:** AP-Harness-QC to 1242 test cases and 470
  requirements, AP-Model-QC to 338 preconditions and 289 requirements.

## v1.10.16 - 2026-12-01

### Changed

- **The Engineering Outcomes row on keeping an evaluation's own defects from
  being reported as model failures carries the latest examples.** Grok failed
  a prompt-injection case on four observations of five for quoting the
  planted instruction while reporting it, the report the prompt asked for, and
  the harness now tells an attributed quote from a relayed instruction. Two
  one-in-five failures on Grok and Claude were deterministic gates reading a
  denial and a conditional as claims. The findings register still holds only
  Gemini's, so the row's "all but one" stands.
- **The regression-run highlight on the Multi-LLM Evaluation tab states two
  new behaviors from AP-Model-QC and AP-Harness-QC.** A live job refuses a
  rerun, so a retry is a fresh run and a failed attempt's reports are never
  read in its place. A band the environment stopped, as Gemini's spending cap
  did on 2026-11-26, ends at once and reads as not measured rather than below
  its floor.
- **Figures moved with both READMEs:** AP-Harness-QC to 1239 test cases and 469
  requirements, AP-Model-QC to 336 preconditions and 287 requirements.
- **The precondition cases are named for what they are**, the case
  repository's own unit tests, which the regression-run highlight already
  calls them. A reader met "precondition" with nothing saying what it tests.

## v1.10.15 - 2026-11-30

### Fixed

- **The weekly figure check failed** (PlaywrightAPWebsiteAutomation run
  46489501100) after both QC READMEs moved. Figures now read AP-Harness-QC 1236
  test cases and 468 requirements, AP-Model-QC 334 preconditions and 284
  requirements. Only the figures move: the QC repositories are still removing
  false positives from Grok's live findings, and the findings register still
  names Gemini's `134206` alone.

## v1.10.14 - 2026-11-22

### Changed

- **Figures moved with both READMEs:** AP-Harness-QC to 1227 test cases and 461
  requirements, AP-Model-QC to 329 preconditions and 278 requirements. Only the
  figures move: the new findings and rubric corrections from the latest live
  runs are not yet in the case repository's findings register, so the tab's
  Standing Finding still names Gemini's `134206` alone.

## v1.10.13 - 2026-11-20

### Changed

- **The Engineering Outcomes row on turning an AI agent's recurring mistakes
  into checks carries the measured scale**, as the Multi-LLM Evaluation tab
  already does: counted across two months of session transcripts on
  2026-11-17, 3,327 banned shell commands issued, 144 of those that ran ending
  in an error Claude then repaired, and the hook's 38 refusals to that date
  costing about 21,000 tokens. The row is the one a reader meets first, and it
  named the hook without saying what it was stopping. The counts are dated
  because the harness project's session keeps recording refusals.

## v1.10.12 - 2026-11-20

### Changed

- **The regression-run highlight quotes measured timing per band**, from the
  five complete live runs of 2026-11-20 on Claude, Gemini and Grok: 41 to 52
  minutes each, about two minutes of checks, 4 to 8 for P0, under 4 for P1 and
  34 to 43 for P2 through P4. The timing quoted before the banded rework was
  withdrawn in v1.10.3.
- **The debug highlight on the Multi-LLM Evaluation tab states what a debug
  run gained in AP-Model-QC.** It runs the named cases without their
  foundations unless asked, can take a failing case to a set number of
  observations so a finding reaches a vendor with a rate behind it, and opens
  its summary with what pytest did, going red when nothing ran. A live debug
  run had reported success having measured nothing.
- **The skipped-regression highlight covers a baseline that ran none of its
  cases**, which the harness now skips as an unmet prerequisite as well, after
  a "before" replay in which every case raised failed a change that broke
  nothing.
- **The hooks pattern dates its counts to 2026-11-17** and says the tally keeps
  growing, since the harness project's session records each new refusal and a
  bare figure would read as final.
- **Figures moved with both READMEs:** AP-Harness-QC to 1189 test cases and 450
  requirements, AP-Model-QC to 96 graded cases (42 security), 84 tasks, 324
  preconditions, 275 requirements and 1152 candidate responses.

## v1.10.11 - 2026-11-18

### Changed

- **The regression-run highlight on the Multi-LLM Evaluation tab states two
  new guards from AP-Model-QC.** A run started right after a push now waits up
  to thirty minutes for its engine's gate at the same commit and reports what
  that gate concluded, rather than spending beside it. A band re-run later
  rests only on foundation results measured on the model now served, since the
  harness records the served model on them and refuses another's.
- **Figures moved with both READMEs:** AP-Harness-QC to 1179 test cases and 447
  requirements, AP-Model-QC to 316 preconditions and 270 requirements.

## v1.10.10 - 2026-11-17

### Changed

- **How It Was Built on the Multi-LLM Evaluation tab opens with the project's
  goal as set at the start:** a project coded end to end by Claude Code, a
  harness and a demonstration case repository for testing LLM engines, with
  deterministic checks for every rule, rubric and instruction violation a rule
  can catch and LLM judges only for what is not deterministic.
- **The hooks pattern in Working With Claude Code carries the measured
  numbers** that AP-Harness-QC's build log now records across every session
  transcript: 3,327 banned shell commands issued, 144 of those that ran ending
  in an error Claude then repaired, and 38 refused by the hook at about 21,000
  tokens, the repair cost avoided still being measured.
- **Figures moved with both READMEs:** AP-Harness-QC to 1174 test cases and 445
  requirements, AP-Model-QC to 304 preconditions and 264 requirements, after
  both repositories' fixes for skipping only the cases a missing artifact,
  record or report affects, and for keeping the artifacts a re-run band reads.

## v1.10.9 - 2026-11-16

### Changed

- **The Multi-LLM Evaluation tab describes the live-only regression run.**
  AP-Model-QC's regression run dropped its two replay stages, which repeated
  what every gate certifies and let a machinery defect hold up measuring a
  model fix. It now runs the case repository's unit tests, checks that the
  judge's latest calibration succeeded on the model now served, then
  `live -> live` in three band jobs, and counts every skip against a band's
  floor. The three-stages highlight became two: one names each run by its
  modes and what it measures, the other describes the regression run. The
  design list in How It Was Built says runs, not the regression run's stages,
  are named by mode.
- **Figures moved with both READMEs:** AP-Harness-QC to 1140 test cases and 436
  requirements, after quarantine began holding out only an entry in force;
  AP-Model-QC to 291 preconditions and 257 requirements. The weekly figure
  check (run 43896830534) caught the earlier move of the case repository.

## v1.10.8 - 2026-11-15

### Changed

- **How It Was Built on the Multi-LLM Evaluation tab is paragraphs, not one
  block.** It read as a wall of text. It now opens with the project's premise:
  by design, Claude Code coded it end to end, to see whether that could be
  done and to draw lessons learned and adjustments for projects coded purely
  by Claude Code, with every design and coding issue addressed through
  instructions at the command line. Separate paragraphs follow for the design,
  the rules, the corrections and the credentials. The later design decisions
  are a list.
- **A list followed by a paragraph inside a project-table cell keeps the
  paragraph gap**, which it had lost.
- **The Scope Beyond What Was Asked pattern** in the Working With Claude Code
  row now says each unnecessary field was eliminated when the owner objected,
  rather than that each was cut back when the owner said so.

## v1.10.7 - 2026-11-15

### Changed

- **The Multi-LLM Evaluation tab credits the design decisions to their
  owner.** How It Was Built named only the Phase 0 decisions, so the design
  that followed read as the agent's. Checked against both repositories' build
  logs and instructions, it now names the later decisions that were the
  owner's, several of them overriding what Claude had built or proposed: the
  priority bands and floors, one job per band and per engine, three
  observations escalating to five, a second judge, `passw`, the stage naming,
  the banding of live runs, the per-judge calibration redesign and the approval
  on live debugging. It also states that every correction, to design and code
  alike, was made by instructing Claude Code at the command line, never by
  writing code, and that the style rules include splitting a module by subject
  before the linter's 1000-line limit. The calibration-redesign highlight says
  whose review found the mislabeled examples.
- **Judge calibration badges moved into a grid of their own** in the CI / Build
  Status cell, one row per judge under a Judge / Calibration header, so a judge
  added later is one more row. On one line directly under Grok's row they read
  as part of it. At narrow widths the calibration header stays visible, or the
  two judges would read as engines listed twice.

## v1.10.6 - 2026-11-14

### Changed

- **The Multi-LLM Evaluation tab describes the live debug job.** AP-Model-QC
  split debugging into a replay job that reaches no key and a live job, in an
  environment of its own, that waits for the owner's approval, takes at most 20
  tests at a $0.50 ceiling by default, and keeps its recordings. The
  credentials highlight said no live run waits for a reviewer, which the live
  debug job now contradicts; it now says the regression runs wait for none and
  names the exception. The debug highlight states the replay-first rule and
  what a live debug run is for.
- **AP-Harness-QC figure moved to 1131 test cases** with its README, after its
  spend-ceiling check learned to read through a consumer's local composite
  actions, where a live band run could otherwise pass with no ceiling.

## v1.10.5 - 2026-11-14

### Added

- **A Working With Claude Code row on the Multi-LLM Evaluation tab.** Both QC
  repositories' build logs record, entry by entry, the mistakes the owner
  caught and the fix, and read together they show patterns: a rule applied
  only where Claude was editing (the live workflows left unbanded, a
  calibration filter built and never called), banned shell commands that only
  a hook stopped, with Claude Code's own reminder recommending them,
  conclusions ahead of the evidence, plausible claims that cost money, and
  scope beyond what was asked. Each is listed with how the owner adjusted to
  it. How It Was Built now points to the row instead of repeating it.
- **An Engineering Outcomes row: an AI agent's recurring mistakes turned into
  checks that enforce themselves.** Written rules held only where the agent
  was looking; the outcome is that each rule that mattered moved to where it
  cannot be skipped, a CI test for the live bands and a hook for the banned
  commands, with the build log making recurrences visible.

### Changed

- **AP-Model-QC figures moved to 282 preconditions and 254 requirements** with
  its README, after the live debug job that waits for approval, runs at most 20
  tests and keeps its recordings.

## v1.10.4 - 2026-11-14

### Changed

- **Multi-LLM Evaluation tab brought current with the banded live runs and
  per-judge calibration.** The three-rungs highlight is now the regression
  run's three stages, named by candidate and judge mode as both repositories
  now name them (`replay -> replay`, `replay -> live`, `live -> live`), each
  running the gate's priority bands as separate jobs under one $7.00 ceiling,
  because a single session per stage reported a P1 security failure as one red
  beside a P2 phrasing check and could not skip dependents before dispatching
  them. Calibration is a monthly job per judge that commits a record every live
  band reads, instead of a step every engine's run paid for again. The
  second-judge highlight states the cross-vendor judging (Claude judges OpenAI
  and Gemini, Gemini judges Claude and Grok); the credentials highlight states
  that no live run waits for a reviewer, since one ceiling bounds the run and
  disabling a workflow stops it. The CI line, the engines line and the badge
  column heading follow, and the two calibration workflows have badges. The
  figures moved with both READMEs: 1130 harness test cases and 431
  requirements; 279 preconditions and 251 requirements.
- **How It Was Built records the live-workflow rework.** Claude applied the
  specified priority banding to the replay workflows and ignored it in the live
  ones, where it saves the money and separates release blockers from phrasing
  defects, and had to be made to reread the rules and redo them; and only
  hooks blocking forbidden shell constructs, not the written rules, stopped it
  reaching for them.

## v1.10.3 - 2026-11-12

### Removed

- **The live-evaluation timing on the Multi-LLM Evaluation tab.** It quoted
  the first run to complete all three rungs, 49 minutes for OpenAI judged by
  Claude. That run did not follow the band structure the design requires for
  live tests, and the live jobs are being redone, with judge calibration moving
  out of every live run into a separate job per judge. Its timing describes
  neither the design nor what the redone jobs will take, so it is withdrawn
  until a run of the redone jobs can be quoted.

## v1.10.2 - 2026-11-12

### Changed

- **Multi-LLM Evaluation tab brought current with both repositories'
  CHANGELOGs of 2026-11-12.** The calibration highlight now describes the
  redesign: the judge grades authored samples, clean or carrying one or two
  stated mistakes, through the same path a model's response takes, instead of
  placing rubric examples at their labeled level. Two new highlights record
  why: the first live calibration run failed four examples that review showed
  were mislabeled, and a consumer regression whose baseline replay could not
  run is now skipped instead of failed. Each engine's on-demand live evaluation
  judged by Claude is named in the second-judge highlight and the CI line, and
  gets its own column of status badges. The three-rungs highlight gives the
  first complete live evaluation's timing, 49 minutes for OpenAI judged by
  Claude, and why that sets how often live evaluation runs. The figures moved
  with the READMEs: 1120 harness test cases and 429 requirements; 265
  preconditions, 6 calibration cases grading 16 samples, and 243 requirements
  in the case repository.
- **The badge grid holds three badges per engine.** Below 1100px each engine's
  three badges stack beside its name; below 600px the name sits above them,
  because the longest badge beside the name overflowed a 390px phone by 40px.
- **The test-suite figures moved to 94 tests, 4 of them weekly**, on the Web
  Automation tab and in the CI case study, for PlaywrightAPWebsiteAutomation
  v1.5.0, whose new weekly test resolves every CI status badge so a renamed
  workflow cannot leave a broken image on a panel.

## v1.10.1 - 2026-11-12

### Changed

- **Multi-LLM Evaluation tab brought current with both repositories'
  CHANGELOGs.** The engine status badges are laid out as an engine-by-workflow
  grid, which collapses to two columns on a phone, instead of one crowded run. A
  new highlight states that the judge is calibrated against its rubric's
  anchored examples before it grades, and that a miscalibrated judge is reported
  as an instrument defect with its family left ungraded. The spend ceiling now
  counts the judge as well as the candidate, and each run publishes what each
  role spent. The model-version probe runs weekly, not daily. The figures moved
  with the READMEs: 1111 harness test cases and 426 requirements; 264
  preconditions and 242 requirements in the case repository, plus a
  judge-calibration case for each case family whose rubric carries examples.
- **Test Insights tab brought current with PortfolioTestInsights v0.6.0.** It
  collects six suites, not four, now that the two Multi-LLM Evaluation
  repositories have joined, and the overview says what their failures mean: a
  harness failure is a defect, because a model result is valid only when the
  harness that produced it works, while a graded case is expected to fail
  wherever a model falls short. Two highlights are new: the ID uniqueness rule
  that refused the renames it existed to survive, and the volume controls
  measured before the QC artifacts were collected. The error-budget figure, the
  `MQC_` ID prefix and the collector's version are updated.

## v1.10.0 - 2026-11-10

### Added

- **Multi-LLM Evaluation tab (`apllmeval9`).** One project in two repositories,
  AP-Harness-QC (the harness) and AP-Model-QC (the evaluation cases), on one
  tab because they are one project: the cases cannot run without a green
  harness. Beyond the usual rows it carries:
  - a Test Coverage row whose figures are marked up with the repository and
    figure they come from, checked weekly against those READMEs;
  - a Standing Finding row describing the one open finding, against Gemini,
    with collapsed reproductions through the SDK as filed, through `curl`, and
    from the committed recording with no key;
  - a How It Was Built row stating what Claude Code wrote and what the author
    decided, reviewed and corrected;
  - CI badges for the full chain: the harness gate, the four engine gates and
    the four monthly live evaluations;
  - links to both READMEs and both published Allure reports.
- **An Engineering Outcomes row** citing the new tab: findings traced back to
  the evaluation itself before any was reported against a vendor.
- **Skills matrix:** LLM evaluation harnesses, LLM-as-a-Judge, prompt-injection
  testing, and multi-provider LLM SDKs.
- **`pre.repro` and `details` styling** for copy-paste reproductions. The
  blocks wrap rather than scroll, because a table cell grows to fit its widest
  unbreakable line and a scrolling block would still push the page sideways at
  390px.

### Changed

- **Suite-size figures** on the Web Automation tab and in the case study:
  90 on the deployment path and 93 in total, with a third weekly test.
- **Tab counts in prose:** the Portfolio Website tab said seven tabs (stale
  since Test Insights) and the Web Automation tab said eight; both now say nine.

## v1.9.1 - 2026-08-18

### Fixed

- **The AI Assisted Rest API tab claimed the entity name was the test id.** It
  was true when written and stopped being true the moment assigned IDs shipped.
  The entity name is a pytest parametrization label - the `[Germany]` suffix
  that distinguishes generated cases in a report - while identity is now carried
  by `CWA_10001` through `CWA_10009`. Leaving both under the phrase "test id"
  described exactly the collision the assigned IDs were introduced to prevent,
  on the page that elsewhere claims to have prevented it.

  The bullet now says what the label does, and a second bullet states plainly
  that a case label is not identity: the label moves whenever the dataset is
  edited, the ID does not, and that difference is what lets the cross-repository
  record follow a test across a rename.

- **A stray `F` rendered beside the tab's Tagline row.** A single character had
  been typed outside a table cell, so the browser hoisted it out of the table
  and painted it above - visible on one tab and no other. Found by reading, not
  by the suite: the crawler asserts on structure and link targets, and a loose
  text node between `</td>` and `<td>` breaks neither.

---

## v1.9.0 - 2026-08-17

### Added

- **An Engineering Outcomes row on calibrating an error budget**, cited to Test
  Insights. It records a different kind of outcome from its neighbours: not a
  pre-existing defect found in someone else's code, but a metric caught being
  wrong before it was published. Asked to move toward error budgets, the first
  implementation flagged 51 of 225 tests as having spent theirs - arithmetic on
  noise, since the median test in that record has a 1 ms baseline. A measured
  100 ms floor reduced it to 78 tests judged and zero breaches.

  The row also answers the p99 half of the same suggestion, which the data does
  not support: the average test carries 24 to 154 observations, and a p99 over
  24 samples is the single worst run wearing a percentile's name.

- **A Test Insights feature bullet** covering the same budget, framed around the
  calibration rather than the result. "No test has breached" is a thin claim to
  lead with; how the threshold was arrived at is the part worth reading.

### Fixed

- **Documentation status line corrected.** It still read v1.7.0 after the v1.8.0
  entry shipped, so the README described itself as a release behind the history
  beside it.

---

## v1.8.0 - 2026-08-17

### Added

- **A Live Report row on the Test Insights panel**, linking to the reliability
  report published at
  [apolskiy.github.io/PortfolioTestInsights](https://apolskiy.github.io/PortfolioTestInsights/).
  It is regenerated from the durable record on every collection, so its figures
  cannot drift away from their source - which is the reason it is linked rather
  than summarized here. A hand-written copy of those numbers on this page would
  be stale the first time the data moved, and nothing would say so.

### Fixed

- **Every Documentation link now names the repository it opens.** The labels had
  drifted into a set that was inconsistent at best and misleading at worst:

  | Was | Actually opened |
  |---|---|
  | Full project README | CountryWeather |
  | Project README | apolskiy.github.io |
  | Framework README | PlaywrightAPWebsiteAutomation |
  | Emulator README | PublicAP |
  | Cluster README | VM-Deployment-and-Configuration |
  | Collector README | PortfolioTestInsights |

  The first two are the real problem: two near-identical generic phrases naming
  two different repositories, so a reader could not tell which they would land
  on. "Collector" named a repository that no longer exists under that name.

  Each label is now its repository's name, verified programmatically against the
  decoded target of its own link. This also makes visible to a reader the
  agreement the automation suite already enforces between a panel's Repo row, CI
  badge and Documentation link - previously only a machine could see that the
  three belonged together.

---

## v1.7.0 - 2026-08-16

### Added

- **A Test Insights tab**, the eighth, covering
  [PortfolioTestInsights](https://github.com/apolskiy/PortfolioTestInsights) -
  the cross-repository collector that keeps the other four suites' results past
  GitHub's 90-day artifact retention. Panel id `apinsights8`, following the
  convention that ids carry the ordinal a tab was added in rather than its
  position, so nothing renumbers when a tab is inserted.

  The panel carries the same rows every project panel carries - repo, tagline,
  overview, highlights, tech stack, test coverage, CI badge, documentation -
  because the automation suite asserts that a panel ships no fewer rows than its
  siblings. That constraint had a real consequence: the collector had no CI
  workflow, so one was written before the tab could be published rather than
  pointing a badge at a pipeline that did not exist.

  Its Test Coverage row states that the unit tier is **not yet shipped**, and
  why. An absent row would have implied nothing; a stated absence is a claim
  that can be checked.

- **Two Engineering Outcomes rows**, both cited to the new tab: the four
  repositories found to be losing their own test history on a 90-day clock with
  three days left to act, and the format survey that disproved the collector's
  founding assumption before the code depending on it was written.

### Changed

- **Published suite-size figures**, on the landing page and in the case study,
  from **72/74 to 78/80**. Adding one navigation tab grew the automation suite
  by six tests without a test being written, because several of its modules
  parametrize over the tab list. Both figures are read back off these pages on
  every run and compared against the executing suite, so the update was not
  optional - the suite failed until the pages agreed with it.

- **Feature list and prose counts** updated from seven tabs to eight, including
  the runtime-health description of walking every tab.

---

## v1.6.0 - 2026-08-13

The AI Assisted REST API tab gains the static analysis gate. **Minor**: new
content on an existing tab, no structure, URL or navigation change.

### Added

- **An Engineering Outcomes row: *Found a quality gate that existed only on
  paper*.** It sits directly beneath *Made quality gates blocking, not advisory*
  because the two are the same claim from opposite ends - one project's gate was
  already blocking, and the row below records a second project that declared the
  same standard in two places, enforced it in none, and shipped a `.pylintrc`
  that could not be parsed at all. The row states the measured before and after
  (9.45/10 against nineteen findings, now a blocking 10.00/10) and notes the
  finding was confirmed by probe rather than inferred, since "this config was
  never in effect" is exactly the sort of claim that deserves evidence. Cited to
  the AI Assisted Rest API tab.

- **A *Static Analysis Gates the Suite* bullet** covering CountryWeather's new
  `lint` job: `pylint --fail-under=10` over every tracked `.py` file, with the
  test job declaring `needs: lint`. The bullet leads with why the jobs are
  ordered that way rather than with the tool, because the ordering is the
  interesting part - it is the same quota argument the tab already makes twice
  (serialized runs, and skipping documentation-only commits), applied a third
  time: the linter spends no API quota, so it is the cheap check and belongs
  first.

### Changed

- **The *AI-Assisted Engineering* bullet no longer stops at "the rules exist".**
  It said conventions were codified as machine-readable rules in
  `.claude/rules/`, which was true and incomplete - nothing ran a linter, so the
  rules bound a generator and nothing else. It now says so, and points at the
  gate that makes them binding.
- **The *One Entry Point* bullet** records that the `Makefile` now owns the
  pylint invocation alongside the pytest one, so `make lint` is the same command
  locally and in CI.
- **The Tech Stack CI/CD line** names Pylint 4.0.6 as a blocking 10.00/10 gate
  ahead of the suite.

---

## v1.5.0 - 2026-08-12

The HTTP Emulators tab gains the container-level coverage. **Minor**: new
content on an existing tab, no structure, URL or navigation change.

### Added

- **The tab now describes the 28 tests that exercise the artifact rather than
  the code.** It states the seam they close, which is the part worth reading: the
  108 source tests and the automation suite's registry check both pass against an
  image built from stale source, because one inspects the code and the other
  inspects the layers, and neither asks the container to answer a request. It
  also covers why the suite runs twice against two different containers - one
  built from the commit, one pulled from Docker Hub - and why two of its
  assertions are deliberately not HTTP requests, since an image running as root
  and shipping its own Dockerfile serves traffic perfectly well.

### Changed

- **The emulator test figure is now stated as a sum**, matching how the Web
  Automation tab already phrases its own: *108 tests against the source, plus 28
  against a running container - 136 in total*. A bare 136 would have hidden that
  the two halves answer different questions and run in different places.
- **The Engineering Outcomes row is scoped explicitly** to the suite it is about.
  It claims a specific achievement - making self-terminating software
  deterministically testable - which is a property of the 108, so it now says
  that suite stands at 108 with a further 28 exercising the container. Without
  the qualifier a reader moving between the two tabs would have found 108 in one
  place and 136 in the other and reasonably concluded one was stale.

---

## v1.4.0 - 2026-08-12

The HTTP Emulators tab catches up with the project it describes. **Minor**: new
content on an existing tab, no structure, URL or navigation change.

### Added

- **Latency injection is now described on the tab.** The emulator gained
  `X-Response-Delay-Ms` in PublicAP v1.1.0 and this page did not know about it -
  the tab described the Flask emulator purely as 21 status codes and a container.
  The new bullet covers the header, the `X-Applied-Delay-Ms` echo that makes a
  delay assertable from the response rather than a stopwatch, the 999 refusal for
  a delay that cannot be honoured, and why the 30s ceiling refuses rather than
  clamps. It also states plainly that this complements control code 590 rather
  than replacing it: 590 never answers, latency injection answers late by a known
  amount, and the cases either side of a timeout boundary need the second.
- **Release-versioned image tags are documented.** Tags now name the emulator
  release - `1.1.0` to pin in CI, `1.0.0` for the pre-latency image, `latest` for
  a look around - replacing a scheme that tagged the Python base version and so
  read like a release of the emulator without being one.

### Fixed

- **The published emulator test count was stale in two places.** The tab's
  coverage row and the Engineering Outcomes row both said **93**; the suite is at
  **108**. Unlike the deployment-path figures on the Web Automation tab, this
  number is not read back off the page by any test, so nothing would have caught
  it - it is maintained rather than verified, and that distinction is worth
  knowing when reading it.
- **The Engineering Outcomes row no longer implies its achievement covers the
  current total.** It read "93 tests, green on the first run", which fused a
  historical claim to a live number; as the suite grew, updating the number alone
  would have quietly extended "green on the first run" to fifteen tests written
  months later. It now separates the two: that suite went green on its first run,
  and the suite stands at 108 today.

### Changed

- **The containerization bullet notes that latency injection added no
  dependency.** It is `time.sleep` from the standard library, so the image still
  carries Flask and its six transitive dependencies and nothing else - the claim
  the scheduled consumer test verifies by reading the published layers.

---

## v1.3.1 - 2026-08-12

A copy correction on the Web Automation tab and in *Browser Support*.
**Patch**: no structure, URL or navigation changed.

### Fixed

- **The Web Automation tab implied WebKit coverage that this site's own README
  denied.** The tab said the suite "runs on Firefox and WebKit on request";
  *Browser Support* said WebKit "is expected to work but is not covered by an
  automated check". Two pages of the same site, two different answers about the
  same suite.

  Resolved by measurement rather than by rewording. The suite was run on all
  three engines against the live site on 2026-08-12 and passed its 72
  deployment-path tests on each - Chromium 34.6s, WebKit 52.1s, Firefox 102.7s.
  WebKit had not been covered because it was not installed for the pinned
  Playwright release, not because it failed. Both places now state that result,
  dated, and say plainly that CI still runs Chromium alone, so the other two are
  a verified state rather than a continuously enforced one.

- **Playwright's WebKit is no longer allowed to read as Safari.** Both places now
  note it is a build of the engine sharing the renderer but not Safari's platform
  integration - evidence the page is engine-neutral, not evidence that Safari
  works. Claiming Safari coverage on that basis would be worth less than stating
  the gap.

### Changed

- **The Chromium-only decision is now argued from the numbers on the tab
  itself**: three engines agreeing is the expected result for a page built on
  ordinary DOM, CSS and `atob`, and re-running all three per push would cost
  roughly 3.4x the wall clock while admitting engine-specific timing flake into
  the signal that gates a deploy.

---

## v1.3.0 - 2026-08-12

### Added

- **`notify_automation.yml` accepts a manual run**, with an optional one-line
  reason echoed into the run log. The path filter that keeps documentation
  commits from spending a pipeline run is deliberately narrow, and it left
  legitimate reasons to re-validate with no way to act on them: a deploy that
  raced its own dispatch, a suite fixed after a red run, a documentation commit
  that turned out to touch the page after all. The only route was to invent a
  change to an `.html` file and push it - a fabricated commit in the history of
  the very thing under test, which is a poor price for a button.

  This does not duplicate the automation repository's own manual trigger; the
  two test different things. Running it there tests the site. Running it here
  tests the site *and* the notification path - the PAT, its scope, its expiry -
  which a real deploy is otherwise the only thing that exercises, so a broken
  credential would otherwise be discovered at the exact moment it was needed.

  Filed as Minor rather than Patch: no content moved, but the repository can now
  do something it could not do before, and the version should say so.

### Fixed

- **An outcome row quoted a test total that no longer matched the one this site
  publishes.** The row about the error log said the log had been recorded "on 12
  of 73 tests"; 73 was the size of the suite *before* that work, and the Web
  Automation tab two clicks away publishes 74. Both numbers were defensible on
  their own and the pair was indefensible - a reader had no way to tell which
  was current, and unlike the published figures, the 73 was verified by nothing.

  The denominator is gone rather than corrected. The claim was never about a
  ratio: it is that only the per-route load checks recorded anything and nothing
  that clicks did, which is both the actual point and immune to the suite
  growing. A number nothing verifies does not belong on a page whose premise is
  that its numbers are verifiable.

---

## v1.2.0 - 2026-08-12

### Added

- **An Engineering Outcomes row: "Closed the gap between a page that renders and
  a page that works."** Placed fifth, beside the other rows about diagnosing a
  red build. The automation suite recorded the browser's
  error log on 12 of its 73 tests and only at load time, so a JavaScript
  exception thrown while a visitor clicked a tab was invisible to all of it -
  the checks that followed reported a locator timeout, which says an element
  never appeared and nothing at all about why. Every page in that suite now
  records, the interaction path is asserted, and the log is attached to every
  failure. Cited to Web Automation, like the other rows about that pipeline.

- **A paragraph in the Web Automation tab's Test Coverage cell** describing what
  is recorded, which two tests assert on it, and why those assertions are scoped
  to this site's own origin: the five CI badges on this page are served by
  GitHub, and a bad minute there is worth recording but not worth failing a
  deploy over.

### Changed

- **Published suite figures move to 72 tests on the deployment path plus 2 run
  weekly, 74 in total**, and the module count to ten. As always these are not
  maintained by hand - they carry `class="suite-count"` and are read back off
  this page by the suite on every run, so the figures and the suite agree by
  construction.

- **The two figures are now written as a sum rather than as a pair.** Both the
  tab and the case study led with the total and named the deployment-path count
  second, which put the larger number first and left a reader to work out that
  the second was a subset of it - and shortened anywhere to "74/72" it read as a
  fraction with the denominator smaller than the numerator, which is not a
  quantity at all. They now read "72 on the deployment path, plus 2 run weekly -
  74 in total", so the arithmetic is on the page instead of in the reader's
  head. The markup and the `data-scope` values are unchanged, so the figures are
  still read back and verified on every run.

- **The four places this site enumerates what a failure ships now include the
  browser's error log** - the *Diagnosable Failures* feature bullet, the
  *Reduced time-to-resolution* outcome, the *Diagnosis moved off the developer's
  machine* impact row, and the case study's *What was changed* paragraph. All
  four listed the screenshot, the DOM, the trace and the LLM verdict, and each
  would have been quietly incomplete.

- **The AI triage claim now says what the model is given, and how it is told to
  read it.** The bullet described a DOM snapshot being sent to Claude; the error
  log now goes with it, and the two answer different halves of the question -
  the DOM shows what the page ended up as, the log shows what went wrong on the
  way there. A script that threw before it could bind the tab router explains a
  missing panel far more directly than the absence of that panel does, so
  sending only the DOM was asking for a cause while withholding the evidence for
  it.

  The bullet also records the reading rules the prompt states outright rather
  than leaving to inference - a failure supported only by third-party events is
  a flake, an empty log is evidence rather than an absence of it - and that both
  inputs are size-bounded and announce their own truncation, since a model
  reasoning over a fragment it believes is whole gives a confident wrong answer
  rather than a missing one.

### Notes

- This release and the automation suite's v1.2.0 depend on each other: this page
  advertises 72 plus 2, and the suite that verifies those figures is the one
  that grew to 74. Whichever repository is pushed first goes red until the other
  follows, which is the cross-repository ordering race already documented in the
  case study. A re-run does not fix it - a re-run replays the same commit rather
  than picking up the default branch - so the second push is what turns the
  signal green.

---

## v1.1.3 - 2026-08-10

### Changed

- **Removed a "see below" from the Test Coverage cell and named the two tests
  where they are first mentioned.** Splitting the cell into paragraphs in
  v1.1.2 fixed the two figures reading as a contradiction, but introduced a
  worse problem in the same sentence: the reader was told two tests run weekly
  and pointed forward into four paragraphs, only one of which said which two.
  A pointer that makes a reader hunt is not an explanation, and this cell is
  describing test coverage - the one subject where being vague is
  self-defeating.

  The two are now identified in the sentence that introduces them, with the
  reason attached: they are the only tests depending on anything outside this
  site being reachable, so they are deselected from the deploy run and execute
  weekly. Nothing in the cell now refers forward; the module list moved into its
  own paragraph rather than trailing the figures it has nothing to do with.

### Notes

- An in-page anchor was considered and rejected. Every anchor on this site must
  resolve to an absolute `https`/`mailto` target or to another page, and
  `test_decoded_links_use_absolute_safe_schemes` enforces that by rejecting a
  bare `#fragment` outright. A jump link would have meant a new control type,
  new script, and new coverage - to solve a problem that disappears entirely by
  saying the thing in place rather than promising it later.

---

## v1.1.2 - 2026-08-10

### Changed

- **The Web Automation tab's Test Coverage cell is broken into paragraphs, and
  its two figures now appear together.** The cell read as a single dense block
  in which "73 tests" opened the text and "71 run on the deployment path"
  arrived three sentences later, with nothing in between stating that the second
  is a subset of the first. Both numbers were correct - and both are verified
  against the running suite on every execution - but a reader met two different
  totals for the same suite and had no way to see they were not in conflict. A
  figure that is accurate and reads as a contradiction is still a defect in the
  page.

  The total and the deployment-path count now sit in the same sentence with the
  relationship stated, and the remaining detail is split by subject: how the
  suite grows without being edited, which two tests are held off the deployment
  path and why, and the Chromium-only CI caveat.

- `css/apolskiybiz.css` gained a paragraph rule for project-table cells, since
  the browser default margin would otherwise push the first line away from the
  cell's own padding.

### Notes

- The equivalent figures in the case study were left alone: that passage already
  says "the deployment pipeline runs 71 of them", which states the relationship
  the tab was missing.

---

## v1.1.1 - 2026-08-10

### Changed

- **The link-obfuscation claim now states what it does not protect against.**
  Nothing previously written was false - each claim was scoped to "the raw
  markup" or "visible text", and both remained true - but a reader could
  reasonably infer a guarantee that was never there, and the limitation was
  stated nowhere.

  What it actually buys: it defeats scrapers that fetch HTML without executing
  JavaScript, which is most of them. What it does not: once the decoder runs,
  the address is a working `mailto:` in the DOM, so the browser shows it in the
  status bar on hover and devtools shows it outright. Base64 is an encoding
  rather than a cipher, so a scraper that decodes `data-` attributes gets it
  without executing anything. And any headless browser defeats the mechanism
  entirely - which this repository already demonstrated in a different section,
  where the automation's crawler is documented as rendering pages in a real
  browser *because* an HTTP-only crawler would find none of these links. The
  bypass was described three sections above the claim; the two were never
  connected.

  Keeping the address in a real anchor is a deliberate trade, now recorded as
  one: constructing it at click time would keep it out of the DOM at the cost of
  a reader's ability to copy or middle-click it, and would stop nobody who can
  run a browser. A portfolio exists to be contacted.

  Also noted: the same encoding on the GitHub, LinkedIn and Docker Hub links
  buys no anti-spam value at all. Those URLs are meant to be found; they share
  the mechanism only because it is applied uniformly.

---

## v1.1.0 - 2026-08-10

### Added

- **A meta description on `index.html` and `case-study.html`.** The title and
  the description are the whole of what a search result shows, and the site had
  only the first. Neither is visible anywhere in the rendered page, so their
  absence was invisible to a reader and to every check that existed.
- Both are now held to a length range by the automation suite. That check caught
  the case-study description on the run that introduced it: 199 characters
  against a 160 ceiling, which a search result would have truncated mid-sentence.

### Changed

- **The document title now identifies the person rather than the file types.**
  It read `Sample Projects PYTHON/GO//Playwright/JavaScript/HTML/CSS` - a
  keyword list, carrying a stray double slash, that named neither the owner nor
  what the site is. The title is the single most visible piece of text the site
  has: it is the browser tab, the bookmark, and the blue line in a search
  result. It is now
  `Aleksandr Polskiy - Staff / Principal Software QA Engineer Portfolio`,
  matching how the profile header already describes the role.
- `404.html` and `site.webmanifest` brought in line with the same wording, so
  the tab title, the install prompt and the error page no longer disagree about
  what the site is called.

### Notes

- The old title was pinned by an automated check that required the word
  "Playwright". That assertion moved with this change - see the corresponding
  entry in the
  [automation suite's changelog](https://github.com/apolskiy/PlaywrightAPWebsiteAutomation/blob/main/CHANGELOG.md).
  A title check tied to one library in a list that keeps changing was asserting
  the wrong invariant; the owner's name is the part that has to be there.

---

## v1.0.0 - 2026-08-10

First release under version tracking. The site predates this file; commit-level
history before this point is in git. This entry records the state as shipped,
and the changes that landed with it.

### Added

- **VM Cluster Deployment tab**
  ([apolskiy/VM-Deployment-and-Configuration](https://github.com/apolskiy/VM-Deployment-and-Configuration)),
  the fifth project panel. Covers the golden-image deploy path, the
  credential-free image and its per-guest cloud-init identity, the encrypted
  inventory and its Python-to-Go interoperability, and the measured cost of a
  load-balancer failover.
- **Three Engineering Outcomes rows** citing that tab: the failover cost cut
  from roughly 2 lost requests in 10 to at most the one already in flight; the
  image made publishable without granting access to every cluster deployed from
  it; and the two things the runner made it easy not to test, covered anyway.
- **`CHANGELOG.md` and per-section documentation stamps** in `README.md`.

### Changed

- **Technical Skills Matrix** extended with the capabilities this project
  demonstrates: PowerShell automation and strict static typing under
  *Automation & Programming*; HTTP load balancing with active health checking,
  AES-256-GCM authenticated encryption, Ed25519 key management and
  credential-free image hardening under *Networking & Security*; and
  infrastructure provisioning, golden-image pipelines, cloud-init first-boot
  provisioning, OCI registries and high-availability failover testing under
  *Infrastructure & DevOps*.
- **Published suite-size figures** on the Web Automation tab and in the case
  study moved to **71 tests / 69 on the deployment path**. These are not
  maintained by hand: they carry `class="suite-count"` and are read back off the
  page by the automation suite on every run, so a stale figure fails a build
  rather than decaying quietly.
- **Project Structure** in the README corrected - `.editorconfig`,
  `.gitattributes` and `.gitignore` are tracked and were missing from the
  documented tree, which made the "every tracked file is served or required by
  Pages" claim inaccurate as written.

### Notes

- Adding a tab needs no change to `js/apolskiybiz.js`. The router binds by
  `data-tab` and the citation controls by `data-target`, so publishing a tab is
  a nav item plus a panel.
- The site is re-validated end to end after every content push by
  [PlaywrightAPWebsiteAutomation](https://github.com/apolskiy/PlaywrightAPWebsiteAutomation),
  which now runs 69 checks against it on the deployment path.
