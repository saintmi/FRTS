# FRTS Student Worksheet — Weekly HTML Quality Standard

**Version:** 1.0  
**Status:** Mandatory production standard  
**Applies from:** Week 2 onward  
**Master UI/interaction reference:** `FRTS_Worksheet_Siswa_Week_01(2).html` (user-provided Week 1 worksheet)  
**Repository:** `saintmi/FRTS`, branch `main`

## 1. Purpose and authority

This document is mandatory before planning, authoring, generating, revising, or approving any weekly FRTS Student Worksheet HTML. Week 1 is the visual, structural, and interaction reference. It is not permission to repeat any academic or security weakness found in that file.

Every weekly module must pass both:
1. **Academic quality:** learning objectives, teaching, vocabulary, stimuli, questions, keys, evidence, rationales, and distractor analysis are valid and coherent.
2. **Technical quality:** rendering, navigation, progress persistence, feedback, PDF export, responsive layout, print layout, data integrity, and answer-key protection work as specified.

Do not generate or label a module FINAL until the academic and technical gates pass.

## 2. Fixed weekly learning structure

Baseline structure, unless the approved curriculum explicitly requires a justified variation:

| Element | Standard |
|---|---|
| Learners | SMP grades 7–9 |
| Sessions | 2 per week |
| Questions | 50 per week |
| Distribution | 25 questions per session |
| Item format | Single best answer, A–D |
| Directions | Indonesian |
| Practice language | English |
| Vocabulary | Review, new, pre-teach/context, challenge, and post-reading recall as relevant |
| Reading questions | Include text evidence and reasoned feedback |
| Student identity | Name, lesson date, tutor/teacher |
| Progress | Autosave, restore, progress count, resume, reset with confirmation |
| Student report | “Unduh Jawaban Siswa (PDF)” |

Preserve the Week 1 hierarchy: learning introduction, two sessions, staged learning, vocabulary cards, reading/stimuli, questions, progress, student report, responsive and print styles. Do not remove a useful master feature without a documented pedagogical or technical reason.

## 3. Learning design and alignment

For each week, define before authoring:
- Learning objectives and observable success criteria.
- Concepts/strategies explicitly taught.
- Sequence of explanation, worked example, guided practice, independent practice, and reflection.
- Skills assessed by each question.
- Difficulty progression and session balance.

Every assessed skill must have been taught or practised. Do not create questions merely to reach 50. Do not silently introduce untaught concepts as if they had been taught.

Use clear Indonesian explanations suitable for SMP learners and accurate English examples. Avoid excessive theory without application.

## 4. Stimuli and reading texts

Every stimulus must:
- Be relevant to the weekly objective and theme.
- Contain sufficient information to answer its linked questions.
- Have coherent facts, chronology, actors, quantities, and conditions.
- Use age-appropriate vocabulary, grammar, length, and genre.
- Avoid dependence on undisclosed external knowledge.
- Have a unique stimulus ID, title, genre, estimated level, word count, and source/originality note where applicable.

Check that every question is linked to an existing stimulus and that the stimulus actually supports the intended answer. Mark uncertain level estimates for teacher review; do not present an estimate as a verified CEFR level.

## 5. Vocabulary quality

Each vocabulary card should provide, as relevant:
- Target word/phrase and part of speech.
- Context-appropriate Indonesian meaning.
- Accurate English example.
- Contextual synonym/related term and contrast where useful.
- Recall prompt with first-letter/letter-count guidance.
- Accepted answer variants for formative checking.

Check meaning, context, part of speech, inflection, register, and nuance. Synonyms are not automatically interchangeable in every sentence. A response not found in the accepted-answer list must not automatically be declared wrong if it may be a valid equivalent; flag it for tutor review. Vocabulary recall remains formative and separate from official reading/assessment scoring.

## 6. Required question record

Every question must have:
- Unique question ID, session ID, and valid stimulus ID (where applicable).
- Learning objective, skill tag, item role, cognitive level, and difficulty.
- Clear student-facing question and exactly four A–D options.
- One defensible best answer.
- Verified answer key and key provenance/status.
- Exact supporting evidence for text-based questions.
- A student-facing rationale.
- Internal analysis of all four options (why each is correct or incorrect).
- Language and level review.

## 7. Answer-key verification

Never derive the key merely from the author's intention or an earlier draft. Solve each item independently without looking at the proposed key:
1. Read the question and identify the task.
2. Solve it from the taught concept and available stimulus.
3. Locate the supporting evidence.
4. Evaluate all four options.
5. Confirm one best answer.
6. Compare the independent result with the authored key.

A key is not verified merely because the rationale repeats it. If two options can reasonably be defended, revise the question or options. Any unresolved disagreement blocks final approval. Draft/proposed/teacher-review-required keys must never be represented as official or used for final scoring.

**Acceptance target: 50/50 questions independently verified; 100% of keys and rationales checked; zero unresolved ambiguous items.**

## 8. Rationale and distractor standard

A rationale must teach the reasoning, not merely repeat the answer. It should connect:
- The taught theory or strategy.
- What the question asks.
- Relevant clue(s) in the stimulus.
- The evidence or inferential chain.
- Why the best answer fits.
- Why plausible alternatives fail.

Apply the appropriate method by skill:
- **Explicit detail:** identify the exact statement and its relation to the question.
- **Main idea:** explain how the answer covers the central message rather than one detail.
- **Purpose/genre:** connect purpose to text structure, content, audience, and genre.
- **Inference:** show the clues and valid reasoning; do not guess beyond the evidence.
- **Vocabulary in context:** use the sentence and context, not dictionary translation alone.
- **Paraphrase:** explain preserved meaning and check actor, time, quantity, condition, negation, and cause/effect.
- **Sequence/procedure:** show the correct order and textual basis.
- **Task words:** explain the command word and the kind of response/information it requires.

For every item, internally analyse A, B, C, and D. Identify why each wrong option is unsupported, contradictory, too broad/narrow, changes a material detail, or answers a different task. Do not use arbitrary or nonsensical distractors.

## 9. Mandatory academic backtest

Backtest every question, not a sample.

| Code | Check | PASS requirement |
|---|---|---|
| BT-01 | Objective alignment | Measures the stated objective |
| BT-02 | Theory alignment | Concept was taught/practised |
| BT-03 | Clarity | Wording is unambiguous |
| BT-04 | Stimulus sufficiency | Necessary information is available |
| BT-05 | Key correctness | Exactly one best answer |
| BT-06 | Independent solve | Independent answer matches the key |
| BT-07 | Evidence | Accurate, sufficient evidence where relevant |
| BT-08 | Rationale | Correct, reasoned, and teachable |
| BT-09 | Distractors | All four options analysed |
| BT-10 | Language | English/Indonesian usage is accurate |
| BT-11 | Learner level | Appropriate for the target group |
| BT-12 | Ambiguity | No unresolved alternate interpretation |

Whole-bank checks:
- Exactly 50 questions and 25 per session.
- Unique IDs; no accidental duplicates or missing items.
- All stimulus references resolve.
- All keys point to existing A–D options.
- No orphan key, question, or stimulus reference.
- Competency and difficulty distribution match the blueprint.
- No inconsistency between question, key, evidence, rationale, and feedback.

Use an authoring check and an independent solving check. Resolve all differences and retest changed items. Do not relabel FAIL as PASS to satisfy a target.

## 10. Student HTML functionality

Preserve and test:
- Student identity fields.
- Responsive two-session layout and stage navigation.
- Vocabulary recall and review.
- Radio answer selection and evidence input.
- Live progress count and percentage.
- Autosave on input/change and safe page exit.
- Restore saved progress on the same browser/device.
- Resume action and reset with confirmation.
- Clear storage-unavailable feedback.
- Print layout and “Unduh Jawaban Siswa (PDF)” export.

Local browser storage is device/browser-specific. Do not claim cross-device sync unless an authenticated backend implementation actually provides it.

### Answer-key security boundary

The student HTML is a public/client-side artifact. Hiding feedback in the interface does **not** protect keys embedded in JavaScript, JSON, HTML attributes, or bundled assets. Therefore:
- Do not embed teacher answer payloads or official reading keys in student HTML.
- Official scoring and answer feedback must come from an authorized server endpoint using the exact bank/version/session/question identity.
- Teacher-only answer payloads must remain in a private teacher/admin workflow and must not be committed to a public repository or included in a student download.
- If the standalone draft has no authorized scoring connection, label scoring/feedback as pending server validation. Never invent a score or reveal a key locally.
- A question's key/evidence/rationale may be shown only after a valid attempt and an authorized response permits it.
- The student PDF must never disclose keys, evidence, or explanations for unanswered questions.

This security rule takes precedence over copying a client-side implementation detail from Week 1.

## 11. Technical and data-integrity tests

Before approval, verify:
1. HTML opens without fatal errors.
2. Embedded student data parses successfully.
3. All 50 questions render.
4. All IDs are unique and consistently use the correct week/session prefix.
5. All stimulus links resolve.
6. Every option set has A–D exactly once.
7. No key is present in student HTML or its downloadable assets.
8. No feedback is cross-wired between questions.
9. Autosave, restore, resume, and reset work.
10. PDF generates and is inspected page by page/sample-wise for clipping, missing text, and unauthorized key disclosure.
11. Responsive layout works on desktop, tablet, and phone.
12. Print layout remains readable and complete.
13. Browser console has no relevant runtime errors.

Do not leave Week 1 identifiers in a later week unless they are explicitly historical references. Use week-specific storage keys so progress from different weeks cannot overwrite one another.

## 12. Release gates

- **Gate 1 — Blueprint:** objectives, theory, session map, and question distribution approved.
- **Gate 2 — Content:** vocabulary, stimuli, 50 questions, keys, evidence, rationales, and distractor analysis authored.
- **Gate 3 — Academic backtest:** all 50 items pass independent verification.
- **Gate 4 — HTML generation:** master layout preserved; correct week data and identifiers integrated.
- **Gate 5 — Functional backtest:** progress, feedback integration, PDF, key protection, mobile, and print pass.
- **Gate 6 — Final audit:** all defects fixed and retested; evidence/report recorded.

A failed gate blocks final status.

## 13. Prohibited practices

Do not:
- Fill the quota with duplicated or low-validity questions.
- Guess keys or infer them from the author's intention.
- Use generic rationales unrelated to the actual stimulus.
- Claim evidence that does not support the answer.
- Accept synonyms without contextual checking.
- Leave multiple defensible answers unresolved.
- Treat proposed keys as official.
- expose teacher keys in student HTML/PDF/public GitHub assets.
- Remove master features without justification.
- Claim tests passed without running them.
- Call a module final while known failures remain.
- Create unnecessary duplicate revision/audit files.

## 14. Required weekly audit report

Record:
- Week, version, HTML filename, bank/session identity, and audit date.
- Objective/material/stimulus/vocabulary results.
- Questions: total, PASS, FAIL.
- Keys independently verified and key provenance.
- Evidence, rationales, and distractor analysis coverage.
- Defects found, fixes, and retest results.
- Rendering, data integrity, autosave/restore, feedback, PDF, key security, mobile, and print results.
- Remaining limitations and release decision.

Allowed decisions:
- **PASS — FINAL:** all academic and technical requirements pass.
- **FAIL — REVISION REQUIRED:** defects remain.
- **BLOCKED — REVIEW REQUIRED:** an owner/teacher decision or authorized backend dependency remains.

## 15. Mandatory pre-generation checklist

- [ ] This standard has been read.
- [ ] Week 1 master HTML has been checked as the UI/interaction reference.
- [ ] Learning objectives and taught theory are defined.
- [ ] Two-session blueprint is complete.
- [ ] Vocabulary has been context-checked.
- [ ] Stimuli have been reviewed.
- [ ] All 50 questions and options are complete.
- [ ] All keys have independent verification.
- [ ] Every rationale is accurate and teachable.
- [ ] Every distractor has been analysed.
- [ ] Academic backtest is 50/50 PASS.
- [ ] Student HTML contains no teacher answer payload.
- [ ] Functional and PDF tests pass.
- [ ] Final audit evidence is recorded.

## 16. Governing principle

**Academic accuracy outranks speed. Correct keys outrank question count. Explanations must teach reasoning, not just disclose answers. Every item must be defensible linguistically, logically, and pedagogically. Every technical feature must be tested, not merely displayed.**

No weekly FRTS Student Worksheet may be marked final without academic backtest, technical backtest, and final audit.
