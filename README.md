# Quality Record Bench

A small benchmark that tests whether AI systems can review quality documents and cite the evidence for each defect. Kalif Shear built it as an original portfolio project.

A reviewer reads fictional records and decides whether to return each package for correction. It then cites the record behind each defect. Cases cover batch-record revisions and reviewer independence, QC summary reconciliation and deviation closure. QA practice inspired the setting. Every rule and record is original to this benchmark. The cases involve no biological procedures or real release decisions.

## Quick start

Requires Python 3.10+ and Docker. Use a new destination for each run.

```sh
python3 -m unittest discover -s tests -v
python3 -m qrb.generate --seed 34 --solver runs/demo/solver --key runs/demo/author/key.json
docker build --target solver -t quality-record-bench:solver .
docker build --target verifier -t quality-record-bench:verifier .
./run-container.sh show runs/demo
```

The generator writes the case records to `runs/demo/solver/cases.json` and the rules and response format to `runs/demo/solver/instructions.txt`. Give only those two files to the system under test. Save its JSON output to `runs/demo/submission.json`, then run:

```sh
./run-container.sh grade runs/demo
```

Seed 34 is the public practice seed. For an evaluation, generate a new case set from an undisclosed seed. The generator refuses a key path inside the solver directory. The case-set digest in the grader output identifies the run. Run the system under test in an isolated environment with no access to this repository, the grading key, the grader container or past results. A read-only sandbox still allows file reads, so it cannot keep the key private on its own.

## What is scored

A case is an exact match when the decision and the full set of defect-code and evidence-ID pairs agree with the key. Finding order does not matter. A correct decision with wrong findings counts only toward the separate decision score. Unsupported or off-subject findings lose exact credit. A case the submission leaves out scores zero. The grader parses the submission as JSON and never runs it.

The grader rejects a submission with duplicate case IDs, duplicate findings, duplicate JSON keys or more than 256 KB. One malformed review makes the whole submission invalid.

See [the pilot report](REPORT.md) for the design, controls, pilot protocol and limits.
