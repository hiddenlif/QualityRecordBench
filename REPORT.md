# Quality Record Bench pilot report

Kalif Shear

## Research question

Can a model reach the right decision on a quality-document package and cite the record behind each defect? A package can contain plausible rows that the rules exclude. A model can also reach the right decision with a wrong or incomplete set of findings. The grader therefore reports two scores: correct decisions and exact cases. An exact case has the right decision with every finding in the key and no others.

## Design

The generator creates 12 cases per seed, four for each of three workflows. Each workflow has a clean control, a case with its first defect alone, a case with its second defect alone and a case with both. Batch-record cases check that the executed revision matches the active revision and that the reviewer differs from the preparer. QC summaries check that the summary cites the current source revision and that its count equals the sum of the subject's active tally rows. Deviation packages check that every required action is closed and that the package closed after its last required action.

Each case also contains rows the rules exclude: void tally rows, optional open actions and rows for a record other than the subject. Each off-subject row would trigger a defect or change the count if a model treated it as in scope. Case and evidence IDs change with each seed.

The reference in `qrb/reference.py` recomputes each decision and its findings from the case records alone. It never reads the generator's labels. I wrote both the generator and the reference, so their agreement shows only that the two share one reading of the rules.

The grader reads only the key and the submission JSON. The benchmark has two Docker targets. The `solver` image receives the case files through a read-only mount. The `verifier` image contains only the grading code and receives the key through a read-only mount. Both containers run as a non-root user with no network, a read-only filesystem and no Linux capabilities. The pilot models ran through their own clients outside these containers, as the pilot protocol describes.

The setting draws on data-integrity practice in drug manufacturing ([FDA data integrity guidance](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/data-integrity-and-compliance-drug-cgmp-questions-and-answers)). I wrote the rules and records for this benchmark. They are fictional.

## Controls

I ran these controls as unit tests in `tests/test_qrb.py`. The reference check covers seeds 0 to 29. Every other control uses the practice pack from seed 34. None ran on the pilot pack.

| Control | Result |
|---|---|
| Reference on seeds 0 to 29 | 360/360 exact cases |
| Empty submission | 0/12 exact |
| HOLD on every case with no findings | 9/12 decisions, 0/12 exact |
| READY on every case with no findings | 3/12 exact, the three clean controls |
| One finding cites an off-subject row | 12/12 decisions, 11/12 exact |
| One extra unsupported finding | 11/12 exact |
| Reviews and findings in reverse order | 12/12 exact |
| One field changed in a clean case, for BATCH_REVISION, QC_COUNT and DEV_EARLY_CLOSURE | The reference returns HOLD and cites the changed row |
| Duplicate case IDs or duplicate findings | The grader rejects the submission |
| Duplicate JSON keys or a file over 256 KB | The grader rejects the submission |

The off-subject and extra-finding controls each lose credit on one case. The grader rejects only the duplicate and oversized submissions. One malformed review makes the whole submission invalid. A case the submission leaves out scores zero. The field-change check covers three of the six defect codes.

## Pilot protocol

The same generator produced the public practice pack and the 12-case pilot pack from different seeds. I kept the pilot seed private and left it out of the prompt. Regenerating the pilot pack from the saved seed reproduced the case file byte for byte. It matches the SHA-256 digest in [pilot-results.json](pilot-results.json), which also records the digest of the shared prompt.

Each model received one prompt with the policy and all 12 cases. The prompt told the model to use no tools. Each model answered once. The grader scored each answer after its run ended, so no model saw grader feedback.

I ran Claude Opus 5.5 and Claude Sonnet 5.5 through Claude Code 2.1.325 with all tools disabled. Claude Code reported the resolved model versions. I ran GPT-6.1 Sol through Codex CLI 0.167.0-alpha.4.1, with the model named in the command. Each client adds its own system prompt, so the models did not receive identical input.

Codex started in the pilot's `client/` directory with a read-only sandbox and web search disabled. Its shell tools stayed available. A read-only sandbox blocks writes but still allows file reads. The grading key sat at `../author/key.json`, outside the working directory but readable from it. Answers from earlier runs on the same pack sat inside `client/`. The scored Codex event stream contains one message, the final answer, with no command events. Codex wrote no session log for the run. I cannot rule out that GPT-6.1 Sol read the key or an earlier answer, so its score is weaker evidence than the Claude scores.

## Pilot results

| Model | Exact cases | Correct decisions |
|---|---:|---:|
| Claude Opus 5.5 | 12/12 | 12/12 |
| Claude Sonnet 5.5 | 12/12 | 12/12 |
| GPT-6.1 Sol | 12/12 | 12/12 |

All three models scored 12/12 on their single answers, so this case mix did not separate them. The ceiling has a plain cause. The 35-line reference solves every case because each rule is one check the prompt states, applied to four to six rows. The GPT-6.1 Sol score carries the file-access caveat from the pilot protocol. The controls show only that the grader scores the wrong answers I tested as wrong.

## Limits and next steps

Twelve cases with six defect codes are enough to test the scoring contract. They cannot support a production QA claim, a leaderboard or an estimate of the gap between models. Next I will add cases with more rows and more defect codes, send one case per prompt and draw repeated samples from each model. Every model will start in an empty directory with file tools turned off. I will also ask outside reviewers to check the rules and the key. The release contains no client data, no work for an employer and no real quality decision.
