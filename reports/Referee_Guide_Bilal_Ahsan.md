# Reference Guide for Syed Bilal Ahsan

Prepared by Syed Ali Ahmed, 15 November 2026. For the referee's use only.

This note is background for any reference you write for me. Everything below is factual and taken from my CV, papers and code, except where marked **[you to confirm]**, which only you can say. Please describe only what you saw or can vouch for, in your own words and judgement, including anything you think I still need to improve. Specific observations carry far more weight with selection committees than general praise.

## Where your letter will be used

My main target is the **Erasmus Mundus Joint Master in AI for Image Processing and Computer Vision (IPCVai)**: Budapest (PPKE), Madrid (UAM) and Bordeaux, then a research or industry internship and thesis; about 25 students chosen from 1,600+ applicants. Its courses cover image processing algorithms, deep learning for images and video, image–text representation learning, multi-camera vision, explainable AI for images, computer vision under limited data and compute, and image acquisition and reconstruction. Letters are requested only at shortlisting (after 2 February 2027): 1–2 pages, English, institutional letterhead, signed and stamped; the portal emails you an upload link (please check spam).

The same letter, with a tailored paragraph, may be requested by:

| Deadline | Programme | Note |
|---|---|---|
| 30 Nov 2026 | ETH Zurich ESOP (MSc Computer Science / Data Science) | System emails you; two weeks to respond |
| 8 Dec 2026 | Commonwealth Shared Scholarship (UK MSc) | Signed reference |
| 15 Dec 2026 | MBZUAI MSc; UBC, Alberta, Saskatchewan research MSc | — |
| 3 Jan 2027 | KAUST MS | Letter within 7 days of deadline |
| 11–17 Jan 2027 | Erasmus Mundus DEAI, EDISS, EMILDAI | — |
| 7 Jan – 5 Feb 2027 | KAIST | — |
| 2 Feb 2027 | IPCVai | Only if shortlisted |

---

## Deliverable B — Section-by-section guidance

### 1. Introduction: you and your relationship with me
- **Communicate:** two or three sentences about yourself first — position and department at FAST-NUCES, your research field and years in it, and one or two markers of standing (publications, venues, projects, number of final-year projects supervised). Committees weigh a letter by who signs it. Then the capacities in which you know me.
- **Evidence:** you supervised my final-year project, SPADE (August 2025 – June 2026, team of three, I was group leader); you co-authored the ECCV 2026 U&ME workshop paper; you arranged my collaboration with Dr Zaigham Zaheer at MBZUAI; you arranged the GPU laptop on which the ECCV experiments were run.
- **Example:** "I am [title] in the Department of [—] at FAST-NUCES Karachi, where I have worked on [area] for [n] years and supervised [n] final-year projects. I supervised Syed Ali Ahmed's final-year project on industrial anomaly detection from August 2025 to June 2026 and co-authored with him a paper accepted at the ECCV 2026 U&ME workshop, so I have seen his work weekly for about a year, first as supervisor and then as co-author."

### 2. Academic performance
- **Evidence:** CGPA 3.65/4.00, Cum Laude; ranked 8th of 101 (top 8%); Gold Medal (7th semester), Bronze Medal (4th semester); Dean's List five times, Rector's List once; A+ in Computer Vision, Generative AI, Programming for AI and NLP; A in Artificial Neural Networks and Machine Learning. **[you to confirm]** any course you taught me and what stood out.
- **Example:** "He graduated eighth of 101 in BS Artificial Intelligence with A+ grades in Computer Vision and Generative AI, and the grades match what I saw in his project work."

### 3. Technical skills shown in the final-year project (SPADE)
- **Evidence:** industrial defect detection without manually labelled defects. A frozen BLIP-2 ViT-G encoder and a frozen language model, bridged by a trainable Q-Former; only the Q-Former and a light scoring head were trained. Hybrid Patch Annealing, an iterative patch-pruning schedule that concentrates the Q-Former's cross-attention on suspicious regions. Mahalanobis scoring in ViT feature space fused with a 2D-FFT frequency-domain stream. Synthetic patch-level anomalies for training. The language model turns the refined query embeddings into natural-language defect explanations. Result: 0.967 image-level and 0.952 pixel-level mean AUROC over 13 MVTec AD categories, +5.2 and +2.6 points over the ViT-plus-Mahalanobis baseline. Code on GitHub; manuscript in preparation.
- **Why it matters for IPCVai:** foundation-model adaptation and image–text learning (Madrid semester), Fourier-domain image processing (Budapest semester), explaining a vision model's output (Bordeaux XAI course).
- **[you to confirm]:** which design decisions were mine; how I divided work in the team of three; quality of the defence.
- **Example:** "Rather than fine-tune a backbone the group could not afford to train, he kept the BLIP-2 encoder and the language model frozen and trained only a Q-Former and a small scoring head, then added a frequency-domain descriptor alongside the feature-space score; together these reached 0.967 image-level AUROC on MVTec AD, 5.2 points above the baseline we started from. He insisted on reporting that baseline."

### 4. Research aptitude: the ECCV 2026 workshop paper
- **Evidence:** first and corresponding author of "Cross-Domain Generalization in Machine Unlearning via Label-Conditioned Energy Magnitude Regularization" (with you and Dr Zaheer). A label-conditioned energy-based model with energy-magnitude regularisation, so that forgetting of each class can be observed directly. The central finding: erasing a class in one visual domain removes it from every other domain, and the residual damage lands on the nearest semantic neighbour — an effect prior work overlooked or suppressed. DINOv2/PCA subspace weighting turns that spillover into a control. Results: CIFAR-100 forget-class accuracy from 61% to 1% at about 87% retained utility; CIFAR-10 complete forgetting of each class at 98.5% mean utility with membership-inference AUC 0.496 (chance level); DomainNet 96–100% forgetting with 84–99% carry-over to unseen domains.
- **Why it matters:** trustworthy and reliable vision models are explicit IPCVai themes; this is research method, not only a result.
- **[you to confirm]:** who proposed the energy-magnitude idea; what I tried first that failed; how I reacted when you questioned results.
- **Example:** "The paper's contribution began as an anomaly in his own tables: forgetting a class on one DomainNet domain was removing it everywhere. Instead of treating it as noise he made it measurable, and then steerable."

### 5. Working under constraints: the borrowed RTX 4050 laptop
- **Evidence:** the group had no research GPU. I wanted a strong vision paper before graduating, so you asked your former office to lend a laptop; it had an RTX 4050, a low-end mobile GPU. Every experiment in the paper (CIFAR-10, CIFAR-100, six DomainNet domains) ran on it, the submission went in before the deadline, and it was accepted. The method uses frozen pretrained features (DINOv2) rather than end-to-end training. Keep this short and factual.
- **Why it matters:** IPCVai's Bordeaux course "Advanced topics in computer vision" is about vision under limited data and compute, and the programme's outcomes include deployment on low-resource hardware.
- **Example:** "We had no GPU to give him. He wanted a strong vision paper before graduating, so I asked my former office to lend us a laptop; it had an RTX 4050, nothing more. Every experiment in the paper ran on that machine and the submission went in on time. He scoped the method to what he could actually run and still delivered a result the reviewers accepted."

### 6. Deadlines and parallel responsibilities
- **Evidence:** between August 2025 and June 2026 I led the FYP, worked part-time at Bytecorp on a deployed multi-camera tracking system, headed the ACM-AI executive committee, and prepared the ECCV submission. **[you to confirm]** whether FYP milestones and revision requests were met on time.
- **Example:** "In spring 2026 he was finishing the project, working part-time on a deployed tracking system and preparing the workshop paper; [every milestone I set was met]."

### 7. Communication, teamwork and leadership
- **Evidence:** FYP group leader (team of three); first and corresponding author on two papers; Head of the ACM-AI executive committee (workshops, competitions, school outreach); Head of the Public Speaking House, The Literary Club (member to head over three years, led debating teams); FAST MUN winner and Outstanding Diplomat. **[you to confirm]** quality of drafts and presentations you saw.
- **Example:** "The draft he sent me already had the ablation table and a limitations paragraph; as group leader he [divided the work as follows]."

### 8. Strengths and an area to develop
- **Suggested, confirm or replace:** strength — builds economically on foundation models and connects classical signal processing with learned features. Area to develop — limited exposure to image acquisition, reconstruction and 3D geometry (exactly what IPCVai's Bordeaux semester teaches), and a tendency to take on several projects at once. Please do not include a weakness you have not observed.
- **Example:** "His exposure to imaging physics and 3D reconstruction is limited, which is what the Bordeaux semester supplies; when I pointed out [a gap], the next version fixed it."

### 9. International adaptability
- **Evidence:** two years of remote collaboration with Dr Zaheer in Abu Dhabi, arranged through you; a co-author at the Islamic University of Madinah on another paper; English C2, German A1–A2.
- **Example:** "He has worked for two years with a researcher in Abu Dhabi he has met only online; three universities in two years will not be a new way of working for him."

### 10. Fit for IPCVai (and tailoring for other programmes)
- **IPCVai:** what I bring — foundation-model adaptation (SPADE), a first-author ECCV workshop paper on trustworthy vision models, deployed multi-camera video (Bytecorp: YOLOv8, BoT-SORT, cross-camera re-identification, plate recognition, six streams at 3 frames per second). What I lack and the programme teaches — imaging physics and reconstruction, explanation methods as a discipline, multi-camera geometry, model compression.
- **ETH / KAUST / MBZUAI / UBC:** research independence; two first-author papers before graduating.
- **DEAI / EDISS / EMILDAI:** rigorous experimental design and data pipelines.
- **Example (IPCVai):** "What he lacks — imaging physics, multi-camera geometry, a systematic treatment of explanation methods — is the Bordeaux and Madrid content; what he brings, a first-author ECCV workshop paper on trustworthy vision models and a deployed multi-camera system, is what the programme builds on."

### 11. Future potential and Pakistan
- **Context you may use as your opinion:** Pakistan has national AI centres with computer-vision mandates, but university access to research GPUs is limited (our own laptop episode is an example) and few people are trained end-to-end from image acquisition to explainable deployment.
- **Example:** "A graduate of this programme who returns to teach, or keeps collaborating with Pakistani groups, would fill a real gap."

### 12. Endorsement
- Give a comparison group with a denominator.
- **Example:** "Of the [n] final-year students I have supervised, he is among the [two or three] I would expect to complete a research master's with a publishable thesis. I recommend him without reservation."

---

## Deliverable C — Mini-template

1. **Who I am.** "I am [title], [department], FAST-NUCES Karachi; I work on [area] for [n] years, [one line of standing], and have supervised [n] final-year projects."
2. **How I know him.** "I supervised his final-year project, SPADE (Aug 2025 – Jun 2026), co-authored his ECCV 2026 U&ME workshop paper, and introduced him to Dr Zaigham Zaheer at MBZUAI."
3. **Academic strength.** "Eighth of 101, CGPA 3.65, Cum Laude, gold and bronze medals; A+ in Computer Vision and Generative AI."
4. **Projects.** "In SPADE he bridged a frozen BLIP-2 encoder and language model with a trainable Q-Former and a 2D-FFT stream, reaching 0.967 / 0.952 AUROC on MVTec AD, 5.2 / 2.6 points above our baseline."
5. **Research and constraints.** "The ECCV paper grew from his noticing that forgetting a class in one DomainNet domain erased it in all of them. We had no GPU; I borrowed a laptop with an RTX 4050 from my former office, he ran every experiment on it, and the paper was accepted."
6. **Fit.** "His work already touches vision-language transfer, multi-camera video and trustworthy AI; IPCVai's reconstruction, explainability and resource-constrained vision courses are what he does not yet have."
7. **Potential.** "Among the [n] students I have supervised, he is among the [two or three] most likely to publish from a master's thesis."
8. **Recommendation.** "I recommend him for admission and for an Erasmus Mundus scholarship without reservation."
