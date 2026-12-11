# CryptoDrishti

**Find cryptography across a software estate. See the evidence. Plan what to change.**

CryptoDrishti is a local-first tool for discovering cryptographic assets and assessing their exposure to future quantum attacks. It scans source code, dependency manifests, ELF binaries, certificates, cryptographic configuration, local container images, and optionally TLS endpoints that you name. It brings the results together in an evidence-backed inventory, a migration view, a self-contained HTML report, and a CycloneDX Cryptography Bill of Materials (CBOM).

> **Status:** Research and demonstration software created for SIH26164 / Smart India Hackathon 2026. It is a prototype, not a certified security product. Review findings and assumptions with the owners of the systems being assessed.

**Demo video:** [Watch the CryptoDrishti walkthrough](https://youtu.be/ozoNwGR3Iq8) · **Architecture:** [Open the architecture diagram](docs/architecture/architecture.png)

## Contents

- [Get started](#get-started)
- [What the demo shows](#what-the-demo-shows)
- [How CryptoDrishti works](#how-cryptodrishti-works)
- [Discovery coverage](#discovery-coverage)
- [Use it on your own project](#use-it-on-your-own-project)
- [Reports and CBOM](#reports-and-cbom)
- [Configuration](#configuration)
- [Evaluation and tests](#evaluation-and-tests)
- [Limitations and responsible use](#limitations)

## Get started

You need Python 3.11 or newer. The demo runs locally and does not need an API key, cloud account, or network connection.

```bash
git clone https://github.com/RahulGowda26/CryptoDrishti.git
cd CryptoDrishti

python3 -m venv .venv
# macOS / Linux
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python run.py --preflight-offline
python run.py --demo
python run.py
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000) to use the console. The preflight command checks that the offline demo is ready. The demo command creates synthetic sample data and scans it. **It deletes existing scan history in the local database** so the console opens with the prepared demo results.

To start the console without demo data, use `python run.py`. To check the running console, use `python run.py --preflight`.

## What the demo shows

The demo is built from small, synthetic files you can inspect in [`demo/estate/`](demo/estate/). It demonstrates that an algorithm name alone does not determine the right migration:

| Example | Evidence and purpose | Example direction |
| --- | --- | --- |
| RSA in the payments service | RSA-PSS signing call site | ML-DSA-65 signature migration |
| RSA in the gateway service | RSA-OAEP key establishment | KEM or hybrid key-establishment migration |
| RSA allowed by a configuration | Declared, but purpose is not established | Resolve the use before selecting a target |

The demo also builds a local container archive, scans its layers, demonstrates a historical finding, saves an assessment override, and includes a deliberately refused network destination so the scan is marked partial. The refused address is stopped by the destination policy before a socket is opened. See [`demo/README.md`](demo/README.md) for the complete walkthrough and expected demo inventory.

## How CryptoDrishti works

The application has five stages:

1. **Select a target.** Choose a source tree, a supported local image archive, or optionally provide TLS endpoints.
2. **Inspect it with independent sensors.** Each sensor records what it found and where it found it.
3. **Build an asset inventory.** Raw detector hits are normalized and related evidence is correlated.
4. **Assess and plan.** Findings are classified, ranked using the configured risk assumptions, and matched to migration targets when their purpose is sufficiently clear.
5. **Review and export.** Use the console, report, or CycloneDX CBOM to share results with technical and non-technical reviewers.

![CryptoDrishti architecture](docs/architecture/architecture.png)

The diagram source is [`docs/architecture/architecture.mmd`](docs/architecture/architecture.mmd). The scanners and analysis engine run locally. The optional TLS sensor is the only part that makes outbound connections, and it checks only endpoints explicitly supplied by the operator.

## Discovery coverage

| Scanner | What it reads | How to interpret the result |
| --- | --- | --- |
| Source | Python AST and rule packs for C/C++, C#, Go, Java, JavaScript, PHP, and Ruby | Python has structured AST analysis; other language packs are pattern based and do not provide identical semantic coverage |
| Dependencies | Supported dependency manifests and known crypto capabilities | Shows that a library may provide cryptography; it does not prove the application calls it |
| Binaries | ELF symbols, cryptographic constants, and version banners | A symbol can be strong evidence; a matching string alone can be less certain |
| Certificates and key material | Supported X.509, PEM, and DER content | Parsed fields are reported as evidence; handle scan data according to your organization's key and source-code policies |
| Configuration | Common nginx, Apache, sshd, OpenSSL, and Java security settings | A configuration declaration does not necessarily establish runtime use or purpose |
| Containers | Local OCI layouts, OCI tar archives, and `docker save` archives | Layers are replayed; findings can distinguish effective files from material present only in historical layers |
| TLS endpoints | Handshake details from explicitly named endpoints | Optional and network-dependent; only scan systems you are authorized to assess |

Each scan reports whether it completed and why it may be partial. Time limits, file limits, permissions, unsupported formats, sensor errors, or refused endpoints can leave gaps. A partial inventory should not be interpreted as a clean bill of health.

## Understanding findings and recommendations

CryptoDrishti keeps **evidence**, **assurance**, and **purpose** with findings:

- **Evidence** points to a location or observation and describes the detection method.
- **Assurance** separates capability, declaration, observed use, and direct use where the scanner can establish it.
- **Purpose** describes the operation, such as signature, key establishment, encryption, hashing, or authentication. It can remain unresolved when the evidence is insufficient.

This matters because migration depends on use. RSA used for signatures needs a signature replacement; RSA used for key establishment needs a key-establishment replacement. When purpose is unknown, CryptoDrishti may leave the recommendation unresolved rather than guess.

Risk ranking uses configurable assumptions about data lifetime, migration time, and a range of possible quantum-computer arrival dates. These are planning estimates, not a prediction of when a cryptographically relevant quantum computer will exist. Review or override the inputs for your environment before using the ranking to prioritize work.

## Screenshots

The following are captures of the running console and generated report, not mockups.

![Portfolio assessment](submission/screenshots/01-assessment.png)

![Cryptographic inventory](submission/screenshots/04-inventory.png)

![CycloneDX CBOM export](submission/screenshots/05-cbom-export.png)

![Generated HTML report](submission/screenshots/08-report.png)

## Use it on your own project

### Web console: full scan workflow

Start `python run.py`, open the console at `http://127.0.0.1:8000`, and select a source directory or supported image archive. The console runs the broader scanner workflow and provides scan progress, history, evidence, assessment, migration planning, reports, and CBOM export.

### Command line: source scan

The CLI runs the source-code scanner and prints a ranked summary:

```bash
python -m app.cli scan /path/to/project
```

Add a label, display more findings, or write a CycloneDX CBOM:

```bash
python -m app.cli scan /path/to/project --label payments-service --top 30
python -m app.cli scan /path/to/project --cbom output.cbom.json
python -m app.cli scan /path/to/project --cbom output.cbom.json --cbom-version 1.7
```

The CLI scans source only. Its CBOM is therefore a source-scan inventory, not the full multi-sensor inventory that the console can create.

### Open the console with an initial scan

```bash
python run.py --seed --seed-path /path/to/project
```

To include a live TLS check, provide only endpoints you are authorized to assess:

```bash
python run.py --seed --seed-path /path/to/project \
  --seed-endpoints api.example.com:443,login.example.com:443
```

If `--seed-endpoints` is omitted, this workflow does not probe live endpoints.

## Reports and CBOM

- **HTML report:** Self-contained, suitable for local review and printing to PDF. It includes the scan findings rather than only a short top-ranked subset.
- **CycloneDX CBOM:** Exports cryptographic assets and detection evidence in CycloneDX 1.6 or 1.7. The project includes the corresponding official schemas for offline validation; structural and official schema results are reported separately.
- **SQLite history:** The console stores scans and assessment overrides locally in `data/scans.sqlite3` by default.

## Configuration

Defaults work for a local run. Optional environment variables can be set before starting `run.py`:

| Variable | Default | Purpose |
| --- | --- | --- |
| `CD_HOST` | `127.0.0.1` | Server bind address |
| `CD_PORT` | `8000` | Server port |
| `CD_DB` | `data/scans.sqlite3` | SQLite database path |
| `CD_TOKEN` | unset | API token; required to bind beyond loopback |
| `CD_MAX_FILES` | `25000` | Maximum files read by a scan |
| `CD_MAX_ENTRIES` | `400000` | Maximum directory entries visited |
| `CD_SCAN_SECONDS` | `600` | Per-scan time budget; `0` disables the time limit |
| `CD_WORKERS` | `8` | Scanner worker count |
| `CD_MAX_CONCURRENT_SCANS` | `2` | Maximum number of simultaneous scans |

Example:

```bash
CD_PORT=8080 python run.py
```

The server refuses a non-loopback bind unless `CD_TOKEN` is set. If you configure a token, open `http://HOST:PORT/?token=YOUR_TOKEN` once to establish the console session. Treat the token as a secret. This is single-operator access control, not a multi-user identity system.

## Evaluation and tests

The benchmark harness uses a labelled, developer-authored corpus:

```bash
python benchmark/run.py
python benchmark/run.py --no-tls
```

The measurements describe that corpus only. They are not a measure of detection accuracy on arbitrary real-world code. See [`benchmark/README.md`](benchmark/README.md) and [`benchmark/manifest.json`](benchmark/manifest.json) for scope, matching rules, and known gaps.

To install development dependencies and run tests:

```bash
python -m pip install -r requirements-dev.txt
python -m pytest
```

Continuous integration is defined in [`.github/workflows/ci.yml`](.github/workflows/ci.yml).

## Project layout

| Path | Contents |
| --- | --- |
| [`app/`](app/) | API, scanners, analysis, risk and recommendation engines, database, report generation, and web console |
| [`demo/`](demo/) | Synthetic estate and demo fixture builder |
| [`tests/`](tests/) | Automated tests and scanner fixtures |
| [`benchmark/`](benchmark/) | Labelled corpus, benchmark harness, results, and methodology |
| [`docs/`](docs/) | Architecture diagrams and project documentation |
| [`submission/`](submission/) | SIH presentation, screenshots, walkthrough, and demonstration media |
| [`presenter/`](presenter/) | Demo script and presentation notes |
| [`Report/`](Report/) | Project report and supporting material |

## Limitations

- Detection depth differs across scanners and languages. Most non-Python source analysis is rule based.
- Binary coverage focuses on ELF and does not provide equivalent Mach-O or PE analysis.
- Purpose resolution is best-effort. Ambiguous findings may need discussion with the system owner.
- Dynamic behavior, obfuscation, inaccessible files, unsupported formats, and scan limits can hide assets.
- The project does not integrate with KMS, HSM, cloud asset inventory, Kubernetes control planes, or container registries.
- Synthetic benchmark results do not establish production-wide accuracy.

## Security and responsible use

The service can read files under selected scan paths and store finding evidence locally. Run it with the minimum filesystem access needed for the assessment. Keep the console on loopback unless you understand and configure the token and network boundary.

Scan only code, images, and endpoints you own or are authorized to assess. Do not post private keys, credentials, or sensitive source snippets in public issues.

## License

There is currently no license file in this repository. Until a license is added, reuse and redistribution are not granted by default. Contact the repository owner to request permission.
