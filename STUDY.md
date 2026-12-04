# ksr9e-reuse-generation-2026-12-01

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000001605 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-12-01T21:45:14Z |
| Merkle root | `162ab56534bd293d7e53791c8379ffa9b294e485ba946d0fd8ea07f1aefd1461` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **REUSE_GENERATION_ADVANTAGE_SUPPORTED** |
| Files | 9 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/ksr9e-reuse-generation-2026-12-01/`.

## Contents

- `KSR9E_HYPOTHESES.json`
- `KSR9E_REPORT.json`
- `KSR9E_REPORT.md`
- `KSR9E_RESULTS.json`
- `KSR9E_TAMPER.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `VERIFICATION_RESULTS.json`
- `verify_ksr9e_offline.py`
