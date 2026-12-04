# ANANSE

**A crop disease agent for Ghanaian smallholder farmers.** DCIT 313 group project, University of Ghana, 2026/2027.

A farmer picks **cassava** or **maize** and takes one photo of a leaf. ANANSE checks the photo, runs a small image model, and then does exactly one of three things:

| Action | When | What the farmer sees |
|---|---|---|
| **DIAGNOSE** | The photo is clear and the model is confident enough | The likely disease or pest, safe next steps from a cited source, and "confirm with your extension officer" |
| **RETAKE** | The photo is too blurry, too dark or too bright | What went wrong and a tip for a better photo |
| **REFER** | The photo is fine but the model isn't sure | "We are not sure. Please show this leaf to an extension officer." |

There is no chatbot and no LLM: a trained image model plus explicit, tested rules. Every case is logged with no personal data.

> **Status:** being built. This README is updated as each part lands.

## The agent loop

```
photo + crop  →  quality gate  →  model  →  decide()  →  card  →  log
   (app.py)      (quality.py)   (model.py)  (agent.py)  (cards.py) (logger.py)
```

## Research question

Can a MobileNetV2 fine-tuned on Ghanaian field images reach macro-F1 ≥ 0.85 on 12 cassava and maize classes, and does a confidence threshold chosen on validation data raise the precision of issued diagnoses to ≥ 0.90, with under 2 s per image on a CPU?

## Folders

| Folder | What goes in it |
|---|---|
| `ananse/` | The agent's Python package: quality gate, model wrapper, decision rule, cards, logger |
| `notebooks/` | Kaggle notebooks: 01 data prep, 02 baseline, 03 fine-tuning, 04 calibration and threshold, 05 evaluation |
| `data/` | `splits.csv` (which image is train, validation or test) and `LICENCE.txt`. **No images**: they stay on Kaggle |
| `models/` | The final TFLite model (small enough to commit) |
| `results/` | Tables, metrics and figures produced by the notebooks |
| `tests/` | pytest tests |
| `docs/` | The report, the datasheet, the system card, the milestone documents |
| `logs/` | `cases.csv`, written by the running app (not committed) |
| `slides/` | The presentation |
| `config.json` | Every number the code uses: cut-offs, the threshold, the class names, seed 42 |

## Set up

You need Python 3.11.

```bash
git clone https://github.com/DCIT313-AI-ANANSE/ananse.git
cd ananse
py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1          # macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
```

If PowerShell blocks `Activate.ps1`, run once: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

Run the tests with `pytest` and the app with `python app.py` (then open http://127.0.0.1:7860).

Training runs on Kaggle (free GPU). The notebooks read the images from the team's Kaggle dataset and the split from `data/splits.csv`.

## Who builds what

| Member | Student ID | Role | Builds |
|---|---|---|---|
| Joseph Amuasi | 22398083 | Team lead | Repo set-up, `config.json`, `decide()` and the crop mask, the case logger, integration, M3/M4, the report |
| Roland Yeboah Tenkorang | 22307097 | ML & backend lead | Baseline, fine-tuning, calibration, threshold, TFLite export (notebooks 02–04, `ananse/model.py`) |
| Gladys Anobea Antwi | 22376230 | Data & research lead | Data prep and the split (notebook 01), the datasheet, `guidance.json` with sources, related work, error analysis |
| Wendy Afi Adeti | 22392509 | UI/UX & frontend | `app.py`, the result cards, deployment and phone testing, slides, the demo video |
| Sadiq Moro Ayariga | 22273207 | Testing | `ananse/quality.py`, the test plan and tests, the final evaluation, the field check |

Progress is tracked on the team hub: https://ananse-team-hub.onrender.com

## Team rules

- **One branch per task, one pull request per change.** Never push straight to `main`.
- **Sadiq reviews every PR; a teammate merges it.** Never merge your own PR.
- **Make your own commits** from your own GitHub account. AI help is allowed but goes in `ai_use_log.md`.
- **Numbers live in `config.json`**, never in code. Seed 42 everywhere.
- **The test set is sacred.** Once `data/splits.csv` is frozen, nobody changes it. Train and tune on train and validation only. The model is frozen as `model-v1.0` by 27 December, and only then is the test set used, once.
- **Safe advice only.** Every guidance card cites its source. No pesticide names or doses. Every diagnosis says to confirm with an extension officer.
- **No personal data.** No photos of people, no names, phone numbers or locations in the logs.

## Data

Images come from the CCMT dataset (crop pests and diseases from Ghana), cassava and maize classes only. Source, licence and citation: `data/LICENCE.txt`.
