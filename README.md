# autonagent-test-targets

Deliberately vulnerable repository for testing [AutonAgent](https://github.com/benkanejohns/autonagent) scanning.

> **Warning:** Dependencies are intentionally pinned to old, vulnerable versions. Do not use any of this code in production.

## Structure

| Directory | Ecosystem | Known vulnerabilities |
|-----------|-----------|----------------------|
| `node/` | Node.js (npm) | n8n 0.215.0 — CVE-2025-68613 |
| `python/` | Python (pip) | Flask 2.0.1, Werkzeug 2.0.1, Pillow 9.0.0, Cryptography 38.0.0 |
| `go/` | Go modules | containerd 1.5.0, runc 1.0.0, old golang.org/x/net and x/crypto |
| `.github/workflows/` | GitHub Actions | tj-actions/changed-files@v35 (CVE-2025-30066), reviewdog/action-setup@v1 (CVE-2025-30154) |

## How to scan

```bash
git clone https://github.com/benkanejohns/autonagent-test-targets.git
cd autonagent-test-targets
node ~/path/to/autonagent/src/pipeline/cli.js --mode scan
```

AutonAgent scans from the repo root and finds all four ecosystems in one pass.
