# Neo Mate v0.6.0-alpha — Release Notes (Draft)

> **Status:** DRAFT — PUBLISHED AS BINARY-ONLY PUBLIC ARTIFACT.
> **Artifact:** `neo-v0.6.0-alpha-linux-x86_64` (to be built)
> **Public URL:** https://github.com/Hamafet/neo/releases/tag/v0.6.0-alpha (pending)
> **Private source:** Hamafet/neo-mate (private)
> **Public binary:** Hamafet/neo (binary only)

---

## Summary

Neo Mate v0.6.0-alpha is a deterministic, local-first Rust CLI for managing AI workflow validation, evidence reporting, and advisory ranking. This release adds feature-gated IR dry-run validation and local advisory ranking as opt-in capabilities. The default build remains conservative — no features are enabled by default.

---

## What Is Included

- **Deterministic CLI core:** 982 tests, 28 safety boundaries, no network/telemetry/secrets
- **Feature-gated IR dry-run validation:** read-only IR contract validation via `neo ir dry-run --input <path>`. 35 tests. Blocked capabilities: shell, unknown operations, unsafe roots, missing approvals. Produces markdown/JSON reports. Disabled by default.
- **Feature-gated local advisory ranking:** deterministic lexical ranking via `neo local advisory search`. 96 tests. Advisory-only — never decides safety, approval, or execution. Disabled by default.
- **Evidence report rendering:** markdown and JSON output contracts for workflow validation and advisory ranking
- **28 safety boundaries:** enforced in all builds via `neo safety list`

---

## What Is Feature-Gated

| Feature | Cargo Flag | Default |
|---|---|---|
| IR dry-run validation | `--features ir-dry-run` | Disabled |
| Local advisory ranking | `--features local-advisory` | Disabled |

To enable: `cargo build --release --features ir-dry-run,local-advisory`

---

## What Is NOT Included

- No tiny LLM runtime
- No model runtime or embedding runtime
- No autonomous agent or executor
- No shell execution capability
- No plugin loading or registry marketplace
- No network or cloud capability
- No AI-driven decision-making

---

## Safety Boundary

28 boundaries enforced. Run `neo safety list` for details. Key boundaries:
- `blocked_forever`: shell execution, YAML execution, plugin loading, registry, network, telemetry, secret storage, source mutation
- `locked_until_controlled_executor`: external tool executor, build system executor, target mutation
- `future_optional`: LLM assist (not implemented)

---

## Test Evidence

| Build | Tests |
|---|---|
| Default | 982 passed |
| With `ir-dry-run` | 1017 passed |
| With `local-advisory` | 1078 passed |

---

## Known Limitations

- IR dry-run is read-only validation only — it does not execute IR workflows
- Local advisory is deterministic lexical ranking — it is not semantic search or AI
- Feature-gated capabilities require recompilation to enable
- Default build produces `neo ir dry-run: not compiled` fallback (exit 127)

---

## Install

```bash
# Download binary (after publication)
wget https://github.com/Hamafet/neo/releases/download/v0.6.0-alpha/neo-linux-x86_64
chmod +x neo-linux-x86_64
./neo-linux-x86_64 --version   # neo 0.6.0-alpha
```

---

## Verification Checklist

- [x] Default `cargo test` passes (982)
- [x] Feature tests pass (ir-dry-run: 1017, local-advisory: 1078)
- [x] `neo safety list` shows 28 boundaries
- [x] `neo ir dry-run` (no feature) exits 127
- [x] Binary name is `neo`
- [ ] SHA-256 checksum verified (after build)
- [x] No risky claims in release notes
- [ ] Public repo (`Hamafet/neo`) receives binary only (after publish)
- [x] Private source (`Hamafet/neo-mate`) not exposed

---

## Short Description

Neo Mate is a deterministic Rust CLI for validating AI workflow instructions and producing advisory evidence reports — without executing, mutating, or going online. It runs locally as a single binary with 28 enforced safety boundaries. Features include read-only IR dry-run validation and deterministic lexical advisory ranking, both opt-in and disabled by default. Neo Mate is private-source, public-binary: the source remains at `Hamafet/neo-mate` and the public artifact is the `neo` binary at `Hamafet/neo`.
