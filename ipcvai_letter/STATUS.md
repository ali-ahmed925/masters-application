# IPCVai Motivation Letter: Status

Last updated: 22 Nov 2026 (P1, P2, P3, P4 locked).

## Paragraph status

| # | Role | Budget | Status |
|---|---|---|---|
| 1 | Hook (heatmap not sharp enough) + SPADE observation + question + programme name | ~130 | **FINAL (Ali), locked.** See drafts/P1.md |
| 2 | Continues from P1: back to the image signal (per-patch 2D-FFT) + honest limit + what it taught | ~150 (actual 176) | **FINAL (Ali), locked 20 Nov.** See drafts/P2.md |
| 3 | Bytecorp: static vs showroom video; occlusion ID fix; 6 streams → 3 fps; limit found only by watching | ~110 (actual 163) | **FINAL, locked 21 Nov.** See drafts/P3.md |
| 4 | ECCV = 'represented': turn + discovery; isolation assumption tested; sketch-only forgetting spreads to all domains; NegGrad control; one concept; DINOv2 control; paper credit; open gap (where in feature space the domains meet; how unlearning reshapes it) | ~185 (actual 237) | **FINAL, locked 22 Nov.** See drafts/P4.md |
| 5 | Why IPCVai: Budapest processing + Bordeaux acquisition/reconstruction (mandatory: P1 promises 'acquired'); XAI; multi-camera clause. Uses 'IPCVai' only; must not restate P1's question | ~190 | Not started; needs Ali to read one faculty paper first |
| 6 | Mobility (optional, merged into P7 by default) | 0–40 | — |
| 7 | The researcher he wants to become + echo of P1 ('heatmap not sharp enough' / 'before a model ever analyses it') | ~120 | Needs answer: PhD / industry / Pakistan |

**Running total (22 Nov):** P1 126 + P2 176 + P3 163 + P4 v1 206 = ~671. Remaining ~329 for P5 (~150, +~30 if the 3D project opens it) and P7 (~120, now also carries the privacy/look-alike thesis direction). Older line: ~305 (P1 + P2 final) / target ~930 (hard limit 1,000). Remaining for P3, P4, P5, P7 + closing: about 625 (plan 130 + 170 + 175 + 120 = 595).

## Decisions made
- The spine is "Downstream of the pixel", framed as growth (blueprint v2).
- P1 uses the **hybrid opening**: one plain identity/application sentence, then the observation. There is no "why I chose AI" story unless Ali supplies a genuine one.
- Programme is named in full once in P1 ("Erasmus Mundus Joint Master in AI for Image Processing and Computer Vision (IPCVai)"), then "IPCVai" throughout. Never "IPCV" (that is the predecessor programme). Fallback if words get tight: "I am applying to IPCVai."
- P1 opener is SPADE (confirmed by Ali as a genuine moment), not the tiger result.
- Spelling: British suggested ("programme"); awaiting Ali's confirmation.
- Ali writes each paragraph himself first. Claude gives scaffolds (moves, questions, rules), **never sample sentences**, then refines his drafts minimally.

## Scaffold already given for P1 (do not convert it into prose for him)
- **Start (1 sentence):** degree, university and year, and that he is applying to IPCVai. Plain, no self-praise, no quote, no "always passionate".
- **Middle (2–3 sentences):** one concrete SPADE case (e.g. the squeezed capsule). What the system could *say* about the defect vs how precisely it could *show* where it was. Why they differ, in one clause (description from the language side; location from the backbone's 16×16 grid). Present it as an observation from his own results, not a dramatic discovery. At most one technical term per sentence; no numbers except the grid; no BLIP-2, Q-Former, HPA or AUROC.
- **End (1–2 sentences):** the general idea it pointed to (what a model can tell you about an image depends on how the image reaches it), and that this question led him toward image processing and computer vision. Link lightly to IPCVai without praising it. End on the question, not an achievement.
- **Checks:**
  - only he could have written it;
  - concrete enough to picture;
  - no CV facts;
  - no em dashes or AI words;
  - 130 words or fewer;
  - he can explain every term.
- He was told: if the tiger cross-domain result feels like the more genuine starting point, follow that and say so.

## Open questions for Ali
1. ~~Which felt like a real moment?~~ **Answered 19 Nov 2026:** the SPADE heatmap. Ali confirmed it made him think about how the image reaches the model. P1 keeps the SPADE opener; tiger stays in P4.
2. His actual role in GeoVista/Hydra3D.
3. After IPCVai: PhD / industry R&D / open? Return to Pakistan?
4. Any genuine origin moment (CV course concept, assignment, reason for choosing AI)?
5. Lower priority:
   - text2filter: why and when?
   - Bytecorp: what did he own?
   - ECCV spillover: unexpected, or the question from the start?
   - Will he read a Benois-Pineau paper?

## Structural notes for the architecture session
(Record here any change to paragraph order, role, budget or evidence placement that the writing reveals. Ali carries these back to the session at /home/owais/masters.)

- none yet (P1 consequences are recorded by the architecture session below)

## Notes from the architecture session
- **19 Nov 2026:** P1 (v7 text) approved structurally. For P2: do not reintroduce SPADE; open with the survey origin; give SPADE's design decisions about 80–100 words; finish the "why this field" answer. Ask Ali whether the 2D-FFT stream was added after the coarse-heatmap observation, because that decides P2's link. P7 should echo "coarse blocks" or "how an image reaches a model". See blueprint section "v2.1 notes after P1".
- **19 Nov 2026, P2 redesigned (blueprint v2.2).** Ali confirmed the FFT stream was added after he noticed the coarse heatmaps. P2 now continues from P1's question; there is no flashback. The survey is one clause, the honest per-patch limit is stated, and at most one result is credited to the whole system. Give Ali a scaffold (moves and questions, not sentences) from blueprint v2.2 when he starts P2.
- **19 Nov 2026, ARCHITECTURE DECISION (blueprint v2.3):** P1 now uses the **pure hook (option B)**, chosen by Ali after comparing the views of GPT, this session and the architecture session. The "hybrid opening" decision above is superseded.
  - **Fixes adopted from the writing session's critique:**
    - no repeated contrast;
    - "represented", not "decided" or "reached";
    - no "what is lost";
    - light link to IPCVai, not "is why I am applying";
    - add "Karachi";
    - no "I built" (team of three).
  - **Merged option given to Ali** (his to rewrite; polish here in his voice):
    > My final-year project could describe an industrial defect in a full sentence, yet it could only point to that defect in coarse blocks. The project, part of my BS in Artificial Intelligence at FAST-NUCES, Karachi, connected vision and language to detect, localise and explain anomalies. The coarseness came from the vision encoder, which divides every image into a 16×16 grid of patches, so no anomaly score could be finer than a single patch. The limit was set before any scoring began, by how the image was represented. That observation shifted my attention from the model to the image it receives, and it is the thread I want to follow in the Erasmus Mundus Joint Master in AI for Image Processing and Computer Vision (IPCVai).
- **19 Nov 2026, P1 LOCKED (blueprint v2.4).** Ali's final text is in drafts/P1.md. The full programme name is in P1; P5 uses "IPCVai" only and must answer P1's question concretely without restating it. The Bordeaux acquisition/reconstruction connection is now mandatory in P5. New budgets: P2 150, P3 110, P4 170, P5 190, P7 120. Terminology: never "low-level/high-level" for SPADE; the issue is spatial resolution. Ali was told to stop collecting further AI opinions on P1. Next: scaffold P2 (moves and questions, not sentences).
- **19 Nov 2026 (blueprint v2.5): CV course added.** Classical CV content: Hough, SIFT/matching, the camera model (3D → camera → image plane), the fundamental matrix, epipolar constraints. Use it in **P3** as a contrast: the course's geometric multi-view constraints vs Bytecorp's appearance-based cross-camera re-ID (pending Ali's answer on whether Bytecorp used any geometry or calibration). One concept only, not a topic list; a one-clause callback in P5. Budgets: P3 ~130, P5 ~175. ECCV stays the P4 climax with the full credit line; Dr Zaheer appears as a clause in P2 and as co-author in P4.
- **19 Nov 2026: the CURRENT FLOW is consolidated in blueprint section "v2.6: CURRENT FLOW".** Use it as the authority for P2–P7 moves and budgets (P2 150, P3 130, P4 170, P5 175, P7 120; mobility as a clause).
- **19 Nov 2026: PROTOTYPE full letter written by the architecture session at Ali's request** (drafts/PROTOTYPE_full_letter_by_Claude.md, 986 words incl. salutation). It is a 3D model of the structure so he can judge the story; it is NOT Ali's text. Ali still writes P2–P7 in his own words. Assumptions in it to verify: Bytecorp used no camera geometry; "doctoral research" as the next stage; "remote collaboration through drafts, deadlines and online meetings"; no faculty paper cited; Hydra3D and text2filter omitted.
- **20 Nov 2026: P1 FINAL v2.** Ali removed "acquired" (the question is now "how it is processed and then represented"). **P5 consequence:** Bordeaux Acquisition and Reconstruction is no longer mandatory. It is still recommended, framed as the programme going one step further back than his own question (how an image is formed). P2 (FFT = processed) and P4 (ECCV = represented) now map onto P1's two verbs. Update the prototype's P1 accordingly if it is reused.
- **20 Nov 2026: P2 v1 saved** (drafts/P2.md, about 155 words, Ali's draft with fact fixes). **P3 must OPEN with the contrast:** MVTec images are controlled (centred object, steady light, still camera), while Bytecorp's are not (several cameras, viewpoints, limited frame rate). The prototype's "Benchmark images are kind" line is superseded by this.
- **20 Nov 2026: P2 LOCKED** (176 words, 26 over budget; absorb in P3/P5). P2 delivers P1's 'processed'; P4 (ECCV) must deliver 'represented'. Next: P3, which opens with the contrast between controlled MVTec images and real cameras. Still waiting on Ali's answer about Bytecorp geometry vs appearance-only matching.
- **20 Nov 2026: Bytecorp facts corrected.** Cross-camera identity association was appearance-only (re-ID embeddings, no geometry). The 3→6 stream / 3 fps study was the lead's requirement. It used ONE camera video at one angle, duplicated into 6 parallel streams as a load test; Ali studied the throughput–accuracy trade-off. The prototype's "re-identified the same person when they appeared in another view" is NOT supported by the stress test, so do not imply multi-view footage in P3. Recommended P3 angle: **temporal sampling** (3 fps = coarse in time, mirroring P1's 16×16 grid = coarse in space; both are fixed before the model sees anything). The epipolar/appearance-only contrast moves to a P5 clause beside Madrid's Vision for Multiple or Moving Cameras, but only if the cross-camera re-ID ran on genuinely separate cameras. Pending from Ali: (a) what visibly degraded at 3 fps; (b) how "maintaining performance" was measured; (c) did cross-camera re-ID ever run on real separate cameras?
- **20 Nov 2026: cross-camera re-ID never ran on separate cameras, so the epipolar/appearance-only contrast is DROPPED from the letter.** The CV course also covered NeRF and Gaussian splatting (new), besides Hough, SIFT, HOG/HOF(?), matching and epipolar constraints. Recommended placement: **P5, about 2 sentences**, mapping at most two course threads onto programme modules (not a topic list). (a) Hand-designed features (SIFT/HOG) vs the learned patch features of P1/P2 → Budapest Basic Image Processing Algorithms. (b) NeRF/splatting = a scene reconstructed from many views → Bordeaux Acquisition and Reconstruction / Madrid Vision for Multiple or Moving Cameras. Do NOT claim the programme teaches NeRF. Pending: which topics Ali implemented hands-on; whether "HOF" means HOG or histogram of optical flow.
- **20 Nov 2026: P3 KEPT (about 115 words, trimmed from 130 to offset P2).** Facts: at 3 fps, frame skipping made people move too far between sampled frames, so the tracker gave the same person NEW IDs. The drop was judged manageable against doubling throughput (3 → 6 streams). It was evaluated by **manual inspection** of ID consistency, with NO metrics: never cite IDF1/MOTA. If asked in the interview, he admits it was visual and names ID switches / IDF1 as what he would measure now. Angle: frame rate = temporal sampling rate, so it is coarse in time as P1's grid is coarse in space; it continues P2's "signal" view. Do not claim aliasing. Do not attribute the 3 fps decision to Ali (it was the lead's target). Do not reuse "coarse blocks" (reserved for the P7 echo). Exit to P4: he could control what reached a model, not know what it kept → ECCV. Scaffold given in the architecture session.
- **21 Nov 2026: P3 lesson and the gap→payoff design.** P3 lesson: in a deployed system, deciding what the model sees (frame rate) is a design decision with a cost, and you must choose what you can afford to lose. Ali could judge that cost only by watching the output after the fact. This differs from P2's lesson (no formal signal-processing grounding). P3 budget is now ~100 words. **Design rule (answers the YouTube "link every experience to IPCVai" advice):** P2–P4 each END on a gap; P5 pays each one off with a specific module. Do not write "this is why I want IPCVai" in every paragraph. Map:
  - P2 gap (signal processing) → PPKE Basic Image Processing Algorithms;
  - P3 gap (video, sampling, limited compute) → UAM Vision for Multiple or Moving Cameras and/or the UBx limited-compute course;
  - P4 gap (what a model keeps; can explanations be trusted) → UBx Explainable AI for Images (+ UAM DL for CV 2).
  P1 already names the programme as the home of the question.
- **21 Nov 2026: Bytecorp facts (final).** The client gave a data dump of car-showroom videos from **three camera angles** and asked for tracking robust to lighting and angle. Deployment would have **six cameras**, so the team duplicated each angle to simulate 6 concurrent streams and ran tracking on all six at once at 3 fps. Occlusion behind display cars caused ID switches; 3 fps frame skipping added more. "Different angles" is TRUE (three angles). Still unconfirmed: Ali's individual part vs the team's ("I worked on" unless confirmed). P3 draft in progress: the opening uses the showroom/occlusion setup, then 3 fps as "our own choice".
- **21 Nov 2026: Bytecorp story expanded (P3 v2 plan, ~110 words).**
  - **Problem A, occlusion ID switches:** fixed mainly by tuning the tracker's YAML hyperparameters (BoT-SORT per the CV; which parameters is to be confirmed).
  - **Problem B, six streams on limited compute:** RT-DETR was tried and was too heavy for six streams. The team stayed with YOLO + tracker and cut each stream to 3 fps. 3 fps is a COMPUTE fix that adds ID risk; it is not an ID fix.
  - **New P3 lesson:** under limited compute, the fixes that worked were around the model (how detections were linked over time; how often frames were sampled), not a bigger model.
  - **Exit:** none of it told him what the model had learned → P4.
  - **Pending:** parameters tuned; whether the tuning also absorbed the 3 fps gaps; his personal role.
- **21 Nov 2026: Fix A confirmed = BoT-SORT `track_buffer`** (Ultralytics docs: "Frames lost tracks are kept alive before removal. Higher value means more tolerance for occlusion"; default 30). It was increased because people reappeared from behind cars within about 3–4 s. Letter wording should be plain, e.g. keeping a lost person's track alive for longer. Do NOT claim appearance-based re-ID matching unless Ali confirms `with_reid: True`. Interview nuance: the buffer is counted in FRAMES, so its real-time length depends on the frame rate.
- **21 Nov 2026: Ali confirms appearance-based re-ID WAS enabled (`with_reid: True`)** alongside the larger `track_buffer`. Fix A in the letter can now say: the tracker matched people by appearance and waited longer before discarding a lost person, so someone reappearing from behind a car kept the same ID. Ali uses "we" for these fixes, so default to "we" unless he confirms individual ownership.
- **21 Nov 2026: P3 v2 reframed** (drafts/P3.md, 140 words). It is now built around a question (how much of a moving scene can be dropped before tracking breaks), not a list of fixes; the ending is an open gap, not a negative. **Mapping to P1's verbs:** P2 + P3 = "processed" (image as signal; video sampled in time); P4 = "represented" (ECCV). P4's opening should make that turn explicit. To confirm: the full-frame-rate comparison.
- **21 Nov 2026: P3→P4 bridge decided.** P3 KEEPS its sampling ending (it plants the video/sampling gap for P5). The bridge to ECCV goes in **P4's first sentence**, turning to P1's second verb. Recommended opener idea: "The other half of my question, how an image is represented inside a model, became my first paper." No extra "none of it told me what the model learned" sentence in P3 (it dilutes the ending and brings back the failure note).
- **21 Nov 2026: P3 LOCKED** (164 words). Running total ~465. Remaining for P4 + P5 + P7 + sign-off: ~465 (P4 ~170 incl. the 2-sentence 'processed → represented' opener; P5 ~160; P7 ~120). Known minor flaw in the locked text: 'made me curious' (P1) and 'made me wonder' (P2); optional fix only.
- **21 Nov 2026: NEW EVIDENCE, padgeo / stereo-ad project** (/home/owais/stereo-ad; report outputs/padgeo_killtest_report.pdf, 11 pp).
  - **What it was:** training-free pose-agnostic AD on MAD-Sim. DINOv2 patch NN vs the same NN restricted to 3D neighbours from frozen VGGT. Pre-fixed "kill test": 3 classes × 3 seeds, RTX 4090.
  - **Result:** NEGATIVE (image AUROC −2.5 ± 0.8, pixel +0.1, AUPRO −1.0).
  - **Diagnosis:**
    - The same surface spot seen from another viewpoint often looks less alike than a different, similar spot.
    - Surface defects cover ~1.3 patches of the 37×37 grid; the top-13 mean dilutes them (max-patch scoring: Burrs 69→79, Stains 75→89, exploratory).
    - Geometry is too coarse for small bumps and blind to stains.
    - Missing parts (55%) score below chance.
  - **Fit:** strong. Multi-view geometry, matching and 3D reconstruction (his CV course: epipolar, NeRF, splatting) → UAM Vision for Multiple or Moving Cameras, Bordeaux Acquisition/Reconstruction. The patch grid limits him again, which echoes P1.
  - **Facts to fix before use:** the git commits (02:44–07:47) and the report are all dated **11 Oct 2026**, so the project took about one day, NOT "Oct–Nov 2026". There are 130 test functions (the summary says "over 160"; that is true only if counting parametrised cases). Unpublished.
  - **Recommended use:**
    - CV: a Projects entry.
    - Letter: 2–3 sentences opening P5, as the reason for the geometry/acquisition courses (net about +30 words).
    - Optional echo in P7.
- **22 Nov 2026: Audit of P1–P3 against Anam Shahzad's advice** (IPCVai scholar; 1 consistent story across CV/letter/LORs; 2 specific long-term goal; 3 name specific modules + partner universities; 4 sem 1 is maths/IP-theory heavy).
  - Letter-side fix proposed: P2 "0.967 on MVTec AD" → CV says "13 MVTec AD categories"; add "13 categories" or confirm. Possible eyebrow: P3 "only used static images" vs P2's video-AD survey (ask Ali when the survey started).
  - CV fixes: CIFAR-100 (two places: result line + "validated on CIFAR-10/100"); "Journal Name" field; Bytecorp "while maintaining detection and re-identification performance" contradicts P3 (new IDs for fast walkers) → reword; date overlap Bytecorp to 01/11/2026 vs Wavetec from 11/08/2026 (confirm). Optional one-line research-interests line matching the letter.
  - P5 module map sharpened: P3 gap (predicting motion between sampled frames) also fits PPKE Multimodal Sensor Fusion and Navigation (Kalman/bootstrap filters, tracking); BoT-SORT already uses a Kalman motion model. Name labs (VPULab, LaBRI) per Anam's tip.
  - P7 long-term goal (PhD/industry/Pakistan) is now the highest-priority open answer.
- **22 Nov 2026: answers.** (1) Ali said 0.967 covers all 15 MVTec categories, BUT the FYP report (Table 2, p.15-16; "A subset of 13 categories is reported in our results") lists 13: Tile and Metal Nut are missing. So P2's "on MVTec AD" overstates; fix to "on 13 MVTec AD categories" (CV is correct). The SPADE paper PDF abstract also says "on MVTec AD" without the subset. (2) Before Bytecorp Ali only read video papers, never built anything with video, so P3 "only used static images" is accurate. (3) Long-term goal for P7: a PhD in Europe, then contributing to the European research ecosystem (giving back what the EU invested). Advice: name a specific PhD direction from the letter's thread; one modest clause for giving back; no "breakthroughs" or "top-tier".
- **22 Nov 2026: P4 LOCKED** (237 words). Ownership confirmed as Ali's: research question, NegGrad run, DINOv2 weighting. Running total ~705 (P1 126 + P2 ~178 + P3 ~165 + P4 237); ~295 left for P5 + P7. 3D project NOT in the IPCVai letter (no budget); CV only, maybe IMAGING. P5 must pay off P4's gap with UBx Explainable AI for Images + UAM DL for CV 2.
  - **Still REQUIRED in P2:** "0.967 on MVTec AD" -> "on 13 MVTec AD categories" (FYP report Table 2). Ali has not yet applied it.
  - **P3 text mismatch:** Ali's pasted letter (22 Nov) has "I had only worked with static images", "At Bytecorp, I worked on", "We reduced these switches"; drafts/P3.md has "used", "There, I worked on", "these ID switches". Recommended: "used" and "these ID switches". RESOLVED 22 Nov: Ali's pasted version is canonical, saved as P3 FINAL v2 (optional polish noted there).
- **22 Nov 2026: lecturers check.** ipcv.eu/lecturers lists 20 names (PPKE 9, UAM 6, UBx 5). Searched all of Ali's papers (ECCV camera-ready, FYP report, SPADE paper, VAD survey draft, GeoVista, CGCL main.tex, portfolio) for every lecturer name: NO citations of any IPCVai lecturer. Best matches: Benois-Pineau (UBx, LaBRI; XAI-evaluation papers arXiv 2212.01222 / 2311.12860; saliency) for the P4 gap; SanMiguel/Carballeira/Martínez (UAM VPULab; GNN cross-camera data association, TCSVT 2023) for Bytecorp; Benedek (PPKE; teaches Basic Image Processing; point clouds, multi-view, 4D surveillance). Plan: name at most one (Benois-Pineau) in P5 after Ali reads her paper; ~10-15 words from P7's budget.

- **22 Nov 2026: TRIM PASS for P6 bank.** P1 122, P2 158, P3 150, P4 212, P5 199 + salutation 6 = 848; bank 152 words for P6 + sign-off. Paragraph numbering: final paragraph is now P6 (no separate mobility paragraph). Madrid course sentence and LaBRI residual-block clause cut from P5 (Madrid still named). P5 v14-trimmed is the current P5 (not yet locked: Fourier 'taught myself' unconfirmed).
- **22 Nov 2026: trims partly reverted by Ali** (P1 'I noticed...', P2 opener + 'compared with 0.915 for the baseline I had started from', P4 credit sentence). Total 863; bank 137. Do not re-propose these cuts.
- **22 Nov 2026: Syed Talal Wasim's advice saved** in ADVICE_Syed_Talal_Wasim.md (verbatim + checklist + audit). Gaps found: 'childhood dream' template (P6); ECCV repeated in P6; no 3D evidence for the 3D goal; DomainNet unnamed (P4); SPADE team contribution unstated (P2); uniqueness thin (ACM-AI leadership absent); P6 opening generic.
- **22 Nov 2026: full letter trimmed to 1005 words** (with salutation + sign-off). Current text: drafts/LETTER_current.md (source: drafts/.current.json). Pre-trim backup: drafts/.pre_trim_backup.json. Protected by Ali: P1 'I noticed this limitation', P2 opener + 'compared with 0.915 for the baseline I had started from', P4 credit sentence, P3 bridge, Pollefeys/Cremers, 'Madrid is personal', ARMI clause.
- **22 Nov 2026: letter at 1000 words incl. salutation + sign-off (989 body).** Under the 1,000 limit.
- **22 Nov 2026: final count 998 incl. salutation + sign-off (987 body).**
- **22 Nov 2026: final count 999 incl. salutation + sign-off (988 body).**

## 23 Nov 2026: GPT P6/P7 adopted untouched; P1-P5 trimmed to 998
P6 and P7 are GPT versions (Ali: do not cut). Cuts: P1 full programme name -> "at IPCVai"; P3 "I checked those runs by watching..." and "not just on the tracker" removed; P4 EBM gloss removed; P5 "As a researcher," and "In Bordeaux," removed; P2 "repeatedly", "as" removed; Kalman "let" -> "helped". Kept: "The initial idea was fairly simple", "I wanted to test that", "In each project...". Backup: drafts/.pre_keepGPT_backup.json. Total 998.

## 23 Nov 2026: final corrections (GPT + Claude agreed)
P2 "The initial idea was fairly simple." cut (Ali accepted after 4 reviewers agreed); "rather than as features" restored; P3 "not just on the tracker" restored. Full programme name in P1 rejected (would reach 1,011). Total 998. Backup: drafts/.pre_gptfinal_backup.json.

## 23 Nov 2026: LETTER LOCKED at 998 words (drafts/LETTER_current.md). Claude rating 8.5/10. Remaining before submission: count in portal, confirm "Fourier filtering I taught myself", send to referees.

## 23 Nov 2026: v2 LOCKED (997 words), drafts/LETTER_LOCKED_2026-11-23_v2.md
P5 rewritten forward-looking (GPT base): Madrid Vision for Multiple or Moving Cameras (syllabus verified: projective/epipolar geometry, multi-view reconstruction, bundle adjustment); Bordeaux ARMI (point clouds, meshes, depth maps; CT volumes); Budapest Csaba Benedek group (point cloud completion, MVPCC-Net) + missing-part idea; XAII + Benois-Pineau. Research-group line moved to P6 ("Since I started research, I have never worked in a lab..."). P7 "Madrid, in particular, is close to my heart" + "looked forward to for years" restored. TODO: read MVPCC-Net abstract, Pollefeys SfM Revisited abstract; remaining AI tells: "alongside" (P5), colon+question (P6).

## 23 Nov 2026: v3 LOCKED (998). P6 research question rewritten (3D model from multi-angle images distilled into a 2D network for unseen things); P5 "spatial information... medical imaging" sentence cut. Ali to define "things it has never seen" (viewpoints/defects/objects) for interview.
- P6 "persist when results are inconclusive" -> "keep going when an experiment fails" (999).
- P6 "take questions through experimentation and evaluation" -> "question my own results" (997).
- P6 -> "run a control before trusting a result and keep going when an experiment fails" (999).
- P6 -> "Research has taught me that experiments rarely work the first time, and I learn most from the ones that fail." + "bring that to IPCVai" (999).

## 23 Nov 2026: v4 LOCKED (999). Contribution lines (GPT warmth, tightened); P5 3D opener + XAI sentence shortened; P2 "initial idea" and "repeatedly" cut. File: drafts/LETTER_LOCKED_2026-11-23_v4.md

## 24 Nov 2026: FINAL CV = ~/Downloads/SyedAliAhmedEuropassT4.pdf (Europass, 2 pages). Content source: reports/CV_Europass_2page.md. German and mother tongue removed for space; IELTS 8.5 on English line. FAST start date in T4 = 18/08/2022 (old CV said 21/08/2022; Ali to confirm). Dean list = 5 (LaTeX resume says 6; confirm).

- **28 Nov 2026: LETTER LOCKED (v5, 998 words, no header).** Source: drafts/LETTER_LOCKED_2026-11-28_v5.md (also copied to drafts/LETTER_current.md). PDF + DOCX in /home/owais/masters/final_documents/ (Liberation Serif 11 pt, A4, 2 pages). Previous v4 PDF kept as final_documents/.Syed_Ali_Ahmed_Motivation_Letter_v4_2026-11-24.pdf. Structure: heatmap hook; FFT; Bytecorp spatial-vs-temporal sampling; unlearning; 3D VGGT missing parts; research direction (3D-aware teacher distilled into single-image student); why master's + why IPCVai (Madrid VMMC, Bordeaux Advanced Topics distillation, Benedek, research semester); what he brings; Madrid + PhD in 3D vision in Europe + FAST give-back + heatmap close. Header dropped by Ali (add only if more reviewers ask). Dr Zaheer written as "then at MBZUAI".

- **28 Nov 2026: RE-LOCKED as v6 (999 words) after 5 LLM reviews (Gemini 8.2, Grok 8.5, DeepSeek 8, ChatGPT 8.8, unlabelled 8; all would shortlist).** Source drafts/LETTER_LOCKED_2026-11-28_v6.md (= LETTER_current.md). Accepted: 300+ papers claim reworded ("Most... measured distance from normal"); projection sentence fixed; "suggesting" not "pointing to"; "can learn its whole shape"; "without rebuilding the object in 3D" replaces "3D sensors"; supervisor line fixed (connected me with Dr Zaheer); "European work on 3D vision"; Bordeaux "covered in"; semester order Budapest-Madrid-Bordeaux-thesis. Ali REJECTED removing the "For many students... head start" lines and softening "A master's is the only way" (both kept deliberately). Budapest Basic Image Processing course NOT included (word budget). Reviews in masters/llm_notes.txt. v5 PDF backed up as hidden file in final_documents/.

- **29 Nov 2026: LOCKED v7 (999 words).** drafts/LETTER_LOCKED_2026-11-29_v7.md (= LETTER_current.md). Changes since v6: 'our ongoing survey'; 'study' not 'explore'; 'different angles'; P8 rewritten from Ali's GPT paragraph (tightened: no 'cannot be reproduced', no 'largely on my own', no triad); ACM-AI line removed; P9 PhD/connect lines reworded ('stay in European research', 'connect... as my supervisor once connected me'). PDF/DOCX rebuilt in final_documents; v6 PDF backed up hidden. Pending optional polish NOT applied: 4x 'Most' openers, 'alongside', 'Recently'/'Recent work' echo.

- **29 Nov 2026: LOCKED v8 (998 words).** drafts/LETTER_LOCKED_2026-11-29_v8.md (= LETTER_current.md). New P7 from Ali's own paragraph (miss research, full attention, career around work he enjoys, 'This is a large part of why IPCVai appeals to me... courses stay closely focused on the field', teacher/student modules, thesis line). Removed 'Many AI programmes... IPCVai also teaches what happens before it' (Ali's choice). P9: 'take multi-view knowledge distillation into a PhD in 3D vision'. PDF/DOCX rebuilt; v7 backed up hidden.
