# docs

Documentation for the **Dataset Provenance & Licensing Platform**.

## Contents

- [**Requirements coverage**](requirements-coverage.md): every SRS requirement with its code and its test or recorded check.
- [**Researchers' own models**](own-models.md): requirements that came after the SRS, how the feature works, and what it protects.
- [**SRS change requests**](srs-change-requests.md): points where the implementation needed a decision, for the team to accept or reject.
- **Project proposal** — the approved final-year project proposal.
- **Software Requirements Specification (SRS)** — in progress.
- **Software Design Specification (SDS)** — in progress.
- **Evaluation report** — added after the experiments.
- **Meeting notes and decisions** — optional working records.

The authoritative proposal is maintained in Google Docs; exported PDF/Word copies will be added here as the versions are finalized.

`python3 scripts/coverage.py` rebuilds the coverage table from `requirements.json`, `own-models.md`, `coverage-notes.json` and the tests of the repositories beside this one. With `--check` it fails when a requirement has neither a test nor a recorded check.

## Project summary

A blockchain-based platform where researchers train AI models on institutionally held datasets without receiving the raw data. It records dataset provenance, licensing, and access decisions in a tamper-evident log, brokers access so owners and researchers stay anonymous to each other, blocks duplicate dataset submissions, and trains models with Compute-to-Data and Federated Learning.

---

Part of the [Dataset Provenance & Licensing Platform](https://github.com/dataset-provenance-platform).
Team: Abel Guta, Derartu Nigatu, Eden Zewdu, Henok Asaye, Hermela Andargie, Lensa Yadesa · Advisor: Dr. Elfelious Getachew · School of Information and Technology Engineering, Addis Ababa University.
