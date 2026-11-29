# IPCVai Motivation Letter: Writing Session Knowledge Base

This folder belongs to the **writing session**. It exists for one job: helping Syed Ali Ahmed (Ali) write, paragraph by paragraph, his motivation letter for the **Erasmus Mundus Joint Master in AI for Image Processing and Computer Vision (IPCVai), 2027–2029 intake**, and refining what he writes so that it is accurate, specific and sounds like him rather than like AI.

A separate session, started from `/home/owais/masters`, handles the letter's **inter-paragraph architecture** and all **other scholarships and applications**. The architecture lives in `/home/owais/masters/reports/IPCVai_Motivation_Letter_Blueprint.md` (v2). **Read that file at the start of every new conversation.** It is the agreed structure and the source of truth for what each paragraph must do.

Knowledge transferred on 19 November 2026.

---

## 1. How to work with Ali in this session

### The working model
1. **Ali writes first.** He has explicitly asked not to be given prose to copy, because it would cost him his originality. Unless he asks for wording, give **ideas, moves, questions and constraints, never sentences**. This also applies when he asks "how should I start": give a scaffold (see `STATUS.md` for the paragraph 1 scaffold already given).
2. **You refine what he writes.** When he sends a draft paragraph:
   1. **Fact check** every claim against the fact bank (section 4). Flag anything wrong, overclaimed or unverifiable.
   2. **Role check** against the blueprint: does the paragraph do its job and hand over to the next one?
   3. **Voice and AI-tell check** (section 6).
   4. **Edit minimally.** Keep his sentences and his word choices wherever they work. Show what you changed and why, phrase by phrase. Do not silently rewrite whole paragraphs. If a sentence needs a full rewrite, explain the problem and offer one option, labelled as an option.
   5. **Report the word count** against the budget.
   6. **Flag interview risk:** any term he might not be able to explain on a whiteboard.
3. **Save versions.** Store each paragraph in `drafts/P<n>.md`. Ali's original goes in as `v1 (Ali)`, then refinements as `v2`, `v3`, each with a one-line note of what changed. Keep `STATUS.md` current: paragraph status, decisions made, open questions.
4. **Structural changes.** If a paragraph's writing shows that the architecture should change (order, role, word budget, which evidence goes where), raise it with Ali and record it in `STATUS.md` under "Structural notes for the architecture session". Small local adjustments are fine here. A real restructure belongs to the other session.

### Ali's preferences (learned the hard way)
- **No em dashes** in anything he will send or submit. He finds them a sign of AI writing. Use commas, full stops, colons or parentheses.
- Text must read as **human-written**: plain, specific, not ornate.
- Say **"document"**, not "note", when referring to attachments sent to others.
- In messages to professors, **avoid anything that sounds like an instruction** ("enough to get started" felt rude to him).
- He wants **critical, honest feedback**, not flattery. Distinguish **verified facts** from **your interpretation** of his motivations. Flag inconsistencies rather than silently picking a version.
- He sometimes pastes ChatGPT's feedback. Evaluate it on its merits: agree where it is right, push back where it is not, and say which.
- His messages are casual and contain typos. Answer the intent.
- Personal finances: very limited. He studied on a **need-based university scholarship**, with the remainder paid by **his father's employer**. **Never put finances in an Erasmus letter**: selection is merit-based, and he agrees.

---

## 2. The programme (verified from ipcv.eu, Nov 2026)

### Structure and selection
- **Programme:** 120 ECTS over two years, in English.
  - Semester 1: PPKE (Pázmány Péter Catholic University), Budapest.
  - Semester 2: UAM (Universidad Autónoma de Madrid).
  - Semester 3: Université de Bordeaux (UBx).
  - Semester 4: internship at a company or research lab (academic or industry partner) plus a master's thesis with defence.
  - Graduates receive three national degrees.
- **Cohort and funding:** about 25 students (roughly 17–19 on EM scholarships) from "over 1,600 applications" (ipcv.eu's own undated claim; the Results page shows 318/461/479 submitted for the older IPCV 2018–2022 intakes). The Erasmus Mundus scholarship is EUR 1,400/month for 24 months plus participation costs. There is no application fee.
- **Call:** 1 Nov 2026 to **2 Feb 2027, noon Paris time**, via eMundus.
  - Attachments must be PDF or JPG, at most 5 MB each.
  - There is no "Submit" button until the form is 100% complete, and no changes are possible after submission.
- **Phase 1 documents:**
  - Europass CV (the FAQ "strongly recommends" it).
  - Degree and transcripts, in English and the original language.
  - **Motivation letter, maximum 1,000 words.**
  - English proof: Ali has **IELTS Academic 8.5** (needed: 6.5 / B2).
  - Passport-style photo and passport copy.
  - Work certificates if applicable.
- **Phase 2 (shortlisted only):** a motivation video and **two recommendation letters**. Referees receive an upload link; letters are 1–2 pages, on letterhead, signed and stamped.
- **Phase 3:** an online interview for the best-ranked candidates.
- **The FAQ on the letter:**
  - "The motivation letter is of critical importance."
  - It must cover (1) **reasons for choosing IPCVai as a field of interest** (AI for image processing and computer vision) and (2) **reasons for choosing IPCVai as a study programme**.
- **Preselection ranking** (admission page; the page is older, so probably still in use but unconfirmed for 2027):
  - **70%:** academic track record in **image/signal processing, programming skills and mathematics**.
  - **20%:** motivation.
  - **10%:** recommendations.

  The letter is the one place where image processing, programming and mathematics can appear as *thinking*, not grades.
- **Eligibility:** a bachelor's in CS, engineering, mathematics or physics (Ali: BS AI, which fits) and an average of at least "Good". Ali is eligible.

### Objective and learning outcomes (quote these ideas, do not paste them)
- **Objective:** "trains interdisciplinary specialists in image processing and computer vision".
- **Learning outcomes include:**
  - "mathematical formulations of an image processing problem";
  - "analysis of imaging problems, knowledge of the relevant state-of-the-art";
  - "detailed understanding of the results of AI methods in computer vision";
  - environmental impact of CV algorithms;
  - Python, C++ and Matlab;
  - deploying "on different targets including low resource computer architectures";
  - "the whole processing chain: acquisition, analysis and visualisation" (application areas listed include medicine, **privacy preservation**, post-production, AR, robotics, embedded systems for agriculture);
  - "green computing and trustworthy AI";
  - "proposing innovative algorithms".
- **Transferable skills:** project management, entrepreneurship, writing and presentation, technical decision-making, scientific ethics, and **intercultural awareness through pair projects, a "local buddy" system and language courses**.
- **What makes IPCVai distinctive:** the **full chain from image formation and reconstruction to analysis and explanation**, including classical image processing and inverse problems, not just deep learning on features. Explicit strands cover multi-camera video, explainability, trustworthy and sustainable AI, and limited compute. There is a tutored-research course in semester 1 and a research semester in semester 4.

### Curriculum
The courses page does not state which intake it describes. Treat it as current, but check before final submission.

| Sem | Course | Content |
|---|---|---|
| 1 PPKE | Basic Image Processing Algorithms | 2D convolution, enhancement/restoration, texture, **Fourier-domain filtering**, Mean Shift/MRF segmentation, SIFT/HOG |
| 1 PPKE | Introduction to Tutored Research and Development | read and summarise papers, reproduce results, formulate research questions, write reports |
| 1 PPKE | Fundamentals and Basic Tools for Deep Learning; Data Mining and ML; Multimodal Sensor Fusion and Navigation (Kalman/bootstrap filters, tracking); Numerical Analysis I; others | |
| 2 UAM | Deep Learning for Visual Signal Processing I | transfer across CV tasks; image and video analysis |
| 2 UAM | Deep Learning for Computer Vision 2 | architectures, generative models, **image–text representation learning**, EU AI Act, interpretability, reliability |
| 2 UAM | **Vision for Multiple or Moving Cameras** | collaborative multi-camera video analysis |
| 2 UAM | High Performance Computing for Deep Learning | efficient training/inference; edge trade-offs |
| 3 UBx | **Explainable AI for Images (XAII)** | explaining DNN decisions on images and video; **evaluating explanation methods** |
| 3 UBx | **Advanced Topics in Computer Vision** | limited data (few-shot, long-tailed, continual) and **limited compute** (compression, distillation, quantisation) |
| 3 UBx | **Acquisition, Reconstruction and Medical Imaging** | 2D/3D imaging physics, **inverse problems, deconvolution**, diffusion models |
| 3 UBx | AI and Sustainability | energy and carbon accounting |
| 4 | Internship + thesis | lab or industry partner |

### Research environment and faculty
- **PPKE:** Jedlik Laboratories. Faculty include Csaba Benedek, András Horváth, Kristóf Karacs, István Reguly.
- **UAM:** Video Processing and Understanding Lab (**VPULab**) and the Biometric Recognition Group (ATVS). Faculty include Jesús Bescós, Juan Carlos SanMiguel, Álvaro García, Marcos Escudero, Pablo Carballeira.
- **UBx:** LaBRI (Image and Sound), IMS, IMB. Faculty include **Jenny Benois-Pineau**, Jean-François Aujol, Pascal Desbarats, Jean-François Giovannelli, Akka Zemmari, Pierre Jacob.
- **Associated (internship) partners:** Deimos Space, Dive-Tech, Nokia Bell Labs Spain, Sigma AI, Tecnalia, Thales Alenia Space Spain, Tree Technology, VAELSYS, Vicomtech.

**Faculty papers relevant to Ali.** These were found only through search abstracts and have **not been read by Ali yet**. He must read one before citing it, because the interview will probe it.
- Zhukov, Benois-Pineau, Giot. *Evaluation of Explanation Methods of AI: CNNs in Image Classification Tasks with Reference-based and No-reference Metrics*. arXiv 2212.01222. Compares explanation maps with human gaze maps and studies no-reference metrics.
- Xu-Darme, Benois-Pineau, Giot et al. *On the stability, correctness and plausibility of visual explanation methods based on feature importance*. arXiv 2311.12860.
- Luna, SanMiguel, Martínez, Carballeira. *Graph Neural Networks for Cross-Camera Data Association*. IEEE TCSVT 2023 (VPULab). Matches Ali's Bytecorp cross-camera re-ID.

None of these are cited in Ali's survey draft.

---

## 3. The agreed narrative (summary; full detail in the blueprint)

**Spine: "Downstream of the pixel."** The arc is framed as growth, not self-criticism:
1. Ali began by **using** learned visual representations to solve practical problems.
2. He became interested in **how they behave**: what they localise, generalise and forget.
3. He increasingly saw that their behaviour depends on **what happens before the network**: how the image is formed, sampled, filtered and represented.
4. He now wants the mathematical and methodological grounding to study **the complete visual pipeline**, which is what IPCVai teaches.

**Paragraph plan (blueprint v2.4, about 930 words; budgets in STATUS.md are current):**

| # | Central message | Evidence | Words |
|---|---|---|---|
| 1 | LOCKED: hook (heatmap not sharp enough), the SPADE contrast and its 16×16 cause, then the question (what happens to an image before a model analyses it: acquired, processed, represented) + full programme name | SPADE outputs | ~130 |
| 2 | Origin: how vision systems define "normal" (survey), building one (SPADE), going back to the frequency domain | VAD survey; SPADE design; 0.967 vs a kept baseline | ~160 |
| 3 | Beyond the benchmark: sampling, viewpoint and compute decide what a deployed system can recognise | Bytecorp multi-camera re-ID, 3→6 streams at 3 FPS | ~120 |
| 4 | Turning point: forgetting showed that concepts live in a representation shared across image domains; growth turn toward the full pipeline | ECCV paper; borrowed laptop GPU as one method sentence | ~170 |
| 5 | Why IPCVai: two developed connections (image processing + reconstruction; faithful explanation) and one brief one (multi-camera) | Course content + at most one or two faculty papers he has read | ~190 |
| 6 | (Optional, merged into P7 by default) mobility readiness | Remote MBZUAI work; Madinah co-author | 0–40 |
| 7 | The researcher he wants to become; an example thesis direction (faithful pixel-level evidence); next stage; close by echoing P1 | SPADE open items; optional identity forgetting from the ECCV limitations | ~130 |

**Key rules from the blueprint:**
- **P1 is FINAL and locked** (see `drafts/P1.md`). It uses a pure hook ("a heatmap that was not sharp enough"), not an identity-first opening, and introduces the programme's full name at its end. Later paragraphs say "IPCVai" only. `STATUS.md` and blueprint v2.4 override any older P1 notes in this file.
- **The SPADE contrast is between two capabilities.** The explanation comes from the frozen LLM reading Q-Former embeddings; the heatmap comes from patch scoring on the ViT grid. Never imply the LLM localised badly.
- **Bytecorp is a deployment-constraint paragraph,** not an image-formation argument.
- **The "gap" in P4 is framed as what he now wants to understand.** Never "I lack" or "my work was limited". The tension must still be there, or IPCVai has no reason to exist in the story.
- **Recommended writing order: P4 first** (the hinge), but Ali has chosen to start with P1, which is fine.
- **At most about 4 numbers in the whole letter.** No model zoo (BLIP-2, YOLOv8, BoT-SORT, RT-DETR, ResNet-18, LoRA) unless one is essential to a sentence.
- **Every experience must advance the story.** SPADE is not there because it is the FYP, nor the ECCV paper because it is a publication.

**Excluded from the letter:**
- grades, rank, medals and Dean's List (the CV and transcript cover them);
- IELTS and German;
- the Urdu/INLG paper and Wavetec forecasting (not vision);
- TLC, debating and MUN;
- finances and family;
- generic origin stories, and praise of cities or "prestigious consortium".

**Open questions Ali has not yet answered** (they can change the narrative):
1. Which genuinely felt like a moment: the coarse SPADE heatmap, or the tiger forgetting spreading across domains?
2. His actual contribution to GeoVista/Hydra3D.
3. After IPCVai: PhD, industry R&D, or both open? Does he plan to return to Pakistan?
4. Is there a real origin moment (a course concept, assignment or reason for choosing AI)? If not, none is manufactured.

**Lower priority:**
- When and why he built text2filter.
- What he personally owned at Bytecorp, and whether viewpoint or lighting was a real difficulty.
- Whether the ECCV spillover was unexpected or the question from the start.
- Whether he will read a Benois-Pineau paper.

---

## 4. Fact bank (verified against source documents; use it to fact-check drafts)

Sources: `~/Downloads/SyedAliAhmedEuropassNew.pdf` (CV, 3 Nov 2026), `~/Downloads/Transcript.pdf`, `~/Downloads/Cross-Domain_Generalization_in_Machine_Unlearning_via_Label-Conditioned_Energy_Magnitude_Regularization.pdf` (ECCV camera-ready, 1 Oct 2026), `~/Downloads/FYP_FINAL_REPORT_k224058_k224047_k228711.pdf` (SPADE), `~/Downloads/SPADE - SYNTHETIC PATCH_2.pdf`, `~/Downloads/SyedAliAhmedResearchPortfolio.pdf` (older, Jul 2026), `~/Downloads/geovista_sight_symposium (1).pdf`, `~/Downloads/TPAMI_Template_for_AD_Survey_Paper_2.pdf` (survey draft), `~/Downloads/main.tex` (CGCL). Use `pdftotext` to re-check if needed.

### Identity and education
- **Syed Ali Ahmed**, Pakistani, Karachi.
- **BS Artificial Intelligence, FAST-NUCES Karachi**, 21 Aug 2022 – 30 Jun 2026.
  - CGPA **3.65/4.00**, Cum Laude, ranked **8th of 101**.
  - Gold Medal (semester 7), Bronze Medal (semester 4); Dean's List ×5, Rector's List ×1.
- **Semester GPAs:** 3.55, 3.78, 3.37, 3.59, 3.67, **3.94, 4.00**, 3.40. The final semester was concurrent with full-time Bytecorp work and the ECCV paper.
- **Relevant grades:**
  - Computer Vision **A+**, CV Lab A, Generative AI A+, Programming for AI A+ (lab A+).
  - Fundamentals of NLP A+, Information Retrieval A+, Machine Learning A (lab A+), Artificial Neural Networks A, Knowledge Representation A+.
  - FYP-I A+, FYP-II A+.
- **Maths:** Calculus A-, **Linear Algebra B+**, Differential Equations A, **Probability & Statistics B+**, Discrete Structures C+, Design and Analysis of Algorithms B-.
  - Never draw attention to these. The letter should *show* mathematics in use (Mahalanobis covariance, Fourier band energies, energy landscapes).
- **The Computer Vision course (A+, Fall 2025) covered classical CV** (Ali, 19 Nov 2026): the Hough transform, SIFT and feature matching, the camera model (3D world → camera frame → 2D image plane), the fundamental matrix and epipolar constraints. Planned use: P3, contrasting geometric multi-view constraints with Bytecorp's appearance-based re-ID.
- **There is no dedicated image or signal processing course on the transcript.** Image processing evidence comes from SPADE's FFT stream, text2filter and the CV course.
- **English:** IELTS Academic 8.5; CV lists English C2. German A1–A2.

### SPADE (Final Year Project, Aug 2025 – Jun 2026)
- **Team:** group leader of 3, supervised by **Mr Syed Bilal Ahsan**.
- **Architecture:**
  - Frozen BLIP-2 ViT-G encoder and a frozen LLM, bridged by a **trainable Q-Former**. Only the Q-Former and a light scoring head are trained.
  - **Hybrid Patch Annealing (HPA):** iterative patch pruning with a dual power-law schedule, coarse-to-fine ("the first pass surveys the whole image; subsequent passes zoom in on suspicious patches"). N = 256 patches, a 16×16 grid.
  - **Dual Mahalanobis scoring:** in ViT feature space, and in a per-patch **2D-FFT frequency descriptor** space (radial band energies, low/mid/high; 32-dimensional per patch).
  - **Synthetic patch-level anomalies** generated with "relatively simple augmentations". No manual labels.
  - The **frozen LLM generates natural-language defect explanations** from the refined query embeddings.
- **Results on 13 MVTec AD categories:** mean **0.967 image-level / 0.952 pixel-level AUROC**, against the FYP-I baseline (ViT + Mahalanobis) of 0.915 / 0.926, i.e. **+5.2 / +2.6 points**.
  - Bottle 0.887 → 1.000; pill 0.811 → 0.985; cable 0.703 → 0.898.
  - Cable is the weakest category (0.898 image, 0.934 pixel) because "the cable can appear at different positions and orientations".
  - Transistor pixel-level 0.708 → 0.883; toothbrush pixel-level 0.919 → 0.976. Capsule pixel-level dropped 0.958 → 0.907.
- **Heatmaps** are "not perfectly sharp… given the 16 × 16 patch grid resolution". Figure 6 of the report shows a squeezed capsule whose deformed end gets the highest scores.
- **Future work in the report:**
  - broader datasets (BTAD, VisA);
  - more realistic synthetic anomalies (**diffusion or physics-based rendering**);
  - few-shot regimes;
  - **higher-resolution heatmaps**;
  - distillation instead of a fully frozen ViT;
  - deployment latency;
  - a **user study on whether the LLM explanations are accurate and useful**.
- **Caution:**
  - There is **no per-component ablation**. The report only compares the full system with the baseline ("collectively contribute"). Do not credit the FFT stream with the gain.
  - The report says "competitive with state-of-the-art". The portfolio's "state of the art on 8 of 13" is unsupported; use "competitive".
  - The report once expands FFT as "Frequency Feature Transformations". It is the Fast Fourier Transform.
  - Code: github.com/ali-ahmed925/spade. The manuscript is in preparation (target AAAI/WACV).

### ECCV 2026 U&ME workshop paper (first and corresponding author; **accepted**)
- **Title:** "Cross-Domain Generalization in Machine Unlearning via Label-Conditioned Energy Magnitude Regularization". Authors: Syed Ali Ahmed, Syed Bilal Ahsan (FAST), Muhammad Zaigham Zaheer (MBZUAI). Springer.
- **Question:** most unlearning treats the forgotten concept as isolated. What happens to the rest of the model when a class is forgotten?
- **Model:** a label-conditioned **energy-based model (EBM)**: each class gets an explicit energy and the prediction is the lowest-energy class, so changes are directly observable.
  - Backbone: **ResNet-18**, ImageNet-pretrained.
  - Pretraining: 50 epochs, Adam, learning rate 1e-4.
  - Forgetting objective: a forget term, a retain anchor to the pretrained model, a global margin, and an energy-magnitude regulariser.
  - A **propagation term** weights retain samples by **DINOv2 similarity** (with PCA subspace weighting and a mask) to steer how far forgetting spreads.
- **DomainNet:** a **26-class subset over 4 of its 6 domains (real, sketch, clipart, painting)**.
  - Forgetting tiger, lion or scissors **in sketch** also removes the class from real, clipart and painting. Forgetting error on the other domains is **98.5 (lion), 99.2 (scissors), 83.7 (tiger)**; the abstract says "98% and 99% for lion and scissors".
  - **Retrain and Finetune barely forget in the other domains (under 5)**, because the class is relearned from the other domains, so "the deletion never takes place".
  - NegGrad also forgets across domains, which suggests the effect comes from the **shared backbone**, but it is less selective (retain accuracy 70–72).
  - Spillover is strongest to the **nearest visually similar class**.
- **CIFAR-10 (propagation off, isolated forgetting):**
  - **100% forgetting for every one of the 10 classes.**
  - Mean utility **98.5%** (minimum 95.5%); the pretrained model reaches about 70% on this backbone.
  - **Membership-inference AUC 0.496**, at chance level.
  - Forget-class energy rises from about -1.4 to **+8.3**; retain energy barely moves (-1.4 → -1.9).
- **Key insight:** "This propagation is not solely an effect of our objective. It emerges from the shared representation."
- **Privacy example in the introduction:** forgetting a person's face may *need* spread to look-alike identities.
- **Limitations:**
  - one DomainNet subset and CIFAR-10 "on small backbones";
  - spillover "is better read as a control to turn up or down than a precise setting".
  - Next steps: larger backbones, and "removing a person's identity together with its closest look-alikes".
- **Compute:** experiments ran on a **borrowed laptop with an RTX 4050**, because the group had no research GPU. Ali wanted a strong vision paper before graduating; the laptop was arranged via Syed Bilal Ahsan. **The source is unresolved:** the referee guides say Bilal Ahsan's *former office*; Ali later said "provided by my office on lend". Do not state whose office until he confirms.
- **NOT in the camera-ready:** CIFAR-100. The CV still claims "61% → 1% on CIFAR-100, 87% utility". **Do not use the CIFAR-100 claim in the letter**, and remind Ali to fix the CV.

### Video anomaly detection survey (Aug 2024 – present)
- With **Dr Muhammad Zaigham Zaheer, MBZUAI**, working remotely; arranged through Syed Bilal Ahsan.
- Covers a decade of VAD research (2016–2026). **300+ peer-reviewed papers** reviewed and analysed across unsupervised, semi-supervised and deep approaches, datasets and evaluation protocols.
- In preparation (TPAMI template, about 47k words). It frames VAD as "representation-driven": model normal behaviour and flag deviations.
- It was Ali's earliest research activity, starting after his 2nd year.

### Bytecorp (Associate AI Engineer, 10 Aug 2025 – 1 Nov 2026, Karachi)
- **Multi-camera person tracking:** YOLOv8 detection and BoT-SORT tracking, **person re-identification for cross-camera identity association**, and licence plate recognition.
- Evaluated RT-DETR as an alternative detector.
- **Scaled from 3 to 6 concurrent streams by reducing temporal sampling to 3 FPS per stream while maintaining detection and re-ID performance.**
- Generated spatial occupancy heatmaps from trajectories.
- **GeoVista / Hydra3D (Bytecorp research; Ali is author 4 of 6):**
  - SIGHT symposium abstract "GeoVista and Hydra3D: Physics-Based Synthetic Seismic Data Generation and Physics-Resonant Volumetric Reservoir Characterization"; also an AAAI 2027 abstract (#36333).
  - **GeoVista:** a forward model producing 300 labelled 3D synthetic seismic volumes. It uses rock physics, **convolution with a 45 Hz Ricker wavelet, band-pass filtering and a 3D point-spread function**, plus persistent-homology topology refinement.
  - **Hydra3D:** a 3D U-Net for **volumetric inverse problems** (porosity and impedance from seismic) with zero-shot transfer to the Netherlands F3 field data.
  - **Ali's actual contribution is unknown.** Use it only if he confirms a real role in forward modelling or inversion. It would map onto Bordeaux's "Acquisition, Reconstruction" course.

### Other items
- **Wavetec** (AI Engineer, from 11 Aug 2026; multinational, headquartered in Dubai): time-series forecasting, error reduced from about 30% to 14% wMAPE. Not vision; excluded.
- **text2filter** (personal project, published on PyPI; github.com/ali-ahmed925/text2filter): maps natural-language instructions to image filtering operations (type and intensity). Implements **spatial and frequency-domain filters** (Gaussian, median, bilateral, wavelet, cartoon) with PyTorch and OpenCV. This is rare direct evidence of classical image processing. Ask Ali why and when he built it.
- **CGCL paper** ("Beyond Accuracy: Centroid-Guided Contrastive Loss for Structured Fraudulent Job Posting Detection"; first and corresponding author; under review at IEEE OJCS):
  - Authors: Ali, Malaika Raza, Muhammad Shoaib Siddiqui (Islamic University of Madinah), Dr Muhammad Rafi (FAST).
  - EMSCAD dataset with 4.8% fraud: 99.2% accuracy, 98.7% F1, ARI 0.953; five-seed ablation with recall 0.997 and PR-AUC 0.981.
  - Text domain. In the letter it gets at most a half-clause ("the same instinct, earlier, in a text problem") or nothing.
- **Urdu discourse paper** (co-author 3 of 5): the CV and portfolio disagree (arXiv vs INLG 2026; 2,763 vs 2,164 test instances). Excluded from the letter anyway.
- **Leadership:**
  - Head of the ACM-AI executive committee (Aug 2025 – Jun 2026): workshops, competitions, school outreach.
  - Head of the Public Speaking House, The Literary Club (member, then head, over three years; led debating teams).
  - FAST MUN winner and Outstanding Diplomat.
  - Only the ACM-AI role or FYP leadership might earn a clause, in the mobility sentence.

### Referees (coordinate so the letter does not duplicate them)
- **Syed Bilal Ahsan** (FAST): FYP supervisor, ECCV co-author, arranged the MBZUAI collaboration and the laptop. His letter tells the **laptop story and SPADE details**, so Ali's letter gives only his own *conclusion* in one sentence.
- **Dr Muhammad Zaigham Zaheer** (MBZUAI): the survey and ECCV. His letter covers **the survey's breadth**.
- **Dr Muhammad Rafi** (FAST): the CGCL paper and the Information Retrieval course. He is the backup referee for IPCVai.
- Referee guides: `/home/owais/masters/reports/Referee_Guide_*.md`. **Known error to fix there:** the Bilal Ahsan guide says "six DomainNet domains"; the paper uses four. That fix belongs to the architecture session.

---

## 5. Inconsistencies to keep in mind
1. **CIFAR-100** is on the CV but not in the ECCV camera-ready. Never use it.
2. **DomainNet** is 4 domains, not 6.
3. **ECCV status:** the portfolio says "under review" (old); it is **accepted**. In the letter, say "accepted at the U&ME workshop at ECCV 2026", never "published at ECCV".
4. **Laptop source** (whose office) is unresolved.
5. **SPADE:** use "competitive", never "state of the art"; no per-component attribution.
6. **Urdu paper** figures and venue differ between documents.

---

## 6. Voice and anti-AI checklist (apply to every draft)
- **No em dashes.** Avoid semicolon chains as well.
- **Banned or suspect words:** delve, tapestry, pivotal, foster/fostering, realm, landscape (outside the technical "energy landscape"), intricate, multifaceted, testament, embark, journey (as a metaphor), cutting-edge, state-of-the-art (as praise), leverage (as a verb, where "use" works), harness, unlock, navigate (as a metaphor), resonate, profound, invaluable, seamless, robust (outside a technical claim), synergy, "deeply passionate", "ever-evolving", "in today's rapidly changing world", "I am confident that", "this experience taught me the importance of". **Added 21 Nov 2026** (excess-vocabulary studies, e.g. Kobak et al. 2024, arXiv 2406.07016, plus common CV-writing tells): showcase/showcasing, underscore(s), crucial, comprehensive, notably, meticulous, commendable, enhance, insights, highlight(s) (as a verb), spearheaded, honed, garnered, instrumental, paramount, nuanced, interplay, transformative, elevate, bolster, endeavour. **Spent "thinking" verbs (used in P1/P2; do not reuse):** noticed, made me curious, made me wonder, showed me, first time.
- **Avoid these patterns:**
  - triplets of adjectives or parallel triads;
  - "not only X but also Y" more than once;
  - rhetorical questions;
  - sentences that start with "Moreover", "Furthermore" or "Additionally";
  - closing every paragraph with a moral;
  - generic praise of the programme, cities or culture.
- **The CV test:** if a sentence could sit in the CV, cut it or turn it into a *why* or a *what I learned*. Aim for roughly 1 technical sentence to 1 reflective sentence, and never 3 technical sentences in a row.
- **Keep Ali's own phrasing** when it is clear, even if plain. Plain and specific beats polished and generic.
- **Accuracy over impressiveness:** "accepted at a workshop", "competitive", "contributed to" (Hydra3D), "co-authoring" (the survey).
- **Interview test:** every technical term must be one Ali can explain in 60 seconds (Mahalanobis distance, 2D-FFT band energies, energy-based model, why forgetting spreads, what DINOv2 similarity controls).
- **British or American spelling:** pick one and keep it consistent. His CV mixes them ("organised" and "licence" are British). Suggest British.

---

## 7. Timeline
- **28 Nov 2026 (approx.):** Ali told Dr Rafi his motivation letter would be ready in 10–15 days from mid-November. Referees are waiting on it to write their letters.
- **2 Feb 2027, noon Paris:** IPCVai deadline. Aim to submit by the end of January.
- Ali also contacted IPCVai alumni (one Pakistani, one Indian) on LinkedIn for tips. If they share their letters, use them only for insight, never as templates.

## 8. Files
- **Architecture (source of truth):** `/home/owais/masters/reports/IPCVai_Motivation_Letter_Blueprint.md`
- **This session's working files:** `STATUS.md` (paragraph status, decisions, scaffolds given, structural notes) and `drafts/P1.md` … `drafts/P7.md`
- **Ali's own notes from YouTube videos:** `/home/owais/masters/sop_guide.txt`, `/home/owais/masters/sop_guide1.txt` (his LOR principles: `/home/owais/masters/lor.txt`)
- **Earlier IPCVai research:** `/home/owais/masters/reports/IPCVai_LOR_Guidance_Package.md` (Part 1 = programme analysis); `/home/owais/masters/research_notes/Fully funded Masters scholarships 2027/emjm_round2.md`
