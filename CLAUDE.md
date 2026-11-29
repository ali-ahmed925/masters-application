# Masters applications: master handoff (read this first)

Last updated: 29 Nov 2026. Written so that a new Claude session (on a new laptop) can resume all of Syed Ali Ahmed's scholarship work without the old conversation. Everything below is a summary; the detail lives in the files it points to.

## 0. How to resume
1. Clone this repo (`git clone git@github.com:ali-ahmed925/masters-application.git ~/masters`, private) to `~/masters` (the path matters for session resume, see §10).
2. Read this file, then `ipcvai_letter/CLAUDE.md` (full fact bank and IPCVai knowledge), then `ipcvai_letter/STATUS.md` and `paris_saclay/STATUS.md`.
3. Restore memory and sessions from `_claude_backup/` (see §10).

## 1. The applicant (keep private)
- **Syed Ali Ahmed** (passport: surname AHMED, given names SYED ALI), Pakistani, Karachi. Born after 31 Mar 1997.
- BS Artificial Intelligence, FAST-NUCES Karachi, 2022 to Jun 2026. CGPA 3.65/4, cum laude, ranked 8th of 101, gold and bronze medals, Dean's List x5. IELTS Academic 8.5.
- Maths: Calculus A-, Diff Eq A, Linear Algebra B+, Prob and Stats B+. No dedicated image/signal processing course.
- Work: Bytecorp (Associate AI Engineer, Aug 2025 to Nov 2026, multi-camera tracking); Wavetec (AI Engineer from Aug 2026, forecasting, not vision).
- Research: ECCV 2026 U&ME workshop paper (first author, accepted; machine unlearning, DomainNet tigers); CGCL paper (first author, under review IEEE OJCS, text); SPADE final-year project (MVTec AD, 0.967 vs 0.915 image AUROC, pixel 0.952, 16x16 heatmap); VAD survey with Dr Zaigham Zaheer (300+ papers, in preparation); 3D project Oct 2026 (training-free DINOv2 + frozen VGGT on MAD-Sim, no gain, missing parts hardest; code in ~/stereo-ad on the old laptop); text2filter (PyPI, spatial and frequency-domain filters).
- **Dr Zaheer is no longer at MBZUAI** (write "then at MBZUAI").
- Finances are tight; he cannot afford application fees. NEVER put finances in a letter. Never mention citizenship or settling in France. Personal email for applications: sayyidaliahmed2@gmail.com. Never send his work email to any outside service.

## 2. How Ali wants to work (style rules)
- British spelling. Human and personal but technical. Irregular sentence lengths.
- No em dashes, no colons in letter bodies, no lists of three, no "X, not Y" endings, no AI vocabulary (delve, pivotal, foster, journey, leverage, explore, pursue, investigating, alongside, arbitrary, pair projects...). He spots AI-sounding lines fast.
- Accuracy over impressiveness; never invent details. Give exact replacement text. Show the full letter when asked.
- Letters need light, true personality touches (see ADVICE_Personality_Admissions_Reader.md).
- **Do not regenerate PDFs on every edit.** Edit the .md; produce a PDF only when he says "lock it".
- He pastes ChatGPT/Gemini feedback: judge it on merit, say what to accept and what not.
- He wants his own lines respected. Do not re-suggest removing lines he has decided to keep.

## 3. Status of every application (as of 29 Nov 2026)
| Programme | Deadline | Status |
|---|---|---|
| **Paris-Saclay Eiffel, M1 AI** | 26 Nov 2026 (internal) | **SUBMITTED 26 Nov** (contact form to Nona Naderi + email with documents to ai.master-informatique@universite-paris-saclay.fr, cc international.scholarship@). Coordinator results by 7 Dec 2026. Follow-up email draft in paris_saclay/STATUS.md (send 2 to 3 Dec if no reply). Campus France results week of 12 Apr 2027. Regular admission via Inception from Feb 2027 regardless. |
| **IPCVai (Erasmus Mundus)** | 2 Feb 2027, noon Paris, via eMundus | **Letter LOCKED v8 (998 words)**: final_documents/Syed_Ali_Ahmed_Motivation_Letter.pdf. Sent / being sent for review to Talal, Arathy, Hager. CV still needs fixes (§6). |
| MBZUAI MSc Computer Vision | 15 Dec 2026, 5 pm GST | Undecided. Hard screening exam (maths, Python) after submission; Zaheer left MBZUAI. Asked Khadeeja Khan (friend of Hassan) about the test. |
| KAUST MS | 3 Jan 2027 | To do. No screening test, GRE optional, interview. 3 referees, ~750-word SoP. Email 1-2 CV faculty (e.g. Peter Wonka for 3D; verify still there). |
| CoDaS (EM) | 5 Jan 2027 | Optional |
| DEAI (EM) | 11 Jan 2027 12:00 GMT | To do |
| EDISS (EM) | 12 Jan 2027 | To do (HEC attestation question) |
| IMAGING (EM) | 12 Jan 2027 15:00 UTC+2 | To do |
| IMLEX (EM) | 13 Jan 2027 | To do |
| EMILDAI 17 Jan, AISS 2 Feb, MULTICOM 12 Feb | | Lower fit |
| KAIST | 7 Jan to 5 Feb 2027 | Apply first; professor contact optional but helps stipend |
| Türkiye Bursları | ~10 Jan to 20 Feb 2027 (estimated) | Apply. Watch GRE requirements of chosen programmes. 1-year Turkish course. |
| MEXT Japan | Embassy track ~Apr-May 2027 for 2028 | Backup |
| Swedish Institute SISGP | | **Pakistan NOT eligible** for 2027 |
| EMAI | | No EM scholarships for 2027-29 (removed) |
Full database and roadmap: reports/Part1..Part5, reports/Scholarship_Database_2027_OFFLINE.html, research_notes/.

## 4. IPCVai letter: key decisions
- Locked versions: ipcvai_letter/drafts/LETTER_LOCKED_*.md (v8 = 2026-11-29 = LETTER_current.md). Older PDFs hidden in final_documents/.
- Structure: heatmap hook; Mahalanobis + FFT (0.967); Bytecorp frame rate (spatial vs temporal sampling); unlearning tigers; 3D VGGT missing parts; research direction (3D-aware teacher distilled into single-image student); P7 Ali's own "miss research / full attention / why IPCVai appeals / Benedek, Madrid VMMC, Bordeaux Advanced Topics, thesis"; P8 borrowed laptop + "For many students... Mine has already begun" (KEEP, Ali insists); P9 Madrid/Real Madrid, "take multi-view knowledge distillation into a PhD in 3D vision", stay in European research, connect FAST students "as my supervisor once connected me with Dr Zaheer", heatmap close.
- No header (add only if more reviewers ask). 5 AI reviews in llm_notes.txt (all would shortlist, 8.0 to 8.8).
- Advice from people and what was applied: ipcvai_letter/ADVICE_TRACKER.md (+ ADVICE_*.md files).
- Interview prep: no ablation for 0.967; "coarse" vs pixel AUROC 0.952 (AUPRO stricter); how cross-domain forgetting was measured; FiT3D vs his idea; Benedek's MVPCC-Net (Ibrahim & Benedek, Image and Vision Computing 2023; multi-view 2D inpainting to complete point clouds); Bytecorp/Wavetec overlap.

## 5. Outreach (people)
| Person | Role | Status |
|---|---|---|
| Anam Shahzad | IPCVai scholar | Reviewed v4 letter + CV (24 Nov). Send v8 for a final read. |
| Syed Talal Wasim | IPCV scholar | General advice; v8 being sent for review |
| Hager Ibrahim | IPCVai graduate | Agreed to review CV + letter |
| Arathy Jeevan | EM scholar | Agreed to review CV (+ letter) |
| Julián Salazar Vidal | EM scholar | General advice; asked to see letter |
| Alaa Yasser | IPCV scholar 2024-26 | Shared her CV + letter privately (in this folder; do not share further) |
| Zhanbota, Sanjay, Izel | | Awaiting replies |
| Khadeeja Khan | MBZUAI admit, TU Dortmund | Asked about MBZUAI screening test |

## 6. CV (Europass) pending fixes
1. Add "(accepted)" to the ECCV entry.
2. Bytecorp: "(alongside Wavetec from 08/2026)".
3. Add the 3D project (DINOv2 + VGGT on MAD-Sim).
4. Coursework: "Computer Vision (A+: Hough, SIFT, feature matching, camera model, epipolar geometry)", add Differential Equations (A), Calculus (A-).
5. SPADE bullet: "per-patch 2D-FFT radial band-energy descriptors". Skills: Signal Processing, Multi-view Geometry. Optional 2-line About me.
6. Survey entry: "Dr Zaheer (then at MBZUAI)".
(Comparison with Alaa's CV: hers wins on visible classical image processing; make his visible.)

## 7. Referees
Syed Bilal Ahsan (FAST, FYP supervisor, ECCV co-author), Dr Muhammad Zaigham Zaheer (survey, ECCV; left MBZUAI), Dr Muhammad Rafi (FAST, CGCL; was waiting for the letter). Guides in reports/Referee_Guide_*.md and the PDFs in this folder.

## 8. File map
- `CLAUDE.md` (this file)
- `application_documents/` passport, CNIC, CV, degree (+attested), transcript (+attested), ranking certificate, IELTS, professional project
- `final_documents/` final CV + IPCVai letter PDF/DOCX (older versions hidden)
- `ipcvai_letter/` IPCVai knowledge base (CLAUDE.md), STATUS.md, ADVICE files, drafts/ (all versions), LLM review prompt
- `paris_saclay/` Eiffel professional project (md/pdf), STATUS, fact check, TO_SEND/
- `reports/` scholarship database Parts 1-5, blueprint, referee guides (md + offline html)
- `research_notes/` raw research per region
- `llm_notes.txt` 5 AI reviews of the IPCVai letter
- `ADVICE_Personality_Admissions_Reader.md`, `sop_guide*.txt`, `lor.txt` Ali's notes
- `_claude_backup/` Claude Code sessions + memory (see §10)

## 9. Online artifacts (claude.ai, Ali's account)
- IPCVai Reference Pack: https://claude.ai/artifact/4TYpkuyJzWbTyZyax673eG
- Rafi Reference Guide: https://claude.ai/artifact/SQxk3LXU3YypQka2v8vTrZ
- Bilal Ahsan Reference Guide: https://claude.ai/artifact/9wN7QWG1ANeydX5NJwEyhg
- Zaheer Reference Guide: https://claude.ai/artifact/XCyjKtVfWkh4PghWorkA7e
- Dr Rafi Referee Pack: https://claude.ai/artifact/M4Qud9w6fKh9LnVqNfeEZM
- Professor database Claude Doc: artifact 123844ab-4790-4309-ad87-d07e1b0e8d7e
- Offline copies of the HTML pages are in reports/*_OFFLINE.html.

## 10. Claude Code sessions and memory backup
- Claude Code stores sessions in `~/.claude/projects/<path with / replaced by ->/<session-id>.jsonl`, plus a folder of subagent and tool-result files, and memory in `.../memory/`.
- Backed up here:
  - `_claude_backup/projects/-home-owais-masters/` main session (ed7bab47-...) + subfolder + `memory/`
  - `_claude_backup/projects/-home-owais-masters-ipcvai-letter/` the IPCVai writing session
- To restore on a new machine (same username `owais`, repo at `~/masters`): copy `_claude_backup/projects/*` into `~/.claude/projects/`, then run `claude --resume` inside `~/masters`. If the username or path differs, rename the folder to match the new path (e.g. `/home/ali/masters` becomes `-home-ali-masters`). Even without resume, this CLAUDE.md and the memory files carry the context.
