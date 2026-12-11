# CryptoDrishti

**Cryptographic discovery, evidence, and migration planning for software estates.**

CryptoDrishti is a local-first prototype that inventories cryptographic assets across source code, dependencies, binaries, certificates, configuration, container images, and explicitly selected TLS endpoints. It keeps evidence with each finding, estimates quantum-related exposure, and helps teams plan purpose-aware migration.

> **Project status:** Demonstration and research software developed for SIH26164 / Smart India Hackathon 2026. It is not a certified security product, and its results should be reviewed by qualified practitioners before they are used to make production decisions.

## The problem it addresses

Cryptography is rarely in one place. It may be called directly by an application, arrive through a dependency, be embedded in a binary, configured in a server, or negotiated by a remote endpoint. A package manifest can show that a library supports RSA without proving that an application uses RSA. CryptoDrishti records the technique and assurance behind a result so reviewers can distinguish capability from declared, used, or observed cryptography.

Migration also depends on purpose. A signature algorithm and a key-establishment algorithm need different replacements. When the evidence does not reveal purpose, CryptoDrishti can leave the target unresolved for investigation rather than make a misleading recommendation.

## What it can inspect

| Surface | What CryptoDrishti looks for | Evidence notes |
| --- | --- | --- |
| Source code | Python AST analysis and language-specific rule packs for C/C++, C#, Go, Java, JavaScript, PHP, and Ruby | Python AST analysis can inspect call structure; rule packs are pattern based |
| Dependencies | Cryptographic capability and post-quantum support in supported package manifests | A dependency finding indicates capability, not necessarily runtime use |
| Binaries | Cryptographic symbols, constants, and version strings in ELF files | Symbols provide stronger evidence than a matching raw string |
| Certificates | X.509 certificates and supported PEM/DER material | Parsed certificate attributes and key properties are reported |
| Configuration | Common TLS, SSH, OpenSSL, and Java security settings | Findings reflect configuration text, not necessarily live behavior |
| Container images | OCI layouts, OCI tar archives, and `docker save` archives | Layers are replayed so current and historical files can be distinguished |
| TLS endpoints | A TLS handshake against endpoints named by the operator | Optional network sensor; only explicitly supplied endpoints are considered |

Sensor coverage and depth vary. A scan is a useful inventory aid, not a proof that every cryptographic operation has been found.

## From findings to migration work

CryptoDrishti turns raw detector hits into normalized assets, groups repeated evidence for review, classifies algorithm behavior under quantum attacks, estimates portfolio exposure, and proposes migration targets where purpose and evidence support a recommendation.

For example, RSA used to sign data and RSA used to establish a key should not share a post-quantum replacement. A declaration that permits RSA may not reveal either purpose. In that case, the correct next action is to resolve the finding with an owner, not to guess.

Risk scoring uses a configurable estimate of data confidentiality lifetime, migration time, and a range of possible quantum-computer arrival dates. These estimates are planning inputs, not a prediction of a specific “Q-Day.” Review the assumptions for your organization before relying on the ranking.

## Outputs

- **Web console:** Scan inventory, evidence, assessment, migration planning, scan history, and report access.
- **HTML report:** A self-contained report that can be opened locally and printed to PDF.
- **CycloneDX CBOM:** Cryptographic Bill of Materials export in supported CycloneDX versions, with structural and official schema validation support.
- **Command-line summary:** A ranked source-code scan, with optional CBOM output.
- **Local scan history:** SQLite database stored under `data/` by default.

The command-line scan invokes the source scanner. Use the web console for the full multi-sensor workflow.

## Architecture overview

The application follows a pipeline:

1. The operator selects a directory, image archive, or named TLS endpoint.
2. Input and destination policies validate paths, archives, and network destinations before scanners process them.
3. Independent sensors collect raw cryptographic evidence.
4. The analysis engine normalizes and correlates evidence, classifies algorithms and purpose, scores exposure, and generates migration recommendations.
5. Results are saved locally and rendered in the console, HTML report, or CBOM.

The editable architecture diagram is in [`docs/architecture/architecture.mmd`](docs/architecture/architecture.mmd), with rendered SVG and PNG variants alongside it.

## Requirements

- Python 3.10 or newer
- `pip` and Python's built-in `venv` module
- macOS, Linux, or Windows with Python available on `PATH`

No hosted account, API key, or external database is needed for a local run. The demo works offline. The optional TLS sensor needs network access only when you explicitly provide endpoints.

## Install and start

```bash
git clone https://github.com/RahulGowda26/CryptoDrishti.git
cd CryptoDrishti

python3 -m venv .venv
# macOS / Linux
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python run.py
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000). The console is bound to localhost by default.

## Run the offline demo

```bash
python run.py --preflight-offline
python run.py --demo
python run.py
```

The demo uses synthetic, committed fixtures. It builds the demo artifacts, scans a sample service estate and a container archive, and saves demo results in the local database. It is designed to run offline and does not probe a real TLS endpoint by default. **Running `--demo` clears existing scan history** so that the console shows the demonstration state.

To check the running console and its demo state, use:

```bash
python run.py --preflight
```

To rebuild the prepared demo state after other scans have been added:

```bash
python run.py --demo-reset
```

The demo fixtures and their purpose are described in [`demo/README.md`](demo/README.md).

## Scan a project

Use the web console to run the broader set of scanners against a directory or supported image archive. For a source-only command-line scan:

```bash
python -m app.cli scan /path/to/project
```

Add a label, show more ranked results, or write a CycloneDX CBOM:

```bash
python -m app.cli scan /path/to/project --label payments-service --top 30
python -m app.cli scan /path/to/project --cbom output.cbom.json
python -m app.cli scan /path/to/project --cbom output.cbom.json --cbom-version 1.7
```

To start the console with a scan of a chosen directory:

```bash
python run.py --seed --seed-path /path/to/project
```

TLS probing is optional. If you are authorized to assess the endpoints, you may name them explicitly:

```bash
python run.py --seed --seed-path /path/to/project \
  --seed-endpoints example.com:443,api.example.com:443
```

Without `--seed-endpoints`, the seed workflow does not probe live TLS services.

## Configuration

All settings have defaults. Set environment variables before launching `run.py` to override them.

| Variable | Default | Description |
| --- | --- | --- |
| `CD_HOST` | `127.0.0.1` | Server bind address |
| `CD_PORT` | `8000` | Server port |
| `CD_DB` | `data/scans.sqlite3` | SQLite scan-history path |
| `CD_TOKEN` | unset | API access token; required for non-loopback binds |
| `CD_MAX_FILES` | `25000` | Maximum files read per scan |
| `CD_MAX_ENTRIES` | `400000` | Maximum directory entries visited |
| `CD_SCAN_SECONDS` | `600` | Per-scan time budget; `0` disables it |
| `CD_WORKERS` | `8` | Scanner worker count |
| `CD_MAX_CONCURRENT_SCANS` | `2` | Maximum concurrent scans |

For example, on macOS or Linux:

```bash
CD_PORT=8080 python run.py
```

The application refuses to bind beyond loopback unless `CD_TOKEN` is configured. If using a token, open the console with `http://HOST:PORT/?token=YOUR_TOKEN`. Keep the token private and do not commit it.

## Evaluation and benchmarks

The project includes a labelled benchmark corpus and harness under [`benchmark/`](benchmark/). You can reproduce the current corpus measurement with:

```bash
python -m benchmark.run
```

Benchmark results describe performance on the included developer-authored fixtures. They do **not** measure accuracy on arbitrary real-world enterprise software. Treat them as regression checks for this corpus, not as a production detection guarantee. See [`benchmark/README.md`](benchmark/README.md) and the manifests for methodology and caveats.

## Development and tests

Install development dependencies and run the test suite:

```bash
python -m pip install -r requirements-dev.txt
python -m pytest
```

The tests cover scanner behavior, normalization, risk and recommendations, API behavior, CBOM generation, container handling, and security boundaries. CI configuration is in [`.github/workflows/ci.yml`](.github/workflows/ci.yml).

## Repository layout

| Directory | Purpose |
| --- | --- |
| [`app/`](app/) | API, scanners, analysis engine, storage, reports, and browser console |
| [`demo/`](demo/) | Synthetic sample estate and demo artifact builder |
| [`tests/`](tests/) | Automated tests and scanner fixtures |
| [`benchmark/`](benchmark/) | Labelled corpus, results, and evaluation harness |
| [`docs/`](docs/) | Architecture and project documentation |
| [`submission/`](submission/) | Presentation, demo media, and supporting assets |
| [`presenter/`](presenter/) | Demonstration and presentation notes |
| [`Report/`](Report/) | Project report and supporting material |

## Known limitations

- Python receives AST-based analysis; other language support is primarily rule based and has different evidence depth.
- Binary analysis focuses on ELF. Mach-O and PE coverage is not equivalent.
- Purpose resolution is best-effort; unresolved purpose should be reviewed with the relevant system owner.
- A successful scan can still have gaps due to file limits, permissions, obfuscation, dynamic behavior, or unsupported formats.
- No KMS, HSM, cloud inventory, or Kubernetes control-plane integration is included.
- The included benchmark data is synthetic, and production-wide detection accuracy has not been established.

## Security and responsible use

CryptoDrishti reads files inside the paths you select and may retain evidence locally. Run it with only the filesystem permissions required for your assessment. The default loopback binding is intended for single-machine use; configure access control and an appropriate network boundary before using a non-loopback address.

Only scan systems and endpoints you own or have permission to assess. Do not put private keys, credentials, or sensitive source code into public issues. Report suspected security vulnerabilities privately to the repository owner.

## License

This repository currently has no license file. Until a license is added, reuse and redistribution are not granted by default. Contact the repository owner to discuss permission.
