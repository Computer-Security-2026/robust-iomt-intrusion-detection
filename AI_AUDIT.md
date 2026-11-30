# AI_AUDIT Team AI Verification Log

**Course:** TBD - the supplied AI audit template says "CS 4379H Cryptography," while the supplied group-project brief says "CS 4371 Computer System Security." Confirm the correct label with the instructor.

**Team name / number:** Robust IoMT Intrusion Detection, Team 1

**Paper:** *Securing Healthcare with Deep Learning: A CNN-Based Model for Medical IoT Threat Detection*

**AI assistant(s) used:** OpenAI Codex (GPT-5)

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
| 1 | 2026-09-29 | Student Researcher | Proposed studying the robustness of the paper's CNN-based IoMT detector when network-flow features are missing or corrupted. | OK | Partially | The idea directly retains the paper's IoMT intrusion-detection task, dataset, and CNN baseline. Experimental feasibility still requires a successful baseline run. | Person 4 - name TBD |
| 2 | 2026-09-29 | Reproducibility Checker | Proposed reproducing binary classification, applying controlled feature corruption, and testing imputation or noise-augmented training. | OK | Partially | The original repository documents a binary configuration and a training command. The corruption and mitigation stages are proposed extensions and remain unverified until implemented. | Person 4 - name TBD |
| 3 | 2026-09-29 | Reproducibility Checker | Claimed that the original repository supports binary, 6-class, and 19-class configurations. | OK | Yes | Checked the original repository README, which documents `python main.py --class_config 2`, `6`, or `19`. | Person 4 - name TBD |
| 4 | 2026-09-29 | Reviewer | Produced the root-level Markdown audit structure and category definitions used in this file. | OK | Yes | Compared it field by field with the instructor-provided `AI_AUDIT_Template_Fall2026.docx`. | Person 4 - name TBD |
| 5 | 2026-09-29 | Reviewer | AI claimed Table 1 reports 0.99 CNN accuracy for binary, 6-class, and 19-class tasks. | OK | Yes | Checked Table 1 of the paper; all three CNN accuracy entries are 0.99. | Sapnil Basnet |
| 6 | 2026-09-29 | Reviewer | AI claimed the CNN has two 1D convolutional layers with 32 and 64 filters. | OK | Yes | Checked Section IV-A, which specifies both layers and filter counts. | Sapnil Basnet |
| 7 | 2026-09-29 | Reviewer | AI claimed the detector was deployed in a hospital and tested on live patient-monitoring traffic.| MR | Yes- found incorrect | Sections III and V describe dataset evaluation; Section VI discusses deployment challenges. No live hospital deployment is reported. | Sapnil Basnet |
| 8 | 2026-11-14 | Reproducibility Checker | Claude gave the commands to clone the team repo, create a data-loader branch, and commit and push my files. | OK | Yes | Ran each command; git status showed the expected files, and the commit appeared on GitHub under the data-loader branch. | Joseph Andrews |
| 9 | 2026-11-14 | Reproducibility Checker | Claude said adding !data/sample/ to .gitignore would commit the sample data while keeping the full dataset out of the repo. | OK | Yes | git status listed data/sample/ but not data/train or data/test; the GitHub commit showed only the 6 sample CSVs (about 818 KB). | Joseph Andrews |
| 10 | 2026-11-15 | Reproducibility Checker | Claude said GitHub no longer accepts account passwords for git push and that a personal access token is needed instead. | OK | Yes | Created a token with repo scope; git push then succeeded. | Joseph Andrews |
| 11 | 2026-11-15 | Reproducibility Checker | Claude diagnosed why my edited data/README.md was missing from the commit: the edited file was saved in Downloads, not in the repo. | OK | Yes | git status said nothing to commit and head showed the old README; after moving the file in and committing again, the GitHub diff showed my version. | Joseph Andrews |
| 12 | 2026-11-15 | Reproducibility Checker | Claude gave the steps to open a pull request from data-loader into main and request a reviewer. | OK | Yes | Pull request #1 opened with no conflicts with the base branch. | Joseph Andrews |

## End-of-semester summary

Complete this section before the final demonstration.

- **Total AI outputs logged:** TBD
- **Verified correct:** TBD
- **Failed verification:** TBD
- **Failure 1:** TBD
- **Failure 2:** TBD
- **Verification habit that saved the most time:** TBD
