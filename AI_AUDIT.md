# AI_AUDIT Team AI Verification Log

**Course:**  "CS 4371 Computer System Security."

**Team name / number:** Robust IoMT Intrusion Detection; Team 1


**Paper:** *Securing Healthcare with Deep Learning: A CNN-Based Model for Medical IoT Threat Detection*

**AI assistant(s) used:** OpenAI Codex (GPT-5), Claude Opus 5.5

## How to use this log

AI use in this project is required. Every AI output the team relies on - including a repeated claim, included citation, committed code, or adopted idea - must appear as one row, whether or not it proved correct. Throwaway drafts and outputs that are discarded without use do not need to be logged.

Keep one log in the repository root and update it as the work progresses. The commit history should show the log growing over the semester. Do not reconstruct it only at the end.

## Categories

| Code | Category |
| --- | --- |
| FC | Fabricated citation: a paper, author, or venue does not exist or does not support the claim |
| NA | Nonexistent API or function: a library, method, flag, or parameter does not exist |
| MR | Misstated result: the source exists, but the number, finding, or claim is wrong |
| CW | Code runs but is wrong: it executes without an error but produces an incorrect result |
| OC | Overclaim: a statement that is true in a narrow case is presented as generally true |
| OK | Verified correct: the output survived verification |

## Log

Allowed roles: Reviewer, Archaeologist, Student Researcher, Reproducibility Checker, and Quanta Correspondent. Add rows as needed.

| # | Date | Role | What the AI claimed or produced | Category | Verified? | How it was checked | Team member |
| ---: | --- | --- | --- | :---: | :---: | --- | --- |
| 1 | 2026-09-29 | Student Researcher | Proposed studying the robustness of the paper's CNN-based IoMT detector when network-flow features are missing or corrupted. | OK | Partially | The idea directly retains the paper's IoMT intrusion-detection task, dataset, and CNN baseline. Experimental feasibility still requires a successful baseline run. | Andres Rosso |
| 2 | 2026-09-29 | Reproducibility Checker | Proposed reproducing binary classification, applying controlled feature corruption, and testing imputation or noise-augmented training. | OK | Partially | The original repository documents a binary configuration and a training command. The corruption and mitigation stages are proposed extensions and remain unverified until implemented. | Andres Rosso |
| 3 | 2026-09-29 | Reproducibility Checker | Claimed that the original repository supports binary, 6-class, and 19-class configurations. | OK | Yes | Checked the original repository README, which documents `python main.py --class_config 2`, `6`, or `19`. | Danah Alqahtani  |
| 4 | 2026-09-29 | Reviewer | Produced the root-level Markdown audit structure and category definitions used in this file. | OK | Yes | Compared it field by field with the instructor-provided `AI_AUDIT_Template_Fall2026.docx`. | Danah Alqahtani  |
| 5 | 2026-09-29 | Reviewer | AI claimed Table 1 reports 0.99 CNN accuracy for binary, 6-class, and 19-class tasks. | OK | Yes | Checked Table 1 of the paper; all three CNN accuracy entries are 0.99. | Sapnil Basnet |
| 6 | 2026-09-29 | Reviewer | AI claimed the CNN has two 1D convolutional layers with 32 and 64 filters. | OK | Yes | Checked Section IV-A, which specifies both layers and filter counts. | Sapnil Basnet |
| 7 | 2026-09-29 | Reviewer | AI claimed the detector was deployed in a hospital and tested on live patient-monitoring traffic.| MR | Yes- found incorrect | Sections III and V describe dataset evaluation; Section VI discusses deployment challenges. No live hospital deployment is reported. | Sapnil Basnet |
| 8 | 2026-11-14 | Reproducibility Checker | Claude generated src/data_loader.py (loads CSVs, labels from file name, cleans and scales using training data only, holdout option). | OK | Yes | Ran it on the real data: 45 features, 0 bad values left, and the holdout run removed ARP_Spoofing from training but kept it in test. Read every step and its comment. | Joseph Andrews |
| 9 | 2026-11-14 | Reproducibility Checker | Claude generated tests/test_data_loader.py (6 tests using fake CSV files). | OK | Yes | Ran python -m pytest tests/ -v and all 6 passed. Read each test to confirm it checks what its name says. | Joseph Andrews |
| 10 | 2026-11-14 | Reproducibility Checker | Claude gave the CICIoMT2024 CSV file names and folder (WiFi_and_MQTT/attacks/CSV/train and test). | OK | Yes | Matched against the folder listing on the official dataset server before downloading. | Joseph Andrews |
| 11 | 2026-11-15 | Reproducibility Checker | Codex generated a placeholder data/README.md (a to-do list, not real documentation). | OK | Yes | Replaced it with real details: download source, date, files, checksums, labels, cleaning, and split. Checksums were made with shasum on the downloaded files. | Joseph Andrews |
| 12 | 2026-11-19 | Reproducibility Checker | Produced an Isolation Forest component that trains on benign-only traffic features, converts predictions to 0 for normal and 1 for suspicious, reverses the decision score so higher values mean more anomalous traffic, and adds automated tests. | OK | Yes | Ran the component on the sample CICIoMT2024 data; it produced 5,744 predictions for 5,744 test rows, and all 9 automated tests passed. | Danah Alqahtani |
| 13 | 2026-11-29 | Reproducibility Checker | Codex pointed out that the CNN’s 93.09% accuracy hid a weakness on ARP spoofing. | OK | Yes | Compared both models’ predictions with the original attack labels on the same test split. The CNN missed 351 of 1,744 ARP spoofing records, and Isolation Forest missed 346. Both missed about one in five ARP spoofing records even though the CNN scored higher overall. | Sapnil Basnet |
| 14 | 2026-11-29 | Reproducibility Checker | AI wrote the `evaluation.py` module to calculate Precision, Recall, F1, and False Negative Rate using `scikit-learn` and generate confusion matrices with `matplotlib`. | OK | Yes | Ran a manual test using a 4-row dummy array; confirmed the math matched the expected False Negative Rate of 0.5. | Karen Nyadu |
| 15 | 2026-11-29 | Reproducibility Checker | AI diagnosed a `ModuleNotFoundError` for `matplotlib` and `tensorflow` in Codespaces and provided the `pip install` commands. | OK | Yes | Ran `pip install matplotlib tensorflow` and the model scripts executed without import errors. | Karen Nyadu |
| 16 | 2026-11-29 | Reproducibility Checker | AI helped resolve a Git merge conflict in `requirements.txt` on a mobile device by instructing to "Accept both changes" so neither the new models nor the evaluation tools were lost. | OK | Yes | Git commit history shows the conflict was resolved and merged into the `dev` branch successfully. | Karen Nyadu |
| 17 | 2026-11-30 | Archaeologist | AI identified Dadkhah et al. (2024) as the foundational dataset paper and Doménech et al. (2025) as a follow-up to Mohamadi et al.’s CNN study. | OK | Yes | Checked the papers directly. Mohamadi et al. cite Dadkhah et al. as reference [15] and use their CICIoMT2024 dataset. Doménech et al. cite Mohamadi et al. as reference [40], discuss their CNN results and metric weighting, and compare general IoT and medical IoT datasets. | Dannah Alqahtani |
| 18 | 2026-11-29 | Quanta Correspondent | AI helped explain why the CNN’s 93.09% overall accuracy could hide a weakness on ARP spoofing. | OK | Yes | Compared predictions with the original test labels. The CNN missed 351 of 1,744 ARP spoofing records, and Isolation Forest missed 346. Both models missed about one in five ARP spoofing records. | Karen Nyadu |


## End-of-semester summary

Complete this section before the final demonstration.

- **Total AI outputs logged:** 18
- **Verified correct:** 15
- **Partially verified:** 2
- **Failed verification:** 1
- **Failure 1:** AI claimed the CNN was deployed in a hospital and tested on live patient-monitoring traffic. We checked the original paper and found that the authors evaluated the model on a dataset and discussed deployment challenges. They reported no live hospital deployment.
- **Failure 2:** No second failure was documented in the audit log.
- **Verification habit that saved the most time:** We checked AI claims against the original paper or actual program output. For example, comparing predictions with the test labels showed that both models missed about one in five ARP spoofing records, a weakness that overall accuracy alone did not show.
