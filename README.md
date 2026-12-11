# CryptoDrishti

**Discover cryptographic assets. Understand their exposure. Plan a migration with evidence.**

CryptoDrishti is a local-first cryptographic discovery and quantum-risk analysis prototype. It scans software and deployment artifacts for cryptographic use, records why each finding was made, estimates migration urgency, and can produce a CycloneDX Cryptography Bill of Materials (CBOM).

> **Status:** Research and demonstration software (SIH26164, Smart India Hackathon 2026). It is not a certified security product or a substitute for a cryptographic inventory review by qualified practitioners.

## Why CryptoDrishti?

Cryptography is spread across source code, third-party packages, compiled programs, certificates, configuration, containers, and live services. Knowing that an algorithm appears somewhere is not enough: a dependency may only provide a capability, while a source call site or a TLS handshake may show actual use. CryptoDrishti keeps evidence and assurance alongside findings so teams can distinguish what is known from what still needs investigation.

The tool also treats migration as purpose-dependent. For example, RSA used for signatures needs a different replacement from RSA used for key establishment. When purpose cannot be established, the tool can leave the migration target unresolved rather than imply a false answer.

## Capabilities

- **Source code:** Python AST analysis plus language rule packs for C/C++, C#, Go, Java, JavaScript, PHP, and Ruby.
- **Dependencies:** Cryptographic package discovery across supported dependency manifest formats.
- **Binaries:** ELF-oriented analysis for cryptographic symbols, constants, and version banners.
- **Certificates and configuration:** X.509 certificate inspection and checks for common TLS, SSH, OpenSSL, and Java configuration.
- **Containers:** OCI layouts, OCI tar archives, and `docker save` archives, including files found in historical image layers.
- **TLS endpoints:** Optional handshakes against endpoints explicitly supplied by the operator.
- **Risk and migration:** Purpose-aware post-quantum migration recommendations and configurable portfolio risk assessment.
- **Outputs:** A browser console, self-contained HTML reports, JSON API, and CycloneDX CBOM export with offline schema validation support.

Detection depth varies by sensor and language. Findings are evidence for review, not proof that every cryptographic operation in a system has been discovered.

## Requirements

- Python 3.10 or newer
- `pip` and `venv`
- macOS, Linux, or Windows with Python available on `PATH`

The application does not require a hosted service or API key. The normal demo runs offline. Live TLS endpoint checks require network access and are only performed for endpoints you explicitly provide.

## Quick start

```bash
git clone https://github.com/RahulGowda26/CryptoDrishti.git
cd CryptoDrishti

python3 -m venv .venv
# macOS / Linux
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python run.py --demo
python run.py
```

Open **http://127.0.0.1:8000**. The demo command builds synthetic fixtures, runs scans, and replaces prior scans in the local database with demo data. It does not scan your repositories or contact a live endpoint by default.

To check whether the demo dependencies and fixtures are ready without starting the server:

```bash
python run.py --preflight-offline
```

To check a running console and its demo state:

```bash
python run.py --preflight
```

## Scan a project

Start the console and use its scan workflow to select a source directory or supported container image. You can also run a source scan from the command line:

```bash
python -m app.cli scan /path/to/project
```

Useful options:

```bash
python -m app.cli scan /path/to/project --label payments-service --top 30
python -m app.cli scan /path/to/project --cbom output.cbom.json
python -m app.cli scan /path/to/project --cbom output.cbom.json --cbom-version 1.6
```

The CLI source scan reports its summary and highest-ranked findings. The web console exposes the broader scan workflow, history, evidence, assessment, and reports.

For a pre-populated console using a directory you choose:

```bash
python run.py --seed --seed-path /path/to/project
```

To probe explicitly named TLS endpoints during that scan, pass a comma-separated list:

```bash
python run.py --seed --seed-path /path/to/project \
  --seed-endpoints example.com:443,api.example.com:443
```

Only provide endpoints you are authorized to assess. Endpoint probing is optional; omit `--seed-endpoints` for a filesystem-only scan.

## Configuration

The server binds to `127.0.0.1:8000` by default and stores scan history under the local `data/` directory. These environment variables can adjust runtime behavior:

| Variable | Default | Purpose |
| --- | --- | --- |
| `CD_HOST` | `127.0.0.1` | Bind address |
| `CD_PORT` | `8000` | HTTP port |
| `CD_DB` | `data/scans.sqlite3` | SQLite database path |
| `CD_TOKEN` | unset | Access token for API requests; required when binding beyond loopback |
| `CD_MAX_FILES` | `25000` | Maximum files read in a scan |
| `CD_MAX_ENTRIES` | `400000` | Maximum directory entries visited |
| `CD_SCAN_SECONDS` | `600` | Per-scan time budget; `0` disables the budget |
| `CD_WORKERS` | `8` | Scanner worker count |
| `CD_MAX_CONCURRENT_SCANS` | `2` | Maximum concurrent scans |

For example, on macOS/Linux:

```bash
CD_PORT=8080 python run.py
```

The server refuses a non-loopback bind unless `CD_TOKEN` is set. If you configure a token, open the console using `http://HOST:PORT/?token=YOUR_TOKEN`; the token is exchanged for a local cookie used by the console. Treat the token as a secret and do not commit it.

## Development

Install development dependencies and run the test suite:

```bash
python -m pip install -r requirements-dev.txt
python -m pytest
```

The repository includes CI configuration under `.github/workflows/`. Tests use synthetic fixtures; inspect the relevant test and scanner documentation before interpreting their results as evidence of real-world detection coverage.

## Repository map

| Path | Contents |
| --- | --- |
| `app/` | API, scanners, analysis engine, risk model, storage, CBOM, and web console |
| `demo/` | Synthetic demonstration estate and fixture builder |
| `tests/` | Unit, integration, regression, and security tests |
| `docs/` | Architecture, project context, and implementation notes |
| `submission/` | Hackathon presentation and demonstration materials |
| `presenter/` | Demo and presentation notes |
| `Report/` | Project report and supporting material |

## Limitations

- Python has AST-based analysis; most other supported source languages use rules and do not receive equivalent semantic analysis.
- Binary discovery focuses on ELF artifacts. Detection coverage depends on symbols and patterns available in a binary.
- Purpose and migration target assignment are best-effort. Ambiguous findings may remain unresolved and should be reviewed.
- Scanner coverage is bounded by configured file, entry, size, and time limits.
- The project has no integrations with KMS, HSM, cloud asset inventories, or Kubernetes control planes.
- The included evaluation corpora are developer-created synthetic data; they do not establish production accuracy for arbitrary enterprise estates.

See the [`docs/`](docs/) directory for design and implementation context. For product behavior and security boundaries, review the source and tests alongside this overview.

## Security and responsible use

CryptoDrishti reads files in the paths you choose to scan and may include limited source context in local evidence. Run it with an account that has only the filesystem access needed for your assessment. The default loopback binding keeps the console on your machine. Do not expose it to a network without configuring `CD_TOKEN` and an appropriate deployment boundary.

Please scan only systems and endpoints you own or are authorized to assess. Do not upload real private keys, credentials, or sensitive source code into public issues. Report suspected vulnerabilities privately to the maintainers.

## License

No license file is currently included. Until a license is added, all rights are reserved and reuse or redistribution is not granted by default. Contact the repository owner if you need permission to use or adapt this project.
