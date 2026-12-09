> **Moved.** This project now lives in [`hardening-labs/sigil`](https://github.com/Unskilled0ne/hardening-labs/tree/main/sigil) with its full history. This repository is archived.

# sigil

**A secure software supply-chain gate that proves it catches what it claims to.**

`sigil` is a set of CI gates for the software supply chain — SAST, secret
scanning, a vulnerable-dependency gate, SBOM generation, and signed-artifact
custody — wired so that each gate is **proven against two sample apps that
differ only in their security posture**:

- [`samples/vulnerable/`](samples/vulnerable) — carries a planted issue for every gate
- [`samples/clean/`](samples/clean) — the remediated twin

Every gate must **trip on the vulnerable app and pass the clean one**. A gate
that cannot tell the two apart is not a control — it is decoration. CI runs the
whole matrix on every push with the real engines (no mocks, no fixtures):

```
                       vulnerable app        clean app
SAST (semgrep)         3 findings  → FAIL    0 findings → PASS
Secrets (gitleaks)     2 leaks     → FAIL    0 leaks    → PASS
Dependencies (grype)   high/crit   → FAIL    none ≥ high → PASS
SBOM (syft)            CycloneDX generated
Custody (cosign)       signed SBOM verifies; tampered SBOM is rejected
```

## The gates

| Gate | Engine | What the vulnerable sample plants |
|---|---|---|
| SAST | semgrep + custom rules | `yaml.load` without SafeLoader, `subprocess(shell=True)`, `eval()` |
| Secret scanning | gitleaks | a hardcoded (fabricated) AWS key pair |
| Dependency vulns | grype (`--fail-on high`) | `requests 2.19.1`, `PyYAML 5.3.1`, `Jinja2 2.10` |
| SBOM | syft | CycloneDX component inventory |
| Artifact custody | cosign | sign an SBOM, verify it, and reject a tampered copy |

Custom SAST rules live in [`policy/semgrep/rules.yaml`](policy/semgrep/rules.yaml).

## Run it locally

Requires Docker. Every tool runs from a pinned image, so a local run matches CI.

```bash
bash tests/run_gates.sh
```

Expected tail:

```
 sigil gates: 9 passed, 0 failed
```

## Keyless provenance in CI

Beyond the gate matrix, the [`provenance`](.github/workflows/supply-chain.yml)
job generates an SBOM for the clean sample and **keyless-signs it with
sigstore/cosign** using the workflow's GitHub OIDC identity (Fulcio certificate,
Rekor transparency log) — no long-lived signing key. It then verifies the
signature against the workflow identity and uploads the signed bundle as a build
artifact. This is the piece a real pipeline attaches to its release images.

## Layout

```
samples/vulnerable/   app with one planted issue per gate
samples/clean/        remediated twin
policy/semgrep/       custom SAST rules
tests/run_gates.sh    the two-way gate proof (vulnerable must fail, clean must pass)
.github/workflows/    CI: gates matrix + shellcheck + keyless provenance
```

## Pinned engine versions

semgrep `1.97.0` · gitleaks `v8.21.2` · syft `v1.18.1` · grype `v0.84.0` ·
cosign `v2.4.1` (local) / installer `v3.7.0` (CI). GitHub Actions are pinned by
commit SHA.

## Limits (what this does and does not prove)

- **It proves gate *efficacy*, not completeness.** Each gate is shown to catch
  its planted class of issue and to clear a clean app. It is not a claim that
  these engines catch every vulnerability, secret, or insecure pattern.
- **The dependency gate depends on the upstream vulnerability database.** grype
  resolves against its feed at scan time, so counts shift as advisories land.
  The gate asserts *severity ≥ high present vs. absent*, not a fixed CVE list.
- **The clean sample can still carry low/medium advisories** against current
  pinned dependencies; the gate deliberately fails only at `high` and above.
- **The planted secret and keys are fabricated** test values that match the
  detectors' patterns — they are not credentials for any real system.
- **Keyless signing runs only in CI**, where a GitHub OIDC token exists; the
  local runner uses an ephemeral cosign key pair for the custody proof instead.

## License

MIT — see [LICENSE](LICENSE).
