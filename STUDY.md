# e264-larger-grammar-2026-11-25

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

**Why this repository exists.** One sealed study from the E/KSR line. The claim, controls and limits are in the bundle; this repository gives it a single auditable URL.

| | |
|---|---|
| OMEGA seal | OMEGA-000000215 |
| Seal verdict | ALLOWED |
| Sealed at | 2026-11-25T12:50:27Z |
| Merkle root | `8d61fe6c15e456eb2d8c456ff823e031f2bcbc5fb5e42d23957480efc1792f0d` |
| Root matches seal | yes |
| Study verdict (from the bundle) | **NOT_SUPPORTED** |
| Files | 20 |

## What this does not prove

A seal certifies that CAIN-42 re-ran this bundle's own verifier and the IP guard at sealing time. It does **not** prove the study's claim is true, it is **not** a third-party audit, and external reviewer attestations remain **0**. Read the bundle's own `*LIMITATIONS*` / `LIMIT*` document before citing a number. The study is a constructed microcosm unless its report says otherwise.

## Verify it

```bash
pip install cryptography
python3 verify_all.py --full        # runs this bundle's own verifier in a temporary copy
```

`verify_all.py` imports no CAIN code. The bundle's report and preregistration are inside `bundle/e264-larger-grammar-2026-11-25/`.

## Contents

- `E264_ACCEPTANCE_REGISTRY.json`
- `E264_EXTERNAL_REVIEW_STATUS.json`
- `E264_FINAL_REPORT.md`
- `E264_LIMITATIONS.md`
- `E264_MANIFEST.json`
- `E264_NEXT_RESEARCH_PLAN.md`
- `E264_OMEGA_SEAL.json`
- `E264_PREREGISTRATION.json`
- `E264_PREREGISTRATION_FREEZE.json`
- `E264_PUBLIC_SUMMARY.md`
- `E264_RUN_REPORT.json`
- `E264_SALT_REVEALED.json`
- `E264_SIGNED_BODY.json`
- `MANIFEST.json`
- `MERKLE_ROOT.txt`
- `PUBLICATION.json`
- `checkpoints/gen0/candidates.json`
- `checkpoints/gen0/chain.json`
- `checkpoints/gen0/scores.json`
- `verify_e264_offline.py`
