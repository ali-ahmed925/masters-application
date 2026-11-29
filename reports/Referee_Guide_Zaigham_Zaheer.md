# Reference Guide for Dr Muhammad Zaigham Zaheer

Prepared by Syed Ali Ahmed, 15 November 2026. For the referee's use only.

This note is background for any reference you write for me. Everything below is factual and taken from my CV, papers and code, except where marked **[you to confirm]**, which only you can say. Our work together has been remote, so please distinguish what you observed directly (the survey, the ECCV paper, our exchanges) from what you know through my CV or through Syed Bilal Ahsan. Please write in your own words and judgement, including anything you think I still need to improve.

## Where your letter will be used

My main target is the **Erasmus Mundus Joint Master in AI for Image Processing and Computer Vision (IPCVai)**: Budapest (PPKE), Madrid (UAM) and Bordeaux, then a research or industry internship and thesis; about 25 students chosen from 1,600+ applicants. Its courses cover image processing algorithms, deep learning for images and video, image–text representation learning, multi-camera vision, explainable AI for images, computer vision under limited data and compute, and image acquisition and reconstruction. Letters are requested only at shortlisting (after 2 February 2027): 1–2 pages, English, institutional letterhead, signed and stamped; the portal emails you an upload link (please check spam).

The same letter, with a tailored paragraph, may be requested by:

| Deadline | Programme | Note |
|---|---|---|
| 30 Nov 2026 | ETH Zurich ESOP (MSc Computer Science / Data Science) | System emails you; two weeks to respond |
| 15 Dec 2026 | MBZUAI MSc | You are MBZUAI faculty; your view of fit will carry weight |
| 15 Dec 2026 | UBC, Alberta, Saskatchewan research MSc | — |
| 3 Jan 2027 | KAUST MS | Letter within 7 days of deadline |
| 7 Jan – 5 Feb 2027 | KAIST | — |
| 2 Feb 2027 | IPCVai | Only if shortlisted |

---

## Deliverable B — Section-by-section guidance

### 1. Introduction: you and your relationship with me
- **Communicate:** two or three sentences about yourself first — your position at MBZUAI, your research in anomaly detection and computer vision, and one or two markers of standing (venues, years in the field, students or projects). A committee reading a letter from MBZUAI will weigh it by your record. Then how and since when you have known me.
- **Evidence:** we have worked together remotely since August 2024 on a survey of a decade of video anomaly detection research (2016–2026), arranged through Syed Bilal Ahsan; you are a co-author of my first-author ECCV 2026 U&ME workshop paper.
- **Example:** "I am [position] at the Mohamed bin Zayed University of Artificial Intelligence, where my research concerns [your wording], published at [venues]. Since August 2024 I have worked with Syed Ali Ahmed, remotely, on a survey of a decade of video anomaly detection research, and I am a co-author of his ECCV 2026 workshop paper on cross-domain machine unlearning. My view of him comes from two years of drafts, written exchanges and meetings rather than from a classroom."

### 2. Command of the literature: the video anomaly detection survey
- **Evidence:** I have reviewed and analysed more than 300 peer-reviewed papers across unsupervised, semi-supervised and deep-learning approaches, benchmark datasets and evaluation protocols. The survey is in preparation. **[you to confirm]** how I organised the material, the quality of my summaries, whether I identified gaps or inconsistencies in evaluation, how I responded to your structural comments.
- **Why it matters for IPCVai:** the first-semester course "Introduction to Tutored Research and Development" trains exactly this — reading and summarising papers, reproducing results, formulating research questions, writing reports — and surveillance video analysis is a core research area of the Madrid partner (UAM's Video Processing & Understanding Lab).
- **Example:** "For our survey he has read and organised more than three hundred papers by supervision regime, dataset and evaluation protocol. [One concrete thing you saw: a gap he spotted, an inconsistency in reported metrics he flagged.] Few students arrive at a master's with this breadth."

### 3. Research contribution: the ECCV 2026 workshop paper
- **Evidence:** first and corresponding author of "Cross-Domain Generalization in Machine Unlearning via Label-Conditioned Energy Magnitude Regularization" (with Syed Bilal Ahsan and you). A label-conditioned energy-based model with energy-magnitude regularisation makes per-class forgetting directly observable. Central finding: erasing a class in one visual domain removes it from every other domain, with residual damage concentrated on the nearest semantic neighbour; DINOv2/PCA subspace weighting turns the spillover into a control. Results: CIFAR-100 forget-class accuracy 61% → 1% at about 87% utility; CIFAR-10 complete forgetting of each class at 98.5% mean utility with membership-inference AUC 0.496; DomainNet 96–100% forgetting with 84–99% carry-over to unseen domains. **[you to confirm]** your view of my role in the method, experiments and writing.
- **Why it matters:** trustworthy and reliable vision models are explicit IPCVai themes (Madrid's deep-learning course covers reliability and the EU AI Act; Bordeaux teaches explainable AI for images).
- **Example:** "He treated the cross-domain spillover that earlier unlearning work suppressed as something to measure and control. That instinct — to investigate what the model is actually doing rather than chase a headline number — is what I look for in a research student."

### 4. Working under constraints
- **Evidence (second-hand for you):** the experiments were run on a borrowed laptop with an RTX 4050, arranged by Syed Bilal Ahsan because the group had no research GPU, and the paper was submitted on time and accepted. Please present this as reported to you, unless you saw it directly.
- **Example:** "I understand from my co-author that every experiment ran on a borrowed laptop GPU; what I saw was an experimental plan scoped tightly enough that no result had to be walked back."

### 5. Remote collaboration and communication
- **Evidence:** two years of remote, largely written collaboration across institutions; first and corresponding author handling a multi-author manuscript. **[you to confirm]** reliability of updates, quality of writing, how I handled disagreement or critique.
- **Why it matters:** IPCVai moves students across three countries in two years and lists intercultural work, writing and presentation as outcomes.
- **Example:** "We have met only online, yet the survey has moved steadily through written updates he initiated; moving between Budapest, Madrid and Bordeaux will not be his first experience of working across institutions."

### 6. Other evidence you may cite (known through his CV, label as such)
- Academic: 8th of 101, CGPA 3.65, Cum Laude, gold and bronze medals; A+ in Computer Vision and Generative AI.
- Final-year project SPADE (supervised by Syed Bilal Ahsan): frozen BLIP-2 ViT-G + trainable Q-Former, 2D-FFT frequency stream, 0.967 / 0.952 AUROC on MVTec AD — directly related to your field.
- Industry (Bytecorp): multi-camera tracking with YOLOv8, BoT-SORT, cross-camera re-identification and plate recognition at six streams, 3 FPS — related to IPCVai's "Vision for Multiple or Moving Cameras".

### 7. Strengths and an area to develop
- **Suggested, confirm or replace:** strength — breadth in anomaly detection and the habit of examining what a model has learned. Area to develop — formal grounding in imaging physics and reconstruction, or [anything you have observed in his writing or analysis].

### 8. Fit for IPCVai (and tailoring for other programmes)
- **IPCVai:** anomaly detection and trustworthy vision models map onto the Madrid and Bordeaux courses; the programme supplies what he lacks (acquisition and reconstruction, explanation methods, multi-camera geometry) and a supervised research internship.
- **MBZUAI:** your direct knowledge of how he would fit a research group there.
- **KAUST / ETH / UBC / KAIST:** research independence and literature fluency.

### 9. Endorsement
- **Example:** "Among the students and junior collaborators I have worked with, he is in the top [x]. I recommend him without reservation."

---

## Deliverable C — Mini-template

1. **Who I am.** "I am [position] at MBZUAI; my research concerns [area], published at [venues]."
2. **How I know him.** "Since August 2024 I have worked with him remotely on a survey of video anomaly detection research, and I co-authored his ECCV 2026 U&ME workshop paper."
3. **Literature and judgement.** "He has read and organised more than three hundred papers for our survey; [one specific observation]."
4. **Research.** "In the ECCV paper he showed that forgetting a class in one visual domain removes it from all others and made that spillover controllable; CIFAR-10 complete forgetting at 98.5% utility, membership-inference AUC 0.496."
5. **Constraints (second-hand).** "I understand every experiment ran on a borrowed laptop GPU; the paper was submitted on time and accepted."
6. **Collaboration.** "Two years of remote work with reliable written updates and [how he handled critique]."
7. **Fit.** "His anomaly-detection and trustworthy-AI work is a natural base for IPCVai's video, explainability and resource-constrained vision courses."
8. **Recommendation.** "I recommend him without reservation."
