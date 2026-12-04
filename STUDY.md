# e457c-skill-card-2026-11-28

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** The skill card: a governed memory distilled for a cold-start agent.

| | |
|---|---|
| OMEGA seal | OMEGA-000000729 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-28T13:05:29Z |
| Merkle root | `a49546ade8e8789f6c7f7214be219c41993c1fca146572f1a6ee5d40910afa3e` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **SKILL_CARD_TRANSFER_SUPPORTED** |
| Files | 21 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e457c-skill-card-2026-11-28/`.

## Contents

- `E457C_ACCEPTANCE_REGISTRY.json`
- `E457C_DEVIATIONS.json`
- `E457C_EXTERNAL_REVIEW_STATUS.json`
- `E457C_FINAL_REPORT.md`
- `E457C_LIMITATIONS.md`
- `E457C_MANIFEST.json`
- `E457C_NEXT_PLAN.md`
- `E457C_OMEGA_SEAL.json`
- `E457C_PREREGISTRATION.json`
- `E457C_PREREGISTRATION_FREEZE.json`
- `E457C_PUBKEY.pem`
- `E457C_PUBLIC_SUMMARY.md`
- `E457C_RUN_REPORT.json`
- `E457C_SIGNED_BODY.json`
- `E457C_TAMPER_RESULTS.json`
- `E457C_VERIFICATION_RESULTS.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `SALTS.json`
- `verify_e457c_offline.py`
