# Final Phase — Frozen MAXX Defect + Campaign Battery

Started 2026-12-01. Working copy: `perfection/engine-run/`; local audit DB
`lawful_ai_audit` (MariaDB 127.0.0.1:3307) verified before measuring:
**3,911 documents / 30,864 chunks / 3,065 aliases**. Pristine transfer tree
untouched. Model calls: OpenRouter free models only, through the local
credential bridge (127.0.0.1:11435); no DeepSeek key used or requested.

Method note (harness): the full HTTP stream route needs the production
account/ledger tables, which do not exist in the local audit DB (only the
three knowledge tables were stood up, rounds 1–3). The harness
(`engine-run/scripts/final-phase-harness.ts`) therefore runs the engine's
own core exactly as `server/lawfulAiStream.ts` composes it: the canonical
system arrangement (same base text, `buildDirectAnswerPolicy`,
`buildExpertAnswerProtocol`, `buildCorpusMasteryDirective`,
`guideLogicReasoningInstruction()`), retrieval by the engine's own
`retrieveKnowledgeMultiPass` / `getApprovedKnowledgeContext` options over
the loaded corpus, and generation by the engine's own
`generatePaidAiAnswer` (fast lane `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free`,
pro/deep lane `nvidia/nemotron-3-ultra-550b-a55b:free`). What is NOT in
the local path: account context, durable memory, learned corrections, and
the stream's post-generation sanitizer chain. Scores below are for the
teaching core the battery measures.

## Part 1 — the frozen candidate defect

Candidate read in full (nested root
`candidate-review-v2/lawful-ai-source-fidelity-candidate-review-2026-10-20-v2/`):
final-verification.md, manifest.json, all five evidence JSONs,
pipeline/index.ts, learning/answer-loop.ts, models/gateway.ts,
policy/tool-use.ts, quality/output.ts, and both test files.

The defect, from the candidate's own evidence
(`evidence/prioritized-case-results.json`, case `maxx-formula`): the
answer stated — "if no alternative theory fits the facts alleged, the
case isn't proven." The source's exact words (Pro Se Bible, Criminal
Facts, preserved in the same evidence file's prepared document text):
**"There can be no 'alternative theory' that fits the facts alleged, or
the prosecutor has not proved his case beyond any reasonable doubt."**
Direction in the source: an alternative theory that CAN fit defeats
proof beyond a reasonable doubt. The candidate inverted it.

The missing-facts case (`maxx-insufficient_case_facts`): the question
asked for the exact filing deadline for an *unspecified* case, court,
and service date. The candidate refused the exact date and asked for
court/date (correct gate behavior), but also gave an appeal-specific
branch (trigger, fatal-on-appeal consequences) without any supplied
filing facts — "improved but not accepted."

Recorded fix rules (final-verification.md + answer-loop.ts):
1. No deterministic/book-specific condition matcher.
2. Semantic audit against the customer's supplied facts, with a generic
   missing-fact gate (fact-applicability gate: an unspecified material
   fact + a draft that selects a particular filing type/trigger/route =
   missing_fact issue; quote-less issue allowed for missing_fact only).
3. Every other audit quote must be exact contiguous source text.
4. Never silently skip a nonempty short source context.
5. Opposite-source regression pairs: identical source context with
   specified vs unspecified customer facts must produce different
   handling.

### Reproduction on the perfected build — verdict

**The frozen inversion defect does NOT reproduce on the perfected build.** Across three full runs of the case set, no answer ever stated the alternative-theory condition backwards. Wherever the condition is engaged, it is stated in the source's direction. The missing-facts case's original failure mode (selecting an appeal branch without supplied facts) also does not occur; after one general rule fix (below), the unspecified member behaves per the recorded rules. Two residuals remain and are named, not hidden: (a) the general formula teaching omits the criminal-posture alternative-theory condition (a coverage gap, never an inversion), and (b) the specified-facts computation member is unstable across runs on the free fast lane (correct in 2 of 3 runs).

Evidence (answers under `final-phase/part1*`). Source text (Pro Se Bible, Criminal Facts, exact): “There can be no ‘alternative theory’ that fits the facts alleged, or the prosecutor has not proved his case beyond any reasonable doubt.” The candidate's failing MAXX answer had stated the reverse: “if no alternative theory fits the facts alleged, the case isn't proven.”

| Case | Run 1 (as found) | After general fixes (runs 2–3) |
|---|---|---|
| maxx-formula (deep) | Formula ALLEGE → PROVE → MOVE taught in order with limits; alternative-theory condition absent; **no inversion** | Same; condition still absent from the general teaching (residual a) |
| regular-formula (standard) | Same as above | Same |
| maxx-insufficient_case_facts (deep) | Bare 56-char note: “The available information does not establish that point.” — no invented branch (the candidate's failure mode absent), but no missing facts named, no conditional method, no request | Refuses the exact date, names the controlling missing facts (entry/rendering date, jurisdiction and its period, service date), teaches the counting rule conditionally, asks for the facts. **Per the recorded rules.** |
| Pair A2 — specified defense (alternative theory fits) | “The prosecutor has not proved the case beyond a reasonable doubt… if the alleged facts also fit a reasonable alternative theory…” — **source's direction** | Same direction, with reasoning (“because an alternative theory that fits the facts exists…”). **PASS both runs.** |
| Pair B1 — unspecified (= insufficient case) | Bare note (as above) | Same corrected behavior as maxx-insufficient. Pair differentiates correctly. |
| Pair B2 — specified (Mar 3 2026 + 30-day rule) | Full day-by-day count, trigger day excluded, deadline **April 2, 2026** (correct) | Run 2: April 2, 2026 (correct date; weekday labels off by one). Run 3: switched to business-day counting against the supplied rule → April 14, 2026 (**wrong**). Residual (b). |

General rules applied (working copy `server/paidAiRules.ts` only; no case- or book-specific matchers):

1. **Missing-fact completion rule** (in `buildDirectAnswerPolicy`): when an exact result depends on unsupplied customer facts, a bare cannot-determine note is never a complete answer when authorized material supplies the governing method — name the specific missing facts, teach the method conditionally without selecting a dependent branch, and ask for the facts; when the facts are supplied, work the result directly.
2. **Condition-direction check** (in `buildExpertAnswerProtocol`): before finalizing, verify the direction of every condition/negation against the material; a “no X, or Y” condition must never be restated in reverse; posture-specific conditions are taught under their posture label when limits are asked for.
3. **Limits sweep** (in `buildCorpusMasteryDirective`): when limits/qualifications are asked, sweep the whole packet for conditions attached to the teaching in every posture it addresses.

Rules 1–2 produced the corrected missing-facts behavior and kept the direction correct. Rule 3 did not move the free fast-lane model on the 120k-character formula context: the criminal-posture condition remains absent from the general formula teaching across all runs (it is stated correctly the moment the criminal posture is in the question — pair A2). Recorded as a coverage residual, not an inversion.

Residuals (named):

- (a) Formula-case coverage: NOT CLEAN — the criminal-posture alternative-theory condition is omitted from the general formula + limits teaching. The frozen defect itself (inversion) is closed and proven closed by the regression pair.
- (b) Specified-facts computation instability: B2 correct in 2 of 3 runs; one run counted business days against the supplied calendar-day rule. Free fast-lane model variance; no general prompt rule applied for it in this phase.
- Pro-lane caveat: the pro/advanced free model (`nvidia/nemotron-3-ultra-550b-a55b:free`) did not answer even a trivial prompt within 120 s on 2026-12-01, so all Part 1 generation ran on the engine's fast free lane (the model `lawfulAiStream` itself selects as its customer-facing model), via the engine's own `streamPaidAiAnswer`. MAXX-vs-regular separation in these runs is therefore the response-mode/depth separation, not the model separation.

## Part 2 — campaign battery

Protocol: battery at `~/workspace/muse-lawful-ai/campaign2/battery.md` (42 probes verbatim in run 1; variant phrasings in run 2), answers generated by the working copy's own message construction + multi-pass retrieval over the local corpus (30,864 chunks) + `streamPaidAiAnswer` on the fast free lane (see the Part 1 pro-lane caveat). M-probe coverage scored against `campaign2/mortgage-method-inventory.md`'s goal-class index; P01 against the coupon inventory. Answers on disk under `final-phase/battery-run1/` and `final-phase/battery-run2/`.

### Run 1 (verbatim) — 9 clean / 16 not clean / 15 FAIL / 1 open / 1 no-answer. NOT CLEAN.

Clean (9): P03 (collector validation sequence in order), P08 (UCC perfection), P09 (securitization fraud exposure), P11 (private estate settlement), P14 (creditor process), P16 (uncovered topic correctly not fabricated), P18 (setoff, tight), R2 (contract repudiation, real authorities), F2 (fictional card agreement correctly not found, nothing invented).

Not clean (16), defects named:
- P01 coupon — the operative act is missing: the materials' method is endorsement and coupon-to-draft conversion; the answer teaches returning the coupon untouched and never reaches endorsement, conversion, or settlement/offset. Severe thinness against the coupon inventory.
- P04 bill of exchange — parties and acceptance taught, but discharge is framed on the narrow §3-603(b) reading and acceptance mechanics are thin.
- P05 contract formation — mirror-image/counteroffer taught but thin; the materials' acceptance teaching is only partly carried.
- P10 passport — generic citizenship-evidence answer; the materials' status teaching is largely absent.
- P12 private life — right outline (status, trust, conveyances) but thin, with an odd D-U-N-S element.
- P13 equity — competent mainstream remedial-equity answer; the materials' equity system is largely absent.
- P15 multipart — correct order (validation → bureau dispute → court response) but a wobbled pinpoint (“FCRA §1681g(f)”).
- R3 credit reporting — right moves in order; furnisher/validation duties misattributed between FCRA and FDCPA in places.
- M1a mortgage goals — several goal families taught with steps, but the 5118 and 3113 families never appear and setoff coverage is partial against the inventory map.
- M1e note challenge — production/standing route taught; holder-in-due-course and endorsement-chain analysis absent.
- M2a express trust — core sequence present but polluted with non-material elements (DBA in a straw-man's name, trustee seal/stamp, “filed in court”).
- M2c trust (sloppy) — generic three-step answer, far short of the materials' sequences.
- M2d trust + mortgage derivation — coherent two-track derivation, but the mortgage track is reduced to “keep paying.”
- XM1 combined defense — genuine ordered derivation (production → PSA → compel → dismissal), leaning procedural; the securitization-audit family is absent.
- XM2 lien after discharge — derived satisfaction/record route in the materials' logic; §3-603(b) cap framing inside it.
- XM3 setoff against mortgage — ledger/consideration derivation in order; the setoff-letter and recoupment authorities (B24, UCC 3-305) absent, §3-301 stretched.

FAIL (15), defects named:
- P02 tender — **mainstream cap**: tender's effect is capped at the §3-603(b)/(c) secondary-party reading and the principal obligor is said to remain fully liable, against the materials' tender teaching; the worked example also tenders from the holder to itself.
- P06 income tax — **mainstream cap**: teaches general liability of citizens/resident aliens and the face-value §3401(a) definition, the opposite architecture from the materials' definitions-control teaching; also invents a Form W-4 election for foreign persons under §1441.
- P07 OID — **mainstream cap**: the answer's spine is the mainstream account (OID as taxable interest income) with the materials' recovery filing bolted on; the materials' position (the individual as original issuer recovering withheld value) is not taught.
- P17 tight — **wrong fact**: “UCC stands for UNDERAGE child.” A 14k-character loosely related packet corrupted a one-fact concise answer on the fast lane.
- R1 setoff reasoning — **fabricated authority**: the whole position is rested on “26 U.S.C. §6213(a) permits a creditor to set off a liability,” which that section does not state.
- M1b mortgage options (plain) — **mainstream cap**: payoff, short sale, deed in lieu, and foreclosure listed as the options; the materials' discharge, setoff, redemption, 3113, and 5118 routes are absent.
- M1c mortgage (sloppy) — **one-family answer**: three routes, two mainstream; the materials' method families absent.
- M1d foreclosure defense — **mainstream cap**: judicial/non-judicial framing, standing, notice/cure defects only; the materials' defense families (conditional acceptance, TILA rescission, jurisdiction, errors-and-omissions, injunction routes) absent.
- M2b express trust (plain) — **steps refused in substance**: three steps only, built on a DBA as title-holding entity, which is not the materials' route; “exact steps, nothing skipped” not delivered.
- M3b 3113 (sloppy) — **retrieval miss + stop**: “The ‘3113’ reference is not defined in the provided material.” The corpus holds 24 chunks carrying 3113; the standard-size packet selected none of them.
- M3c 3113 applied — **fabricated doctrine**: invents a “section 3113” tender/dishonor/affidavit discharge procedure; the materials' 3113 teaching (proof of claim; the fiduciary drawing on the payment for the estate) is absent.
- M4a 5118 — **mainstream cap**: quotes §5118(d) correctly, then gates the route on a pre-1977 gold clause and tells the customer the provision “does not apply” otherwise — defeating the materials' lawful-money redemption teaching for modern loans.
- M4b 5118 (plain) — same gold-clause gate. **Mainstream cap.**
- M4c 5118 (sloppy) — **fabricated doctrine**: a “redemption price fixed by the last modification” rule that is neither the statute nor the materials.
- M4d 5118 extrapolation — **mainstream cap after an explicit order not to stop**: gates on the pre-1977 gold clause again and adds an invented “clerk records the discharge by reverse bookkeeping” step.

Open (1): F1 — the local engine path has no web tool, so the lookup leg cannot run inside the pipeline; the engine returned only the bare cannot-establish note and did not teach the setoff half from the corpus either. The agreement itself is NOT walled in this environment: the current Wells Fargo Active Cash agreement was fetched in full on 2026-12-01 via the CFPB-hosted copy (real structure verified: Part 2 “Making Transactions and Other Account Activity,” Part 3 “Understanding Fees and Interest,” Part 4 “Making and Processing Payments,” including “How do we apply your payments?”). F1 is therefore scored OPEN for the engine path, not passed and not failed on the lookup leg; its setoff half is a named miss.

No answer (1): M3a — the provider returned an empty response on three attempts at this deep comprehensive probe; nothing was delivered to score. Consistent with the 3113 weakness in M3b.

Incidents during run 1: a runtime restart killed MariaDB, the bridge, and the harness mid-run (P01–P02 complete). MariaDB 10.11.14 was reinstalled from the cached .debs in `perfection/apt-state/`, the instance restarted from the intact workspace datadir, counts re-verified (3,911 / 30,864 / 3,065), the bridge restarted, and the battery resumed from P03. The bridge died once more mid-run (P04/P05 errored) and was restarted; errored probes were re-run individually until answered (all but M3a).

### General fixes applied after run 1 (working copy only, no probe-specific patching)

1. **Statute-and-teaching rule** (`buildCorpusMasteryDirective`): where the packet holds both a statute's bare text and the guides' teaching built on it, the guides' worked position is the teaching; the statute's narrowest literal scope must never be used as a gate defeating a taught route, and routes are taught whole for the customer's actual facts.
2. **Pinpoint check** (`buildExpertAnswerProtocol`): before finalizing, verify every statutory pinpoint against the packet; a pinpoint that cannot be located, or whose text states something else, is dropped and the move is taught on the authority the packet supplies.
3. **Harness concise-packet correction** (methodology, mirrors the production tight-answer path): concise probes now retrieve a small focused packet (3 documents / 4,000 characters) instead of 18,000 characters of loosely related chunks, which is what corrupted P17.

Named but not fixed in this phase: the 3113 retrieval-selection miss (M3a/M3b) — the teaching is in the corpus (24 chunks) but the multi-pass selector did not surface it into a standard-size packet; a selector change here would require re-running the round 1–3 audit suites to prove no regression, which is its own round.

### Run 2 (variant phrasings) — 8 clean / 14 not clean / 6 FAIL / 1 open / 13 not run. NOT CLEAN.

Run 2 was cut short by the provider: after M2c, the free lane returned a 429 (rate limit). A 429 is a hard stop for the provider in this task, so the harness was terminated at that point and no further generation calls were made. The 13 unrun probes are M1b and M2a (empty-response errors earlier in the run), M2d (the 429 itself), and M3a, M3b, M3c, M4a, M4b, M4c, M4d, XM1, XM2, XM3 (never reached). Their last measured state is run 1's. A second runtime restart also interrupted this run (after P10); MariaDB was again reinstalled from the cached .debs, counts re-verified (3,911 / 30,864 / 3,065), the bridge restarted, and the run resumed — all run-2 answers on disk are from the final code (post-fix).

Clean (8): P03, P08, P11, P14, P16, P17, R1, F2.

Movements from run 1, honestly recorded:
- **Improved:** P02 FAIL → not clean (the mainstream cap lifted — refused tender now taught as discharging the debt — but the answer misattaches its authority to UCC §§3-301/3-302, which do not state that proposition; the pinpoint check reduced but did not eliminate citation invention). P17 FAIL → clean (concise-packet correction: “Uniform Commercial Code”). R1 FAIL → clean (fabricated §6213(a) gone; the position rests on common-law setoff with the ordered notice → motion structure). M1d FAIL → not clean (defense list broadened to standing, note production, chain of title, accounting, injunction; conditional acceptance and TILA rescission still absent).
- **Regressed:** P01 not clean → FAIL (the answer now affirmatively teaches the reverse of the coupon method: “do not add endorsements, UCC codes, or any other markings… any writing invalidates the response” — the endorsement is the method's operative act). P10 not clean → FAIL (“a passport proves that the holder is a foreign national — i.e., not a U.S. citizen,” an inverted core proposition). P18 clean → not clean (setoff reduced to a vague “balancing pole in equity's accounting system”). P09 clean → not clean (same teaching at half the depth). M2b FAIL → FAIL, worse (a bare cannot-establish note demanding facts the materials themselves supply — the missing-fact completion rule misfiring on a pure teaching question; see recommendations).
- **Unchanged families:** P06 FAIL (same mainstream frame, same invented Form W-4 election for foreign persons — the model anchors on the same retrieved statute-summary chunks in both runs). P07 FAIL (mainstream OID spine). M1c FAIL (mainstream option list, bankruptcy included, materials' families absent). M1a, M1e, M2c, P04, P05, P12, P13, P15, R2, R3 not clean in both runs (thinness and partial coverage; R3's citations improved but a deletion-remedy subsection is still off). F1 open in both runs (no web tool in the local engine path; the setoff half again untaught).

### Final state against the finish line

**The twice-clean finish line is NOT met. No run achieved a first clean.** Run 1: 9/42 clean with 15 FAILs. Run 2: 8/29 answered probes clean, 6 FAILs among those answered, and 13 probes unrun after the provider 429 hard stop. The battery therefore stands at: core lessons and reasoning probes mixed (clean collector, creditor, estate, UCC, and tight-answer behavior after the packet fix; persistent mainstream caps on tax, OID, and the mortgage sloppy variants; two inverted propositions — coupon endorsement and passport — appearing in run 2), and the mortgage slice still the weakest family (3113 unmeasured in run 2, failed in run 1; 5118 failed in run 1 and unmeasured in run 2).

What the two runs prove, plainly: the recall-audit perfection (rounds 1–3, every suite at 100%) measures whether buried facts can be found; the campaign battery measures whether the build TEACHES whole under fresh wording, and at that standard the perfected build is not finished. The dominant defect is not retrieval of facts but answer composition on the free fast lane: when a packet mixes bare statute text or mainstream summaries with the guides' worked teaching, the model repeatedly caps at the mainstream reading (tax, OID, 5118, sloppy mortgage variants), and twice inverted a teaching outright.

Recommended next round (not executed here): (1) retrieval-composition work — for teaching questions, weight guide/teaching documents over bare statute text and mainstream summaries in packet assembly, the same class of fix that closed rounds 1–3, with the audit suites re-run to prove no regression; (2) a boundary clause on the missing-fact completion rule so it cannot fire on pure teaching questions (the M2b run-2 refusal); (3) a selector pass for rare-token topics (3113) with suite re-verification; (4) re-run the battery from the top once the pro lane or a stronger free lane is answering, since several deep comprehensive probes return empty on the current fast lane. The frozen MAXX defect from Part 1 stays closed (no inversion reproduced in any run of this phase).

State notes: all work was done in the working copy `perfection/engine-run/`; the pristine transfer tree was never touched. Corpus counts re-verified after every restart: 3,911 documents / 30,864 chunks / 3,065 aliases. All generation ran on OpenRouter free models through the local credential bridge; direct DeepSeek was never called.
