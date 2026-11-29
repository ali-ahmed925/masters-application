# Letter of Recommendation Guidance Package — Erasmus Mundus IPCVai (2027–2029 intake)

Prepared for: Syed Ali Ahmed (applicant). Date: 15 November 2026.
Programme: Erasmus Mundus Joint Master in Artificial Intelligence for Image Processing and Computer Vision (IPCVai) — PPKE Budapest (semester 1), UAM Madrid (semester 2), Université de Bordeaux (semester 3), internship + thesis (semester 4). Official site: https://ipcv.eu/

## Read this first (for Ali, not for the professors)

**How IPCVai handles references.** Two referees, entered as email addresses in the eMundus form. Letters are requested **only if you are shortlisted for the second phase**; the referee then gets a one-time upload link by email (check spam). Format: 1–2 pages, English, institutional letterhead, signature and institutional stamp or seal. Referees must be "academic/scientific persons" who know your performance and character (source: https://ipcv.eu/how-to-apply/faq/). Application window: 1 Nov 2026 – 2 Feb 2027, noon Paris time (https://ipcv.eu/application-and-selection/application/). The motivation letter (max 1,000 words) is described by the programme as "of critical importance" — the LOR should corroborate it, not repeat it.

**Your two referees.** (1) **Syed Bilal Ahsan** (FAST-NUCES): FYP supervisor for SPADE, co-author of the ECCV 2026 U&ME paper, arranged the MBZUAI collaboration and the GPU laptop. (2) **Dr Muhammad Zaigham Zaheer** (MBZUAI): co-author of the ECCV paper and your collaborator on the video anomaly detection survey since Aug 2024. Deliverable B is written so either can use it; a short "what each referee can speak to" box follows section 1. Neither referee's biography is in your files, so each must write their own introduction (see below).

**The compute story (confirmed by you, 15 Nov 2026).** The group had no research GPU. Because you wanted a strong vision paper before graduating, Bilal Ahsan asked his former office to lend a GPU laptop; it had an RTX 4050 (a low-tier mobile GPU), and the entire cross-domain unlearning paper — all CIFAR-10/100 and DomainNet experiments — was run on it, finished before the deadline, and accepted at ECCV 2026 U&ME. The package uses this without technical detail (as you asked); the referee should keep it short and factual. If you remember what you changed to fit the hardware (frozen DINOv2 features, small batches, subsets), tell the referee — it strengthens the point but is not required.

**Three things still to confirm before anyone writes them down.**

1. **Which project was the Final Year Project.** Confirmed: SPADE (industrial anomaly detection on MVTec AD), supervised by Syed Bilal Ahsan; the video anomaly detection survey is a separate MBZUAI collaboration with Dr Zaheer, arranged through him.
2. **Each referee's designation and research record.** The CV writes "Mr. Syed Bilal Ahsan" in one place and "Prof. Bilal Ahsan" in another; Dr Zaheer's position and research areas are not in your files. Both must state these themselves. The simulated letter leaves them as placeholders.
3. **Paper statuses.** CV (3 Nov 2026): ECCV 2026 U&ME workshop paper — accepted; IEEE OJCS paper — under review; INLG 2026 discourse paper — under review; Hydra3D (AAAI 2027) — abstract submitted, co-author 4 of 6; SPADE manuscript in preparation. A referee must not say "published" for anything under review.

**Two sets of numbers for the ECCV paper exist in your files and both are used below; make sure they are consistent with the camera-ready version:** CV: forget-class accuracy 61% → 1% on CIFAR-100 with ~87% utility retained. Research portfolio: 100% forgetting across all ten CIFAR-10 classes at 98.5% mean retained utility, membership-inference AUC 0.496; 96–100% forgetting error on DomainNet targets with 84–99% carry-over to unseen domains.

---

## Part 1 — What IPCVai actually is (research summary, official sources)

**Structure.** 120 ECTS, two years, fully in English; one semester at each of three universities, then a fourth semester internship "at a company or research laboratory" chosen among the programme's private and public partners, ending with a thesis defence and oral exam. Graduates receive three national degrees (PPKE MSc Computer Science Engineering, IPCV specialisation; UAM Erasmus Mundus Joint Master in IPCV; UBx Master "Informatique", IPCV). About 25 students per cohort from more than 1,600 applications. Scholarship: EUR 1,400/month for 24 months plus participation costs (https://ipcv.eu/about-ipcv-program-2/costs-and-funding-2/). Sources: https://ipcv.eu/, https://ipcv.eu/about-ipcv-program-2/, https://ipcv.eu/about-ipcv-program-2/detailed-program-2/.

**Philosophy.** The site describes the programme as interdisciplinary (electrical engineering, applied mathematics, computer science, computer engineering) with "increased content of artificial intelligence (AI) neural models applied to the IPCV domain", aimed at image and video processing for public health, surveillance, industrial control, embedded systems and robotics.

**Curriculum (courses page, 30 ECTS per semester; year not stated on the page — treat as current but confirm):**

| Semester | Course (credits where listed) | What the official course page says it covers |
|---|---|---|
| 1 PPKE | Basic Image Processing Algorithms (5) | 2D convolution, enhancement/restoration, texture, Fourier-domain filtering; Mean Shift and MRF segmentation; SIFT/HOG descriptors; ML basics for recognition |
| 1 PPKE | Data Mining and Machine Learning | — |
| 1 PPKE | Fundamentals and Basic Tools for Deep Learning (5) | ML fundamentals and practical tools |
| 1 PPKE | Introduction to Tutored Research and Development (5) | Read and summarise a paper, reproduce results from existing code, formulate research questions, write a scientific report |
| 1 PPKE | Multimodal Sensor Fusion and Navigation (5) | Estimation theory, Kalman and bootstrap filters, target tracking, multi-parallel architectures |
| 1 PPKE | Biomedical Signal Processing; Design Patterns; High Level Synthesis on FPGAs; Numerical Analysis I | — |
| 2 UAM | High Performance Computing for Deep Learning (6) | Architectures for efficient training/inference; cloud/fog/edge time–power trade-offs |
| 2 UAM | Deep Learning for Visual Signal Processing I (6) | Learning and transferring knowledge across CV tasks; image and video analysis applications |
| 2 UAM | Deep Learning for Computer Vision 2 (6) | Core architectures, generative models, image–text representation learning (vision models learning from natural-language supervision), EU AI Act, sustainability, interpretability, reliability |
| 2 UAM | Vision for Multiple or Moving Cameras (6) | Collaborative multi-camera video analysis |
| 3 UBx | Explainable AI for Images, XAII (3) | Methods for explaining DNN decisions on images/video; evaluating explanation methods; labs on explanation maps and metrics |
| 3 UBx | Advanced Topics in Computer Vision (3) | Classification under limited data (few-/one-shot, long-tailed, continual) and limited compute (compression, distillation, quantisation, binary nets, hashing) |
| 3 UBx | Acquisition, Reconstruction and Medical Imaging (6) | 2D/3D imaging physics to reconstruction; inverse problems and deconvolution; statistical learning incl. diffusion models |
| 3 UBx | AI and Sustainability (3) | Energy/carbon accounting of AI pipelines |
| 4 | Internship + Master thesis | Academic lab or industry partner; defence and oral exam |

**Stated learning outcomes** (https://ipcv.eu/about-ipcv-program-2/detailed-program-2/learning-outcomes/): mathematical formulation of imaging problems; knowing the state of the art; "detailed understanding of the results of AI methods in computer vision"; assessing environmental impact; Python/C++/Matlab; deploying on low-resource targets; working across the acquisition–analysis–visualisation chain; trustworthy AI and green computing; proposing new algorithms; project management, writing and presentation, scientific ethics, intercultural awareness.

**Research environment.** PPKE: Jedlik Research Laboratories (fast image processing on specialised architectures, medical imaging, sensory robotics); lecturers include Csaba Benedek, András Horváth, Kristóf Karacs, István Reguly. UAM: Video Processing & Understanding Lab (VPULab) and Biometric Recognition Group (ATVS) — video analysis, surveillance, biometrics; lecturers include Jesús Bescós, Juan Carlos San Miguel, Álvaro García, Marcos Escudero, Pablo Carballeira. UBx: LaBRI (Image and Sound team), IMS (Signal–Image), IMB (Image, mathematics); lecturers include Jenny Benois-Pineau, Jean-François Aujol, Pascal Desbarats, Jean-François Giovannelli, Akka Zemmari, Pierre Jacob. Associated partners (internship hosts): Deimos Space, Dive-Tech, Nokia Bell Labs Spain, Sigma AI, Tecnalia, Thales Alenia Space Spain, Tree Technology, VAELSYS, Vicomtech.

**What distinguishes it from a generic AI/CS master's.** (a) The whole chain from acquisition and reconstruction to analysis, including classical image processing and inverse problems, not only deep learning. (b) Explicit tracks on multi-camera video, explainability, trustworthy and sustainable AI, and computing under resource constraints. (c) A compulsory tutored-R&D method course in semester 1 and a research/industry internship + thesis in semester 4. (d) Three countries, three degrees, 25-person cohorts selected from 1,600+ applicants.

**What I could not verify.** Per-course ECTS for several semester-1 courses, detailed syllabi (only in PDFs not read), the selection scoring rubric (the Selection page gives no criteria), and whether the courses page reflects the 2027–29 intake.

---

## Part 2 — Ali's background (from the Europass CV of 3 Nov 2026, the research portfolio of Jul 2026 and the IEEE paper source)

**Academic.** BS Artificial Intelligence, FAST-NUCES Karachi, Aug 2022 – Jun 2026. CGPA 3.65/4.00, Cum Laude; ranked 8th of 101 (top 8%); Gold Medal (7th semester), Bronze Medal (4th semester); Dean's List of Honour five times; Rector's List once. Coursework: Computer Vision A+, Generative AI A+, Programming for AI A+, Fundamentals of NLP A+, Artificial Neural Networks A, Machine Learning Theory and Lab A.

**Research and projects relevant to IPCVai** (selected; the Urdu discourse paper, the job-posting paper and the forecasting work are mentioned only where they evidence a transferable trait):

| Project | Role | Problem | Method / tools | Outcome | Status |
|---|---|---|---|---|---|
| SPADE — Synthetic Patch-Aware Anomaly Detection (FYP) | Group leader, team of 3; supervisor Syed Bilal Ahsan | Industrial defect detection without manual defect labels | Frozen BLIP-2 ViT-G encoder bridged to a frozen LLM through a trainable Q-Former (only Q-Former + a light scoring head trained); Hybrid Patch Annealing (iterative patch pruning, dual power-law schedule) to focus cross-attention on suspicious regions; Mahalanobis scoring in ViT feature space fused with a 2D-FFT frequency-domain stream; synthetic patch-level anomalies for training; LLM turns refined query embeddings into natural-language defect explanations | 0.967 image-level / 0.952 pixel-level mean AUROC on 13 MVTec AD categories; +5.2 / +2.6 points over a ViT+Mahalanobis baseline; portfolio claims SOTA on 8 of 13 categories | Manuscript in preparation; code on GitHub |
| Cross-Domain Generalization in Machine Unlearning via Label-Conditioned Energy Magnitude Regularization | First and corresponding author; co-authors Syed Bilal Ahsan, Muhammad Zaigham Zaheer | Make pretrained energy-based models forget target classes without retraining; study whether forgetting transfers across visual domains | Label-conditioned EBM with energy-magnitude regularisation; DINOv2/PCA subspace weighting to steer spillover; evaluation on CIFAR-10/100 and DomainNet; membership-inference check | CIFAR-100: forget-class accuracy 61% → 1% at ~87% utility (CV). CIFAR-10: 100% forgetting across ten classes at 98.5% retained utility, MIA AUC 0.496 (portfolio). DomainNet: 96–100% forgetting with 84–99% carry-over to unseen domains. Finding: erasing a class in one domain removes it in others, with residual damage on the nearest semantic neighbour | Accepted, ECCV 2026 U&ME Workshop (Springer) |
| Video Anomaly Detection survey (2016–2026) | Research collaborator with Dr Zaigham Zaheer (MBZUAI), remote; arranged through Syed Bilal Ahsan | Decade-scale survey | Reviewed and analysed 300+ peer-reviewed papers across unsupervised, semi-supervised and deep methods, datasets and evaluation protocols | — | In preparation (Aug 2024 – present) |
| Multi-camera person tracking and re-identification (Bytecorp, Associate AI Engineer, Aug 2025 – Nov 2026) | Engineer | Cross-camera visitor tracking with KPI dashboard (client: MG Motors per older resume) | YOLOv8 detection, BoT-SORT tracking, person re-ID across cameras, licence-plate recognition; evaluated RT-DETR as an alternative detector; scaled 3 → 6 concurrent streams at 3 FPS per stream while holding detection/re-ID performance; occupancy heatmaps from trajectories | Deployed pipeline at 3 FPS across concurrent cameras | Industry |
| text2filter (PyPI) | Sole author | Map natural-language instructions to image-filtering operations | Spatial and frequency-domain filters (Gaussian, median, bilateral, wavelet, cartoon); PyTorch + OpenCV | Published library | Personal |
| Hydra3D (AAAI 2027 abstract) | Co-author 4 of 6 | Volumetric inverse problems with physics-matched activations and feasibility projection | — | Abstract submitted | Minor; only relevant to the Bordeaux reconstruction/inverse-problems course |

**Transferable-trait evidence (non-CV projects).** IEEE OJCS paper: first and corresponding author; CGCL loss; five-seed ablation against six loss variants; experiments on an RTX 4090 (paper source). INLG paper: second author; built a four-LLM synthetic pipeline (72K+ pairs) and a 2,164-instance human-verified Urdu test set. Wavetec (AI Engineer, Aug 2026 – present): cut forecasting error from ~30% to 14% wMAPE — evidence of delivering under production deadlines, not of CV skill.

**Leadership and collaboration.** Head, Executive Committee, ACM-AI FAST-NUCES (Aug 2025 – Jun 2026): workshops, competitions, talks, school outreach. Head, Public Speaking House, The Literary Club (Aug 2022 – Jun 2025): rose from member to head over three years; organised debates; led inter-collegiate debating teams. Winner and Outstanding Diplomat, FAST MUN. Languages: Urdu native, English C2, German A1–A2.

**Evidence of independent learning and initiative.** Self-published a PyPI package; first-authored two papers before graduation; sought and sustained a remote collaboration with an MBZUAI researcher for two years; co-authored across four different groups (FAST, MBZUAI, Islamic University of Madinah, the Hydra3D team).

---

## Part 3 — Mapping Ali's experience to IPCVai

| Ali's experience | Specific contribution and challenge | IPCVai course / outcome it maps to | Why the match is credible |
|---|---|---|---|
| SPADE: frozen BLIP-2 ViT-G + trainable Q-Former | Chose to train only the Q-Former and a scoring head on top of frozen foundation models; designed Hybrid Patch Annealing so cross-attention concentrates on suspicious patches; trained with synthetic patch anomalies, no manual labels | Deep Learning for Visual Signal Processing I (transferring knowledge across CV tasks); Deep Learning for CV 2 (image–text representation learning, vision models from natural-language supervision); Advanced Topics (learning under limited data) | He has already built on a vision-language foundation model and adapted it to a new task with limited supervision, which is exactly the UAM semester-2 material |
| SPADE: Mahalanobis scoring in feature space fused with a 2D-FFT frequency stream | Combined a classical frequency-domain descriptor with a learned representation and showed it adds +5.2 / +2.6 AUROC points | Basic Image Processing Algorithms (Fourier-domain filtering, texture); text2filter also implements wavelet/Gaussian/bilateral filters | Demonstrates he treats classical image processing as a tool, not history — the programme's stated interdisciplinary stance |
| SPADE: LLM converts refined query embeddings into natural-language defect explanations | Built an explanation path, not only a score | XAII (explaining DNN decisions on images); DL for CV 2 (interpretability, reliability) | Direct prior work on making a vision model's decision legible |
| ECCV 2026 unlearning paper | Proposed a label-conditioned energy-magnitude regulariser so that per-class forgetting is observable; used DINOv2/PCA subspace weighting to turn cross-domain spillover into a control; ran membership-inference checks; evaluated across CIFAR-10/100 and DomainNet — all on a borrowed laptop with an RTX 4050, the only GPU the group could obtain | DL for CV 2 (EU AI Act, reliability, interpretability); XAII (evaluating explanations); Advanced Topics (computational constraints); AI and Sustainability (trustworthy AI); learning outcome "detailed understanding of the results of AI methods in computer vision" | Trustworthy AI is an explicit IPCVai theme; he has a first-author workshop paper at the main CV conference on it |
| Bytecorp multi-camera tracking | Integrated YOLOv8 + BoT-SORT + re-ID + ALPR; benchmarked RT-DETR against YOLOv8; found the throughput/accuracy operating point when scaling 3 → 6 streams at 3 FPS; built occupancy heatmaps | Vision for Multiple or Moving Cameras (collaborative multi-camera analysis); Multimodal Sensor Fusion and Navigation (target tracking, filters); High Performance Computing for DL (time/power trade-offs at the edge); UAM VPULab surveillance research | Hands-on with the exact problem class the UAM semester teaches, including the engineering trade-offs |
| Video anomaly detection survey (300+ papers) | Systematic literature analysis across unsupervised/semi-supervised/deep methods, datasets and protocols | Introduction to Tutored Research and Development (read and summarise papers, formulate research questions); "knowing the state of the art" outcome | Rare for a bachelor's graduate; shows he can enter the semester-1 R&D course already fluent in the literature |
| First-author papers with ablations (IEEE OJCS five-seed ablation, six loss variants; ECCV cross-domain evaluation) | Experimental design, controls, seeds, reporting | Tutored R&D (write a scientific report); thesis semester | Evidence of research method, not only results |
| Hydra3D co-authorship (inverse problems) | Minor role | Acquisition, Reconstruction and Medical Imaging (inverse problems, deconvolution) | Tangential; mention only if the referee knows the work |

**What IPCVai would add that he does not yet have.** Formal grounding in acquisition and reconstruction (imaging physics, inverse problems, 3D), which none of his projects covers; multi-camera geometry and multi-sensor estimation theory (his tracking work was applied, library-level); explainability methods and their evaluation metrics as a discipline (his explanation work was ad hoc); model compression/quantisation and energy accounting for deployment (his throughput work was empirical); a supervised internship/thesis in a European lab or company (Nokia Bell Labs Spain, Vicomtech, Tecnalia, LaBRI, VPULab); and exposure to three research cultures in two years.

**Not relevant enough to include in a letter:** Urdu discourse classification (NLP), fraudulent-job-posting detection (tabular/NLP) except as method evidence, forecasting at Wavetec except as evidence of deadlines, MUN and debating except as communication evidence.

---

## Part 4 — Pakistan context for the "contribution to home country" paragraph (use cautiously)

Verified, citable points (all qualitative or indicative; no CV-specific statistics were found):

- A February 2025 International Science Council case study names the National Centre of Artificial Intelligence (NCAI) and the Sino-Pak Centre, whose focus areas include computer vision, robotics and deep learning; it counts ~18,365 Pakistani research contributions in 2000–2024, almost 11,000 in computer science (https://council.science/wp-content/uploads/2025/02/AI-Paper-Case-Study-Pakistan_V2.pdf).
- A 2025 policy paper from Beaconhouse National University (Dr Muhammad Naeem Khan) states that Pakistani universities lack shared GPU clusters and public high-performance computing for AI research, leaving researchers dependent on foreign cloud providers (https://bnu.edu.pk/portals/From%20AI%20Ambition%20to%20AI%20Capability%20Rethinking%20Pakistan%E2%80%99s%20AI%20Policy%20Through%20Energy%20and%20Compute%20Constraints%20By%20Dr%20Naeem.pdf — attribution from a search summary; the PDF text could not be extracted, so quote only after opening it).
- TechPolicy.Press (2025) describes national compute capacity as centred on one AI-optimised data centre in Karachi with roughly 3,000 GPUs; Dawn reports its operator as the only data centre in the country providing GPU services (https://techpolicy.press/the-high-stakes-of-pakistans-push-for-ai-sovereignty ; https://www.dawn.com/news/1958664). A December 2025 MoU between that operator and the National Centre for Physics is meant to open GPU access to academia (https://www.thefridaytimes.com/26-Dec-2025/data-vault-ncp-sign-mou-advance-pakistan-s-sovereign-ai-future).
- SDPI (2026) cites Bureau of Emigration figures: 762,499 emigrants in 2025, including 13,667 highly skilled IT professionals (https://sdpi.org/11085/blogs_detail).

How a referee can use this honestly: Pakistan has computer-vision research activity and new national AI centres, but graduate training in the full imaging chain (acquisition, reconstruction, multi-camera systems, explainability) and routine access to research-grade compute are thin; a graduate trained in those areas who returns to teach or to work with NCAI/Sino-Pak-type centres, or who keeps collaborating with Pakistani groups from abroad, fills a documented gap. The referee should state this as an opinion, not as a statistic, and should not claim Pakistan has "no" CV research.

---

## Deliverable A — Message to professors (email or WhatsApp)

> Dear [Professor / Sir],
>
> I hope you are well. I am applying to the Erasmus Mundus Joint Master in Artificial Intelligence for Image Processing and Computer Vision (IPCVai), a two-year programme run by Pázmány Péter Catholic University (Budapest), Universidad Autónoma de Madrid and the University of Bordeaux, with a final-semester research internship. It covers deep learning for images and video, multi-camera vision, explainable and trustworthy AI, and image acquisition and reconstruction, which is the direction my work on SPADE and the ECCV workshop paper has been taking.
>
> I would be grateful if you would act as one of my two academic referees. The programme asks referees only at the shortlisting stage: you would receive an email with an upload link (please check spam), and the letter should be 1–2 pages in English on institutional letterhead, signed and stamped. The application closes on 2 February 2027; shortlisting follows, so a letter would most likely be needed between February and April 2027. I will confirm the exact date as soon as I have it.
>
> To save your time I have prepared a short reference document: a summary of what IPCVai teaches and looks for, the parts of my work you supervised or saw, and the facts (dates, figures, roles) behind them. It is only background. The selection committee values specific observations over general praise, so anything you personally saw — how I handled a problem, a result you checked, a draft you corrected — would be far more useful than my CV restated. Please use your own judgement, wording and assessment throughout, including on anything you think I should still improve.
>
> If you are able to help, I will send the document and the eMundus form will email you the link when the time comes. Thank you very much for considering this.
>
> Kind regards,
> Syed Ali Ahmed
> BS Artificial Intelligence, FAST-NUCES Karachi (2026) · [phone] · [email]

For Dr Zaheer, replace the second sentence of paragraph 1 with: "…which is the direction our survey on video anomaly detection and the cross-domain unlearning paper have been taking." and, in paragraph 3, "the parts of my work you supervised or saw" with "our survey work and the ECCV paper". Add one line: "If you are willing, a sentence or two on your own research background at the start would help the committee place your assessment."

Shorter WhatsApp version:

> Sir, I hope you are well. I am applying to the Erasmus Mundus IPCVai master's (AI for image processing and computer vision; Budapest–Madrid–Bordeaux). Could you be one of my two academic referees? The letter is needed only if I am shortlisted (likely Feb–Apr 2027); the system emails you an upload link; 1–2 pages, English, on letterhead, signed and stamped. I have a short reference note on the programme and the work you saw me do, which I'll share if you agree. Specific observations matter most to the committee; please write entirely in your own words and assessment. Thank you, Sir.

---

## Deliverable B — Detailed LOR guidance for professors

*To the referee: this document is background prepared by the applicant. Everything marked "verified" comes from his CV, publications or code; "interpretation" is his reading of the evidence; "confirm" means only you can say whether you observed it. Please describe only what you saw or can vouch for, and feel free to ignore any part of this.*

**IPCVai in one paragraph (for the referee).** A 120-ECTS Erasmus Mundus master's across PPKE Budapest, UAM Madrid and the University of Bordeaux, selecting about 25 students from 1,600+ applicants. Semester 1: image processing algorithms, deep-learning fundamentals, sensor fusion and tracking, and a tutored-R&D method course (reading papers, reproducing results, formulating questions, writing reports). Semester 2 (Madrid): deep learning for visual signals, image–text representation learning, multi-camera vision, HPC for deep learning. Semester 3 (Bordeaux): explainable AI for images, computer vision under limited data and compute, image acquisition/reconstruction/inverse problems, AI and sustainability. Semester 4: research or industry internship and thesis. Stated outcomes include "detailed understanding of the results of AI methods in computer vision", trustworthy and green computing, and proposing new algorithms. A letter helps most when it shows the applicant has already done research of this kind and can work in a three-country, research-driven cohort.

### 1. Introduction of the recommender and relationship with the student
- *Communicate:* in the first paragraph, two or three sentences about **yourself** before anything about Ali: your position and department; your research field and one or two concrete markers of standing in computer vision (years in the field, main topics, number of papers or the venues you publish in, projects or labs you lead, how many students you have supervised). Then: how long and in what capacity you have known him, and which activities let you judge him. Selection committees weigh a letter by who signs it; a reader who does not know FAST-NUCES or MBZUAI needs this to calibrate everything that follows.
- *Evidence (each referee supplies their own):*
  - **Syed Bilal Ahsan** — supervisor of the SPADE final-year project (Aug 2025 – Jun 2026, team of three), co-author of the ECCV 2026 U&ME workshop paper, arranged both the MBZUAI collaboration and the GPU laptop. He should add his own research record.
  - **Dr Muhammad Zaigham Zaheer (MBZUAI)** — co-author of the ECCV 2026 U&ME paper; has worked with Ali remotely since August 2024 on the video anomaly detection survey (300+ papers). He should add his own research record (anomaly detection, computer vision) and venues.
- *Why it matters:* IPCVai asks for "academic/scientific persons who know your performance and character". Credibility comes from stating both the referee's standing and the capacity precisely.
- *Example (Bilal Ahsan):* "I am [title] in the Department of [—] at FAST-NUCES Karachi, where I have worked on [area] for [n] years and have supervised [n] final-year projects. I supervised Syed Ali Ahmed's final-year project on industrial anomaly detection from August 2025 to June 2026 and co-authored with him a paper accepted at the ECCV 2026 U&ME workshop, so I have seen his work weekly for about a year, first as supervisor and then as co-author."
- *Example (Dr Zaheer):* "I am [position] at the Mohamed bin Zayed University of Artificial Intelligence, where my research concerns [anomaly detection / video understanding — his own wording], published at [venues]. Since August 2024 I have worked with Syed Ali Ahmed, remotely, on a survey of a decade of video anomaly detection research, and I am a co-author of his ECCV 2026 workshop paper on cross-domain machine unlearning. My view of him therefore comes from two years of written exchanges, drafts and meetings rather than from a classroom."

**What each referee can personally speak to (and should not claim).**

| | Syed Bilal Ahsan | Dr Zaigham Zaheer |
|---|---|---|
| Observed directly | FYP (SPADE) design decisions, team leadership of three, defence; ECCV paper from idea to camera-ready; the compute problem and the borrowed RTX 4050 laptop; deadlines Aug 2025 – Jun 2026; coursework at FAST if he taught him | Survey work: literature coverage (300+ papers), how Ali organises and critiques prior work, reliability of remote written collaboration over two years; ECCV paper as co-author (method, experiments, writing); how Ali responds to critique from a senior researcher |
| Knows from documents only | Bytecorp industry work, societies | FAST grades, FYP details, Bytecorp, societies |
| Should not claim | Supervising the survey | Supervising the FYP or observing the laptop episode first-hand (he may report it as told by Ali/Bilal Ahsan, labelled as such) |

### 2. Academic performance and intellectual ability
- *Communicate:* measurable standing, and one observed example of how he reasons.
- *Evidence (verified):* CGPA 3.65/4.00, Cum Laude; 8th of 101 (top 8%); Gold Medal 7th semester, Bronze Medal 4th; Dean's List ×5, Rector's List ×1; A+ in Computer Vision, Generative AI, Programming for AI, NLP; A in ANN and ML Theory. *Confirm:* what he did in your course that stood out (a project, an exam question, a question he asked).
- *Why it matters:* the FAQ asks for "excellent grades and other study results"; top-8% ranking is concrete.
- *Example:* "He graduated eighth of 101 in BS Artificial Intelligence with a CGPA of 3.65/4.00 and A+ grades in Computer Vision and Generative AI. In my Computer Vision course [confirm] he was one of two students who [specific thing]."

### 3. Relevant technical skills and practical achievements
- *Communicate:* which tools and architectures he used, on what, with what result — not a list of keywords.
- *Evidence (verified):* PyTorch, OpenCV, scikit-learn, Docker/Git; frozen BLIP-2 ViT-G + trainable Q-Former (SPADE); energy-based models, DINOv2 features, PCA subspace weighting (ECCV); YOLOv8, BoT-SORT, person re-ID, ALPR, RT-DETR benchmarking, 3 → 6 streams at 3 FPS (Bytecorp); 2D-FFT and wavelet/bilateral filters (SPADE, text2filter). Results: 0.967/0.952 AUROC on MVTec AD (+5.2/+2.6 over baseline); CIFAR-100 forget-class accuracy 61% → 1% at ~87% utility.
- *Why it matters:* maps directly to UAM's deep-learning-for-vision and multi-camera courses and to PPKE's image-processing course (Fourier-domain filtering).
- *Example:* "Rather than fine-tune a backbone he could not afford to train, he kept the BLIP-2 ViT-G encoder and the language model frozen and trained only a Q-Former and a small scoring head, then added a frequency-domain descriptor stream; the combination reached 0.967 image-level AUROC on MVTec AD, 5.2 points above the ViT-plus-Mahalanobis baseline we started from."

### 4. Research aptitude and independent thinking
- *Communicate:* how he finds problems, reads, designs experiments, and reacts to negative results.
- *Evidence (verified):* 300+ papers analysed for the video anomaly detection survey; the ECCV paper's central finding is an observation about spillover (class removal transfers across domains and damages the nearest semantic neighbour) that prior work "overlooks or actively suppresses" — i.e. he noticed something others filtered out and turned it into a controllable quantity; membership-inference AUC 0.496 reported as a check that forgetting is real; five-seed ablations against six loss variants in the IEEE paper. *Confirm:* who proposed the energy-magnitude idea; what he first tried that did not work; how he responded when you questioned a result.
- *Why it matters:* the semester-1 tutored-R&D course and the thesis semester need exactly these habits.
- *Example:* "The paper's main contribution began as an anomaly in his own tables: forgetting a class on one DomainNet domain was removing it everywhere. Instead of treating this as noise, he [confirm: built the per-class energy diagnostic / proposed the subspace weighting] so that the effect could be measured and steered."

### 5. Relevant computer vision and image processing projects
- *Communicate:* two or three projects in depth; omit the rest.
- *Evidence (verified):* SPADE (FYP, group leader of three, supervised by Syed Bilal Ahsan); ECCV unlearning paper (first author); Bytecorp multi-camera tracking; video anomaly detection survey with MBZUAI. See Part 3 table for the course mapping.
- *Why it matters:* IPCVai's own words: surveillance, industrial control, public health; multi-camera video; trustworthy AI.
- *Example:* "His industry work at Bytecorp — detection, cross-camera re-identification and plate recognition over six concurrent streams at 3 frames per second — is a smaller version of the collaborative multi-camera analysis taught in Madrid; he arrived at the 3 FPS operating point by measuring the throughput–accuracy trade-off, not by guessing."

### 6. Problem-solving and ability to overcome research constraints
- *Communicate:* a real constraint, what he did about it, and the outcome. Keep it short and factual; the facts carry the point.
- *Evidence (confirmed by Ali; Bilal Ahsan observed it, Dr Zaheer may know it second-hand):* the group had no research GPU. Ali wanted a strong computer-vision paper before graduating. Bilal Ahsan asked his former office to lend a GPU laptop; it came with an RTX 4050, a low-tier mobile GPU. The whole cross-domain unlearning study — CIFAR-10/100 and DomainNet, six domains — was run on that laptop, submitted before the deadline, and accepted at the ECCV 2026 U&ME workshop. Verified design choices consistent with scarce compute: frozen pretrained features (DINOv2) rather than end-to-end training; frozen backbones with a small trainable module (SPADE); synthetic anomalies instead of labelled data.
- *Why it matters:* Bordeaux's Advanced Topics course is about vision under limited data and compute; the learning outcomes include deployment on low-resource architectures. A student who produced an ECCV workshop paper on a laptop GPU has already practised that discipline.
- *Example (Bilal Ahsan):* "We had no GPU to give him. He was determined to have a strong vision paper before graduating, so I asked my former office to lend us a laptop; it had an RTX 4050, nothing more. Every experiment in the paper — CIFAR-10, CIFAR-100 and all six DomainNet domains — was run on that machine, and the submission went in on time. I mention this not as hardship but as evidence of how he works: he scoped the method to what he could actually run and still delivered a result the reviewers accepted."
- *Example (Dr Zaheer):* "I understand from my co-author that the experiments were run on a borrowed laptop GPU; what I saw directly was that the experimental plan was scoped carefully enough that the results never had to be walked back."

### 7. Work ethic, deadlines and handling pressure
- *Communicate:* a period where several commitments overlapped and what he delivered.
- *Evidence (verified):* Aug 2025 – Jun 2026 he simultaneously led the FYP, held the Bytecorp part-time role, headed ACM-AI, and produced the ECCV submission; from Aug 2026 he held a full-time AI Engineer role at Wavetec while finishing the Bytecorp project (dates overlap on the CV; confirm). *Confirm:* whether he met your FYP milestones and the paper deadline, and how drafts arrived.
- *Example:* "In the spring of 2026 he was finishing the FYP, working part-time on a deployed tracking system and preparing the workshop submission; [confirm: every milestone / the camera-ready] arrived on time, and the revisions I asked for were returned within [days]."

### 8. Communication, teamwork and leadership
- *Communicate:* what kind of communication you observed (written drafts, presentations, meetings) and how he led.
- *Evidence (verified):* first and corresponding author on two papers (writing, handling co-authors); FYP group leader of three; Head of the ACM-AI executive committee (workshops, competitions, school outreach); three-year rise to Head of the Public Speaking House; led inter-collegiate debating teams; FAST MUN winner and Outstanding Diplomat. *Confirm:* quality of his FYP defence/presentation; how he divided work in the team.
- *Why it matters:* IPCVai lists writing and presentation, project management and intercultural work (paired projects, buddy system) as outcomes.
- *Example:* "His writing needed little editing: the ECCV draft he sent me [confirm] already had the ablation table and the limitations paragraph. As group leader of the three-person FYP team he [confirm: assigned the frequency-stream and the annealing schedule to his teammates and kept the Q-Former integration for himself]."

### 9. Personal strengths and areas for further development
- *Communicate:* one or two genuine strengths and one honest area still developing, with how he takes feedback.
- *Evidence (interpretation):* strengths — builds on foundation models economically; connects classical signal processing with learned features; literature breadth. Plausible development areas, to be confirmed by you: formal mathematics of imaging (no coursework in inverse problems or 3D geometry); tendency to take on too many parallel projects; [any writing or rigour point you corrected]. Do not invent weaknesses.
- *Example:* "His exposure to acquisition physics and 3D reconstruction is limited, which is precisely what the Bordeaux semester supplies; when I pointed out [confirm] that his first evaluation lacked seeds, the next version carried five."

### 10. International academic adaptability
- *Evidence (verified):* two-year remote collaboration with an MBZUAI (UAE) researcher; co-authors at the Islamic University of Madinah (IEEE paper); English C2, German A1–A2; led outreach to schools; worked in a multinational company (Wavetec). *Confirm:* how he handled remote meetings and asynchronous feedback across institutions.
- *Example:* "He has already worked for two years with a researcher in Abu Dhabi he has never met in person, keeping the survey moving through written updates; moving between Budapest, Madrid and Bordeaux will not be his first experience of working across institutions."

### 11. Specific suitability for Erasmus Mundus IPCVai
- Draw on Part 3: SPADE → Madrid's vision-language and transfer courses and Bordeaux's explainability course; ECCV unlearning → trustworthy AI and XAII; Bytecorp → Vision for Multiple or Moving Cameras and HPC for deep learning; survey → tutored-R&D course; gaps (acquisition/reconstruction, formal explainability, compression) → what he will gain.
- *Example:* "What he lacks — imaging physics, multi-camera geometry, a systematic treatment of explanation methods — is exactly the Bordeaux and Madrid content; what he brings — a first-author ECCV workshop paper on trustworthy vision models and a deployed multi-camera system — is what the programme says it wants to build on."

### 12. Future research potential and contribution to Pakistan
- *Evidence (Part 4):* university compute is thin and concentrated; national AI centres (NCAI, Sino-Pak Centre) exist with computer-vision mandates; graduate expertise in the imaging chain is scarce. State as opinion.
- *Example:* "Pakistan now has national AI centres with computer-vision mandates but few people trained end-to-end from acquisition to explainable deployment, and university access to research compute remains limited; a graduate of this programme who returns to teach or collaborate would fill a real gap."

### 13. Final recommendation and endorsement
- Say plainly whether you recommend him, for what, and how he compares with students you have supervised (give the denominator).
- *Example:* "Of the [n] final-year students I have supervised, he is among the [two or three] I would expect to complete a research master's with a publishable thesis; I recommend him for IPCVai without reservation."

---

## Deliverable C — Mini-template (structure only)

1. **Who is recommending.** "I am [title], [department], FAST-NUCES, working on [area]; I have supervised [n] final-year projects over [years]."
2. **How I know him.** "I supervised Ali's final-year project (SPADE, Aug 2025 – Jun 2026) and co-authored his ECCV 2026 U&ME workshop paper; I also introduced him to Dr Zaigham Zaheer at MBZUAI."
3. **Academic strength.** "He finished 8th of 101 (CGPA 3.65, Cum Laude, gold and bronze medals) with A+ in Computer Vision and Generative AI."
4. **Projects that show the relevant skills.** "In SPADE he bridged a frozen BLIP-2 encoder to a frozen LLM with a trainable Q-Former and a 2D-FFT stream, reaching 0.967/0.952 AUROC on MVTec AD. At Bytecorp he ran detection, re-identification and plate recognition over six camera streams at 3 FPS."
5. **How he approaches research and hard problems.** "The ECCV paper grew from his noticing that forgetting a class in one DomainNet domain erased it in all of them; he made the effect measurable and steerable — and ran every experiment on a borrowed laptop with an RTX 4050, because that was the only GPU we could get, and still met the deadline."
6. **Fit for IPCVai.** "His work already touches vision-language transfer, multi-camera video and trustworthy AI; IPCVai's reconstruction, explainability and resource-constrained vision courses are the pieces he does not yet have."
7. **Potential.** "He is among the [n] strongest of the [m] students I have supervised and the most likely to publish from a master's thesis."
8. **Recommendation.** "I recommend him for admission and for an Erasmus Mundus scholarship without reservation."

---

## Deliverable D — Evidence bank

Legend: **V** = verified in CV/portfolio/paper source; **I** = reasonable interpretation; **C** = needs confirmation from Ali or the professor.

| Attribute | Specific evidence | Project / experience | Technologies / methods | Measurable achievement | IPCVai relevance | Status |
|---|---|---|---|---|---|---|
| Academic standing | 8th of 101, CGPA 3.65, Cum Laude, Gold (7th sem) and Bronze (4th sem) medals, Dean's List ×5, Rector's List ×1 | BS AI, FAST-NUCES 2022–26 | — | Top 8% of cohort | "Excellent grades and other study results" (FAQ) | V |
| CV coursework | A+ Computer Vision, Generative AI, Programming for AI, NLP; A ANN, ML Theory | Transcript | — | — | Prerequisites for semester 1–2 courses | V |
| Foundation-model adaptation | Frozen BLIP-2 ViT-G + frozen LLM, trainable Q-Former and scoring head only | SPADE (FYP) | BLIP-2, Q-Former, PyTorch | 0.967 image / 0.952 pixel AUROC, 13 MVTec AD categories | DL for Visual Signal Processing I; DL for CV 2 (image–text) | V |
| Classical + learned fusion | Mahalanobis scoring in ViT feature space fused with 2D-FFT frequency descriptor | SPADE | 2D-FFT, Mahalanobis distance | +5.2 / +2.6 points over ViT+Mahalanobis baseline | Basic Image Processing Algorithms (Fourier-domain) | V |
| Attention focusing | Hybrid Patch Annealing: iterative patch pruning with dual power-law schedule | SPADE | Cross-attention, scheduling | Part of the +5.2 gain (not isolated) | Advanced Topics (limited data) | V (gain attribution I) |
| Label-free training | Synthetic patch-level anomalies, no manual labels | SPADE | Synthetic data generation | — | Advanced Topics; "proposing innovative algorithms" | V |
| Explanation generation | Frozen LLM converts refined query embeddings into natural-language defect explanations | SPADE (portfolio) | LLM decoding from visual queries | — | XAII; DL for CV 2 interpretability | V (quality C) |
| SOTA claim | State of the art on 8 of 13 MVTec AD categories | SPADE (portfolio) | — | 8/13 | — | C (manuscript in preparation) |
| Team leadership | Group leader, team of three | SPADE | — | — | Project management outcome | V (division of work C) |
| Trustworthy AI research | Label-conditioned EBM with energy-magnitude regularisation; forgetting observable per class | ECCV 2026 U&ME paper | Energy-based models, DINOv2, PCA | CIFAR-100: 61% → 1% at ~87% utility; CIFAR-10: 100% forgetting, 98.5% utility, MIA AUC 0.496 | DL for CV 2 (reliability, EU AI Act); AI and Sustainability | V |
| Scientific observation | Class removal transfers across visual domains; damage concentrates on nearest semantic neighbour | ECCV paper | DomainNet evaluation | 96–100% forgetting, 84–99% carry-over | "Detailed understanding of the results of AI methods" | V (who noticed it first: C) |
| Handling compute limits | No research GPU in the group; supervisor borrowed a laptop with an RTX 4050 from his former office; all experiments run on it | ECCV paper | Frozen DINOv2 features, EBM, PCA subspace weighting | Full study (CIFAR-10/100, six DomainNet domains) completed before the deadline; paper accepted | Advanced Topics (computational constraints); low-resource deployment outcome | Confirmed by Ali 15 Nov 2026; Bilal Ahsan observed; Dr Zaheer second-hand |
| First-author writing | First and corresponding author on ECCV and IEEE OJCS papers | Two papers | — | ECCV accepted; OJCS under review | Writing and presentation outcome | V |
| Experimental rigour | Five-seed ablation against weighted-CE, ADASYN, centre loss; six loss variants | IEEE OJCS paper | PyTorch, RTX 4090 | 99.2% acc, 98.7% F1 on EMSCAD (4.8% fraud) | Tutored R&D (scientific report) | V (figures from portfolio/paper source) |
| Multi-camera vision | Detection, tracking, re-ID, ALPR over concurrent streams; RT-DETR vs YOLOv8 evaluation | Bytecorp (Aug 2025 – Nov 2026) | YOLOv8, BoT-SORT, re-ID, RT-DETR | 3 → 6 streams at 3 FPS with maintained detection/re-ID performance | Vision for Multiple or Moving Cameras; Sensor Fusion (tracking); HPC for DL | V |
| Spatial analytics | Occupancy heatmaps from trajectories | Bytecorp | — | — | Video understanding (VPULab) | V |
| Literature breadth | 300+ papers analysed | Video anomaly detection survey with Dr Zaigham Zaheer (MBZUAI) | Systematic review | Survey in preparation | Intro to Tutored R&D | V |
| Remote international collaboration | Two years remote with MBZUAI researcher; co-authors at Islamic Univ. of Madinah | Survey; IEEE paper | — | — | Intercultural outcome; three-country mobility | V |
| Tool building | Natural-language-to-filter library | text2filter (PyPI) | Gaussian, median, bilateral, wavelet, cartoon filters; PyTorch, OpenCV | Published package | Basic Image Processing | V |
| Delivery under deadlines | Forecast error ~30% → 14% wMAPE | Wavetec (Aug 2026 –) | Time-series pipelines | 16-point reduction | Transferable only | V |
| Leadership (societies) | Head, ACM-AI exec committee; Head, Public Speaking House (3-year rise); led debating teams; MUN winner + Outstanding Diplomat | FAST-NUCES 2022–26 | — | — | Presentation, project management | V (team sizes C) |
| Inverse problems | Co-author 4 of 6 | Hydra3D (AAAI 2027 abstract) | Physics-matched activations, feasibility projection | Abstract submitted | Acquisition, Reconstruction and Medical Imaging | V (minor) |
| Languages | English C2 (IELTS 8.5 claimed, certificate not in files); German A1–A2 | CV | — | — | B2 requirement; Budapest/Madrid/Bordeaux | V / C |

---

## Deliverable E — Programme-specific argument (the case the referee is making)

1. **Strongest existing competencies.** (a) Adapting vision-language foundation models with small trainable modules under scarce supervision (SPADE). (b) Combining classical signal processing with learned representations (2D-FFT + ViT features; text2filter). (c) Trustworthy-AI research on vision models with a first-author ECCV workshop paper (unlearning, cross-domain generalisation, membership-inference checks). (d) Applied multi-camera video analysis in production (detection, re-ID, ALPR, throughput tuning). (e) Literature fluency (300+ papers) and experimental rigour (seeded ablations).
2. **Most relevant contributions.** SPADE; the ECCV 2026 U&ME paper; the Bytecorp tracking system; the MBZUAI survey.
3. **IPCVai courses and research areas these build on.** Deep Learning for Visual Signal Processing I and Deep Learning for CV 2 (UAM) — transfer and image–text learning; Vision for Multiple or Moving Cameras and Multimodal Sensor Fusion — tracking; Basic Image Processing Algorithms — frequency-domain methods; XAII and AI & Sustainability (UBx) — explainability and trustworthy AI; Advanced Topics in CV — limited data and compute; VPULab (surveillance/video), LaBRI Image and Sound, Jedlik Laboratories.
4. **What he would gain.** Imaging physics, reconstruction and inverse problems; multi-camera geometry and estimation theory; explanation methods and their evaluation as a discipline; compression/quantisation and energy accounting; a supervised research internship with partners such as Nokia Bell Labs Spain, Vicomtech or LaBRI; experience of three research systems.
5. **Long-term fit.** His stated interests are computer vision, trustworthy AI and anomaly detection; the programme's trustworthy-AI, surveillance and industrial-inspection emphasis matches them, and the thesis semester is the natural route to a PhD in explainable or robust visual AI — or to building that capacity in Pakistan, where graduate training across the imaging chain and research compute are both scarce (Part 4).

---

## Deliverable F — SIMULATED letter of recommendation (draft for private review only)

> **SIMULATED DRAFT.** Written by the applicant's assistant from the perspective of Syed Bilal Ahsan as a writing reference. It is not an authentic letter, not an endorsement, and has not been seen or approved by him. Bracketed items are unknown and must be supplied or deleted by him. He must independently review, correct and authorise anything issued in his name.

[Institutional letterhead]

To the IPCVai Selection Committee

Re: Syed Ali Ahmed — Erasmus Mundus Joint Master in AI for Image Processing and Computer Vision, 2027–2029

I am [title and position], [department], National University of Computer and Emerging Sciences (FAST-NUCES), Karachi. I have worked in [research area, e.g. computer vision / anomaly detection] for [n] years, [one line on his own publications, venues or projects], and have supervised [n] final-year projects over [years]. I supervised Syed Ali Ahmed's final-year project from August 2025 to June 2026 and co-authored with him a paper accepted at the U&ME workshop of ECCV 2026. I also introduced him to Dr Muhammad Zaigham Zaheer at MBZUAI, with whom he has been co-authoring a survey since 2024. I have therefore watched his work closely for about two years, first as a supervisor and then as a colleague.

Ali graduated eighth of 101 students in BS Artificial Intelligence with a CGPA of 3.65/4.00, Cum Laude, with gold and bronze medals in individual semesters and A+ grades in Computer Vision and Generative AI. Those numbers were my first reason to accept him; what follows is why I would accept him again.

His final-year project, SPADE, set out to detect industrial defects without manually labelled defect data. He led a team of three. The design decision that defined the project was his: rather than fine-tune a large backbone, he kept the BLIP-2 ViT-G encoder and a language model frozen and trained only a Q-Former and a small scoring head between them, so that the whole system could be trained on the modest hardware available to us. He then added two things that a less careful student would not have thought to combine: an iterative patch-pruning schedule that pushes the Q-Former's cross-attention towards suspicious regions, and a frequency-domain descriptor computed by 2D-FFT alongside the Mahalanobis score in feature space. On thirteen MVTec AD categories the system reached 0.967 image-level and 0.952 pixel-level AUROC, 5.2 and 2.6 points above the ViT-plus-Mahalanobis baseline we began from. I note the baseline because he insisted on reporting it; he was more interested in where the gain came from than in the headline figure. [Confirm: a sentence on how he divided the work among his two teammates and on the quality of the defence.]

The ECCV paper began as a side question from that project: if a model must forget a class, what happens to everything near it? Working with label-conditioned energy-based models, he proposed regularising the energy magnitude so that forgetting could be read off per class rather than inferred from accuracy. The result that made the paper was an observation in his own tables. Erasing a class on one DomainNet domain removed it from every other domain, and the collateral damage landed on the nearest semantic neighbour. Earlier unlearning work had treated this spillover as noise to be suppressed; he treated it as a quantity to be measured and then controlled, using DINOv2 features and a PCA subspace weighting to steer it. The final experiments show 96–100% forgetting on the target domain with 84–99% carry-over to domains the method never saw, and on CIFAR-10 complete forgetting of each class at 98.5% mean retained utility, with a membership-inference AUC of 0.496, indistinguishable from chance. He wrote the paper as first and corresponding author; the draft I received already contained the ablations and a limitations paragraph.

I should say what this was done on. Our group has no research GPU. Ali had told me early that he wanted a strong computer-vision paper before he graduated, and I could see he would not get one on the machines we had, so I asked my former office to lend us a laptop. It came with an RTX 4050, a low-end mobile GPU. Every experiment in the paper, on CIFAR-10, CIFAR-100 and all six DomainNet domains, was run on that laptop, and the submission went in before the deadline. I record this not as a story of hardship but because it shows how he works: he scoped the method to what he could actually run, kept the experimental plan tight enough that nothing had to be walked back, and still produced a result the reviewers accepted.

Two further things I have observed are worth recording. First, he reads. For the survey with Dr Zaheer he analysed more than three hundred papers on video anomaly detection and organised them by supervision regime and evaluation protocol; this is why his own experiments are so rarely missing a baseline. Second, he carries load without dropping quality. Between August 2025 and June 2026 he led the project, worked part-time at Bytecorp on a deployed six-camera tracking system that combined detection, cross-camera re-identification and plate recognition at three frames per second per stream, headed our ACM-AI student chapter, and produced the workshop submission; [confirm: every milestone I set was met]. His weaknesses are those of someone who has done a great deal early: his exposure to image acquisition, reconstruction and 3D geometry is limited, and he sometimes takes on more parallel work than I would advise. When I [confirm: pointed out that his first evaluation lacked repeated seeds], the next version carried five.

I recommend him for IPCVai specifically rather than for a master's in general. The work he has done — building on vision-language foundation models, multi-camera video in production, and a first-author paper on making vision models forget reliably — sits inside the programme's own Madrid and Bordeaux syllabus on visual deep learning, multi-camera vision, explainable AI and trustworthy computing; the parts he lacks, imaging physics and reconstruction, a systematic treatment of explanation methods, and computing under hard resource limits, are the parts the programme teaches. He has already worked for two years with a collaborator in Abu Dhabi he has never met in person and with co-authors in Saudi Arabia, so three universities in two years will not be a new way of working for him. Pakistan has new national AI centres with computer-vision mandates but few people trained end-to-end from acquisition to explainable deployment; a graduate of this programme who returns to teach or keeps collaborating from abroad would be of real use.

Of the [n] students whose final-year projects I have supervised, he is among the [two or three] I would expect to complete a research master's with a publishable thesis. I recommend him for admission and for an Erasmus Mundus scholarship without reservation, and I am glad to answer any question about him.

[Name]
[Title, Department]
National University of Computer and Emerging Sciences, Karachi
[Email, phone, date, signature and institutional stamp]

---

## Part 7 — Quality-control notes

- **Programme accuracy.** All curriculum statements come from ipcv.eu course pages read on 15 Nov 2026; the courses page does not state its academic year, and syllabi exist only as PDFs not read. Confirm against the 2027–29 eMundus call documents.
- **Projects selected.** SPADE, ECCV unlearning, Bytecorp tracking, MBZUAI survey; text2filter and Hydra3D as minor supports. NLP, job-posting and forecasting work appear only as evidence of method or deadlines.
- **Individual contributions.** The letter attributes the frozen-backbone decision, the annealing schedule and the spillover observation to Ali. The CV and portfolio support his first-author/leader role but do not say which ideas were his versus co-authors'. The professor must confirm or re-attribute.
- **ECCV problem-solving.** The borrowed RTX 4050 laptop story was supplied by Ali on 15 Nov 2026 and is not in any written file; Bilal Ahsan observed it directly and should confirm the wording. Dr Zaheer should report it only as second-hand.
- **FYP identity.** Confirmed by Ali: SPADE is the FYP, per the CV.
- **Recommender voice.** Both referees' titles, departments, research records and supervision counts are placeholders; nothing biographical is invented. Each referee is asked to open with two or three sentences on their own research standing.
- **Generic language.** No "hardworking/brilliant/exceptional"; every claim is tied to a figure, a date or a bracketed confirmation.
- **Pakistan paragraph.** Phrased as the referee's opinion, supported by Part 4 sources; no statistics are asserted in the letter itself.
