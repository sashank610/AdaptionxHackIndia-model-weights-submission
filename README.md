# Scientific Claim Verification — Team Caribou

Submission for the **HackIndia × Adaption AutoScientist Challenge — Part 2 (Science Track)**.

A full fine-tune of **Llama 3.3 70B Instruct** (via Adaption AutoScientist) that classifies scientific
and health claims as `supported`, `refuted`, or `not_enough_evidence`.

## Results
- **Task win rate:** base 11 → **adapted 89%**
- **General capability:** base 25 → 76% (preserved)
- **Dataset quality:** Grade **E → B** (adaptive score 8.8, 33rd percentile, 340% improvement)

## Live site
The results page is `index.html`, hosted via GitHub Pages.
Add result screenshots to `images/` (see `images/README.md`).

## Links
- Dataset (HuggingFace): https://huggingface.co/datasets/Sashank1006/adaption-claim-verification-labels
- Dataset (Kaggle): https://www.kaggle.com/datasets/sashank610/adaption-claim-verification-labels
- Model: Full fine-tune hosted on Adaption AutoScientist (run `7133500c`)

## License
Dataset & model released under **CC BY-NC 4.0** (non-commercial) — SciFact & HealthVer source data are CC BY-NC.
