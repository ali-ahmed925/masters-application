# IPCVai Motivation Letter: Architecture Blueprint (v2, for discussion)

Prepared 19 November 2026 for Syed Ali Ahmed. This is a structure, not a letter. No paragraph here is meant to be copied into the application.

**What changed in v2 (after review):**
- **The arc is framed as growth, not self-criticism.** P4 no longer says "all my tools sit on top of features I didn't build". It now runs: used learned representations → studied their behaviour and limits → saw the importance of what precedes them → wants the grounding to study the full pipeline.
- **P1 nuance.** The explanation and the localisation come from different parts of SPADE. The opener contrasts two capabilities; it does not fault the LLM for localising badly.
- **P3 is a deployment-constraint paragraph.** It no longer argues image formation. Its job is to show interest beyond benchmarks.
- **P5 is cut to two main connections plus one brief one.** A faculty paper is cited only if it has been read.
- **P6 becomes optional** (merged into P7 by default). The target is now about 900–930 words.
- **P7 describes the researcher you want to become,** not just a thesis topic.
- **The questions are reprioritised** to the four that can change the narrative.

**Sources re-read for this document:**
- Europass CV (3 Nov 2026).
- Research Portfolio.
- Official transcript (issued 29 Jul 2026).
- ECCV 2026 U&ME camera-ready PDF (1 Oct 2026).
- SPADE FYP final report and SPADE poster.
- GeoVista/Hydra3D symposium abstract.
- The video anomaly detection survey draft.
- Your notes: `lor.txt`, `sop_guide.txt`, `sop_guide1.txt`.
- The three referee guides.
- The IPCVai official pages, re-fetched today: FAQ, Apply now, Admission, Learning outcomes, Selection.

**How facts are labelled:**
- **[V]** is a verified fact from your documents or the official site.
- **[I]** is my interpretation of your motivations, which you need to confirm or reject.
- **[ASK]** is something only you can supply.

---

## 0. Constraints we are designing against

| Constraint | Source | What it means for the design |
|---|---|---|
| Max 1,000 words | Apply-now page, FAQ [V] | Aim for 930–980 words. Going under 850 wastes the one free-text space you have. |
| Must cover (1) why AI for image processing and computer vision as a field, and (2) why IPCVai as a programme | FAQ: "The motivation letter is of critical importance" [V] | (1) is answered across paragraphs 1–4 by the story itself, not by a "why CV" paragraph. (2) is paragraph 5. |
| Preselection ranking: academic track record in **image/signal processing, programming and mathematics 70%**, motivation 20%, recommendations 10%; best-ranked are interviewed online | Admission page [V]; the page is older and may describe earlier cycles | The letter is scored under "motivation", but it is also the only place where your image processing, programming and mathematics show up as *thinking* rather than as grades. Each paragraph should quietly carry one of the three. |
| Programme objective: "trains interdisciplinary specialists in image processing and computer vision." Learning outcomes include "mathematical formulations of an image processing problem", "the whole processing chain: acquisition, analysis and visualisation", "detailed understanding of the results of AI methods", "privacy preservation" as an application area, "trustworthy AI", "deploy … on low resource computer architectures" | Learning-outcomes page [V] | The programme's distinctive claim is the **full chain from image formation to explanation**, not "deep learning on top of features". The story should arrive at exactly that gap. |
| Interview after shortlisting | Admission page [V] | Every technical term in the letter is an interview question. Use only what you can explain on a whiteboard (Mahalanobis distance, 2D-FFT band energies, energy-based models, DINOv2 similarity). |
| Referees write separately (Bilal Ahsan: SPADE, ECCV, the laptop; Zaheer: survey, ECCV) | Referee guides | The letter should give *your* view of these events in one sentence each, not retell them. The committee reads all three documents together. |

---

## A. Narrative diagnosis

### What your record actually shows

1. **One move repeats across three different vision problems.** Each time, you refused to take the headline number at face value and asked what the *representation* was doing:
   - **SPADE:** you kept the ViT + Mahalanobis baseline in the report and measured against it, rather than reporting only the final AUROC [V: FYP report, Table 3].
   - **ECCV:** you asked what happens to *the rest of the model* when one class is forgotten. The paper's own conclusion: "letting us track how class-specific energies change rather than only verifying removal of the target" [V].
   - **CGCL:** the title is literally *Beyond Accuracy*. The argument was that ~99% accuracy hid an unstructured latent space [V].
   - **Bytecorp:** you studied the throughput–accuracy trade-off when scaling from 3 to 6 streams, rather than only shipping the pipeline [V: CV].
2. **Your answers always lived in a pretrained feature space that you did not build and could not afford to retrain.**
   - SPADE froze BLIP-2 ViT-G and the LLM and trained only a Q-Former and a scoring head [V].
   - ECCV used a ResNet-18 backbone and DINOv2 similarity. The paper's limitations section says the experiments ran "on small backbones" [V].
   - The compute reason is real: a borrowed laptop with an RTX 4050 [V: your account and the referee guides].
3. **Each time, the limit of what you could answer sat upstream of the model, at the image itself:**
   - SPADE's heatmaps are "not perfectly sharp … given the 16 × 16 patch grid resolution". Its future work lists higher-resolution heatmaps, more realistic synthetic defects ("physics-based rendering") and a user study on whether the explanations are accurate [V: FYP report §7.3, §9].
   - The 2D-FFT descriptor stream (radial band energies per patch) was the one place where you went back to the signal itself [V].
   - The cable category stayed weakest because "the cable can appear at different positions and orientations" [V]. That is an image-formation and geometry problem, not a classifier problem.
   - In the ECCV paper, "sketch", "painting" and "real" are different *image domains* (different image statistics) carrying the same concept. You showed that the concept survives the domain change inside the shared representation [V].
   - At Bytecorp, temporal sampling (3 FPS per stream) and camera viewpoint decided what re-identification could do [V for the facts; I for the reading].

### The central story [I]

> You began by using learned visual representations to solve practical problems. Through those problems you became interested in how the representations behave: what they localise, what they generalise, what they forget. Increasingly, you saw that their behaviour depends on what happens before the network, in how the image is formed, sampled, filtered and represented. IPCVai teaches that whole chain, from acquisition and reconstruction to analysis and explanation, and gives you a research semester to work across it.

**Working title for the thread: "Downstream of the pixel."** You have worked downstream of the pixel. Now you want to understand vision from the pixel up.

### Why this is distinctive [I]

- **It is not "I love computer vision".** It is a specific intellectual dissatisfaction you can evidence from your own reports and papers, including their limitations sections.
- **It turns your constraint into a method rather than a hardship.** The borrowed laptop explains *why* you worked on frozen features, and that explains *why* you now want the layer underneath. No sob story is needed.
- **It makes IPCVai the logical next step rather than a destination you are flattering.** Its distinguishing features (classical image processing, acquisition and reconstruction, explainability, multi-camera vision, limited compute) each answer a specific gap the story has already exposed.
- **It speaks to the 70% criterion.** It foregrounds the Fourier, Mahalanobis and energy-based work, which is your image/signal processing and mathematics shown in use.

### What it is *not* allowed to claim

- That you discovered these limitations in a single dramatic moment, unless that is how it happened [ASK].
- That the FFT stream specifically caused the SPADE improvements. The report compares only the full system against the baseline. There is no per-component ablation, so it says the components "collectively" helped [V].
- That SPADE is state of the art. The FYP report says "competitive". The "8 of 13 categories" claim in the portfolio is not supported by the report [V].

---

## B. Three narrative approaches

### Approach 1: "Downstream of the pixel" (representation → image formation) **RECOMMENDED**

- **Central idea:** your projects taught you to interrogate learned representations; each one hit a limit set by the image itself; IPCVai supplies image formation, processing, reconstruction and explanation.
- **Why it fits:** every anchor genuinely contains both halves, a representation question and an image-level limit (see A).
- **Anchors:** SPADE (main), ECCV (main), Bytecorp multi-camera (supporting), VAD survey (origin), text2filter and GeoVista/Hydra3D (one clause each, if confirmed).
- **What makes it compelling:**
  - It shows intellectual *evolution*: from using features, to questioning features, to wanting to understand what precedes them.
  - It maps one-to-one onto IPCVai's full-chain identity and its learning outcomes.
- **Risks:**
  - Admitting a gap could read as weakness against a 70% academic criterion. Mitigation: frame it as "the next layer", never as "I am weak at"; never mention grades.
  - The abstract phrase "upstream of the model" must be made concrete with your own examples, or it sounds like a slogan.
- **Connection to IPCVai:** strongest of the three. It touches all three semesters, the learning outcomes and the internship.

### Approach 2: "Recognising people across cameras, and making a model forget them" (identity thread)

- **Central idea:**
  - At Bytecorp you built cross-camera person re-identification.
  - Your ECCV paper's limitations section names, as the natural next step, "removing a person's identity together with its closest look-alikes" [V].
  - Combined, this gives a sharp master's question: privacy-preserving multi-camera vision through controlled forgetting of identities.
- **Why it fits:** it is real and unusually specific. The two halves were done independently, and the paper itself points to the convergence.
- **Anchors:** Bytecorp re-ID, ECCV paper.
- **What makes it compelling:**
  - The research question is original.
  - It matches UAM's "Vision for Multiple or Moving Cameras", UAM's VPULab and the Biometric Recognition Group (ATVS), the learning outcome "privacy preservation", and the EU context of the AI Act and the right to erasure.
- **Risks:**
  - SPADE, your largest and most image-processing-heavy project, becomes peripheral.
  - The thread is narrow for a two-year generalist programme.
  - Surveillance framing is sensitive.
  - Bytecorp work was engineering, not research.
  - It underplays classical image processing, which is 70% territory.
- **Connection to IPCVai:** strong to Madrid, weak to Budapest and to Bordeaux's reconstruction content.

### Approach 3: "Learning what normal looks like" (anomaly detection lineage)

- **Central idea:** a continuous line from reading 300+ video anomaly detection papers (since Aug 2024), to building an industrial anomaly detector (SPADE), to deployed video analytics. Anomaly detection is your field; IPCVai deepens it.
- **Why it fits:** the line is chronologically true, and it is backed by Zaheer's letter.
- **Anchors:** VAD survey, SPADE, Bytecorp.
- **What makes it compelling:** it is coherent, easy to follow, and has a clear thesis direction.
- **Risks:**
  - Your strongest credential, the first-author ECCV paper, does not fit, because unlearning is not anomaly detection. Forcing it ("forgetting turns known into unknown") sounds contrived.
  - Anomaly detection is a crowded applicant topic.
  - It reads as "I already know my thesis", which suits a PhD application more than a broad master's.
  - It contains little image-formation or mathematics content.
- **Connection to IPCVai:** good to UAM video and to Bordeaux XAI, weak elsewhere.

### Recommendation

**Use Approach 1 as the spine.** Borrow two elements from the others:
- From Approach 3, the **survey as the origin** of your research life (paragraph 2).
- From Approach 2, the **identity-forgetting question** as a *secondary* future direction (paragraph 7, at most one sentence), or drop it.

Approach 2 is worth keeping in reserve for programmes centred on privacy or trustworthy AI, such as EMILDAI or DEAI.

---

## C. Paragraph-by-paragraph blueprint (Approach 1)

Target: **7 paragraphs, ~960 words.** Paragraph 6 can be merged into 7 if space is tight.

**Arc:**
- **Beginning (P1):** a concrete observation that frames a question.
- **Development (P2–P3):** the question built up through practice.
- **Turning point (P4):** research shows you where the answer lies, and that you lack the tools for it.
- **Culmination (P5):** IPCVai as the answer to named gaps.
- **Context (P6):** readiness for the mobility structure.
- **Resolution (P7):** what you will investigate, closing the loop with P1.

---

### P1: The observation that frames the question (~120 words)

- **Role:** the hook and thesis. This is not an autobiography opening.
- **Narrative objective:** by the end, the reader knows (a) who you are in one clause, (b) a specific moment in your own work where a vision model's answer was limited by how it represented the image, and (c) that the letter will trace where that question led.
- **Core discussion:** the moment in SPADE where the system could *name* a defect in fluent English (the frozen LLM's explanation), yet could only *point* to it on a 16 × 16 grid inherited from the ViT's patches [V: report §7.3, Fig. 6, the squeezed capsule]. The contrast between fluent words and coarse pixels is the hook. Then turn it into a question: what a vision model can say about an image is bounded by how it was given the image.
- **Evidence:** SPADE output figures; report §7.3; future work item 4 (higher-resolution heatmaps).
- **Technical depth:**
  - Keep: frozen ViT, patch grid, LLM-generated explanation.
  - Leave out: Q-Former internals, HPA, AUROC numbers. They belong in P2.
- **Accuracy constraint:**
  - In SPADE, the natural-language explanation comes from the frozen LLM reading the Q-Former's query embeddings. The heatmap comes from patch-level scoring (Mahalanobis + attention) on the ViT's 16 × 16 grid [V: report §5].
  - The contrast is therefore between **two different capabilities of the same system**: describing a defect versus spatially evidencing it. It is not a claim that the LLM localised badly.
  - Write it so a reviewer who knows the architecture would agree.
- **Personal dimension:** this is your own system's limitation, noticed by you. No other applicant has this sentence. If it was not a moment of realisation, present it as an observation from your results, not a discovery.
- **Opening rules:**
  - No quote, no "since childhood", no "I have always been passionate".
  - Do not open with "why I chose a bachelor's in AI" unless you have a concrete, non-generic reason [ASK]. If you do, it gets one clause in P2, not the opening.
- **Alternative opener (if it was the more genuine moment for you):** the ECCV finding that erasing *tiger* from sketches also erased it from photographs, paintings and clipart [V]. It is more striking, but less image-processing-centred, and it would force the ECCV paper to be split across P1 and P4. **Recommendation: SPADE opener** [ASK: which actually felt like a moment to you?].
- **Transition:** the question did not begin with SPADE. Step back to where your interest in how models see images first took shape.

### P2: Where the question came from, and the first attempt to answer it (~160 words)

- **Role:** origin and first practical exploration. This answers "why this field".
- **Narrative objective:** the reader sees an interest becoming a method. You moved from reading about how vision systems define "normal" to building one, and you made deliberate design choices.
- **Core discussion:**
  - **Origin.** Two possible anchors, in this order of preference:
    1. Reading and organising 300+ video anomaly detection papers with Dr Zaheer since August 2024. What it taught you, in one idea: most methods define an anomaly as a distance from a learned model of normal appearance [I: confirm this is your takeaway].
    2. The Computer Vision course (A+, Fall 2025), but only if you can name *one specific thing* in it that mattered [ASK: which topic? Fourier filtering, feature descriptors, a particular assignment?].
  - **Then SPADE as your attempt.** You kept the large backbone frozen and learned only a small bridge (the Q-Former). You scored patches by Mahalanobis distance from normal features. You added a per-patch 2D-FFT descriptor stream (band energies) because texture defects are visible in frequency content.
  - **One result line:** 0.967 image-level AUROC on MVTec AD, measured against the baseline you began with (+5.2 points).
- **Evidence:** CV; FYP report §5.3 (radial band energies), Table 3; survey draft.
- **Technical depth:**
  - Keep: frozen backbone + small trainable bridge, Mahalanobis, 2D-FFT. These carry image/signal processing and mathematics for the 70% criterion.
  - Leave out: HPA's dual power-law schedule, BLIP-2 model names, all per-category numbers, the team size.
- **Personal dimension:** the *choice* to go back to the frequency domain alongside learned features, and keeping the baseline visible. Do not say the FFT stream caused the gain (see A).
- **Transition:** SPADE's remaining weaknesses pointed at the image rather than the scorer:
  - cable images vary in position and orientation;
  - synthetic defects were too simple to look physically real;
  - localisation was capped by the patch grid.

  Meanwhile, working on live video showed you that benchmark scores were not the whole story either.

### P3: Beyond the benchmark: vision as a deployed system (~120 words)

- **Role:** practical exploration; shows your interest extends beyond benchmark performance; programme relevance to multi-camera vision.
- **Narrative objective:** in a real system, deployment constraints (temporal sampling, camera viewpoints, compute) affect what can be recognised, and you learned to reason about those trade-offs. This paragraph does **not** need to prove knowledge of image formation.
- **Core discussion:**
  - At Bytecorp you built multi-camera person tracking with cross-camera re-identification and plate recognition.
  - Scaling from 3 to 6 streams meant cutting temporal sampling to 3 FPS per stream while holding detection and re-ID performance.
  - What you learned: identity across cameras depends on appearance features that change with viewpoint and lighting [I: confirm this was a real difficulty you faced].
- **Optional (one clause, only if your role supports it) [ASK]:** GeoVista/Hydra3D, your first contact with data produced by a *physical forward model*:
  - synthetic seismic volumes built by convolution with a Ricker wavelet, band-pass filtering and a 3D point-spread function;
  - learning to invert that model.

  This is the exact vocabulary of Bordeaux's "Acquisition, Reconstruction" course (inverse problems, deconvolution). Include it only if you worked on, or deeply understood, the forward-modelling or inversion part. You are author 4 of 6.
- **Technical depth:**
  - Keep: re-identification, 3→6 streams at 3 FPS, cross-camera association.
  - Leave out: YOLOv8, BoT-SORT, RT-DETR, heatmaps. These are tool names and CV material.
- **Personal dimension:** the trade-off decision was yours to study. Do not overclaim ownership of the full system [ASK: what exactly did you own?].
- **Transition:** in deployment you could only work around the representation. In research you could interrogate it directly, which is what the ECCV paper did.

### P4: The research turning point: where knowledge lives (~170 words)

- **Role:** the intellectual climax, followed by the self-diagnosis that motivates the master's.
- **Narrative objective:** the reader sees a research mind at work (question, finding, control, honest limits). Then you name, precisely, what you could not yet do.
- **Core discussion:**
  - **The question:** when a model is made to forget a class, what happens to everything else?
  - **Why an energy-based model:** every class gets an explicit energy, so you can watch the landscape change rather than only checking that the target disappeared.
  - **The finding:**
    - Forgetting *tiger* in sketches removed it from real, clipart and painting images too (forgetting error 98.5% / 99.2% / 83.7% on the three targets). Retraining without the forget data did not, because the concept was relearned from the other domains [V].
    - The spillover landed on the nearest visual neighbour.
    - You turned it into a control using DINOv2 similarity [V].
  - **The insight [I]:** a concept is not stored in images; it is stored in a representation shared across very different image statistics.
  - **Constraint, one sentence, as method:** a ResNet-18 on a borrowed laptop GPU meant scoping the question to one a small model could answer honestly. The paper says as much in its limitations.
  - **Where this leaves you (framed as growth, not deficit):**
    - Across the three projects you moved from *using* learned representations, to *studying* their behaviour, limits and reliability.
    - The recurring lesson is that their behaviour depends on the image operations and physical processes that precede them, and on whether we can verify what they claim to see.
    - The next step is the mathematical and methodological grounding to study the **complete visual pipeline**: formation, processing, reconstruction, analysis and explanation.
  - **Wording rule:** say what you now want to understand, never "my work was limited" or "I lack". No phrase like "tools built on features I did not build".
- **Evidence:** ECCV camera-ready (abstract, §4.2, conclusion, limitations); first and corresponding author; accepted at the U&ME workshop, ECCV 2026.
- **Technical depth:**
  - Keep: energy-based model, cross-domain spillover, nearest-neighbour spillover, DINOv2 similarity as a control.
  - Leave out: the four-term loss, PCA, LoRA, the membership-inference AUC, CIFAR-10 details.
  - One or two numbers at most.
- **Personal dimension:** the borrowed GPU sentence, in your voice and without complaint. The "where this leaves me" turn is the most personal part of the letter, because it shows how your thinking moved.
- **Interview risk:** expect "what is an energy-based model?" and "why does forgetting spread?".
- **Transition:** "That is the layer IPCVai teaches." The gaps you just named become the programme components in P5, in the same order.

### P5: Why IPCVai: two main connections and one brief one (~190 words)

**v2 rule.** Use **two developed connections and one brief one**, each saying what it would let you *investigate*, not just what it teaches. Mention at most two course titles and one or two faculty papers, and only papers you have read. Default selection (open to change after the four questions):
- **Developed 1, the image before the network.** PPKE Basic Image Processing Algorithms and Bordeaux Acquisition, Reconstruction and Medical Imaging, treated as one connection.
- **Developed 2, faithful explanation.** Bordeaux XAI for Images, plus one Benois-Pineau paper if read.
- **Brief, one clause.** UAM multi-camera vision, tied to P3.

The original v1 notes follow for reference. Trim them to the rule above.

- **Role:** programme-specific culmination. This answers "why IPCVai". It must read as the consequence of P1–P4, not as an advert.
- **Narrative objective:** the reader sees that you understand what makes IPCVai different from a generic AI master's: the full chain from acquisition to explanation, across three institutions and a research semester. You can say what each part will change in your work.
- **Core discussion:** organise it by **your three gaps**, not by university:
  1. **The image before the network.**
     - PPKE's Basic Image Processing Algorithms: Fourier-domain filtering, restoration, texture.
     - Bordeaux's Acquisition, Reconstruction and Medical Imaging: imaging physics, inverse problems, deconvolution.
     - Link back: the frequency stream in SPADE and the "physically realistic defects" you could not generate. text2filter (spatial and frequency-domain filters behind a language interface) is your amateur first step here, as a half-clause if you mention it.
  2. **Seeing across cameras.**
     - UAM's Vision for Multiple or Moving Cameras.
     - VPULab's work on cross-camera data association (e.g. Luna, SanMiguel, Martínez, Carballeira, *Graph Neural Networks for Cross-Camera Data Association*, IEEE TCSVT 2023).
     - Link back: the re-ID problem you met in deployment, now as a research problem.
  3. **Knowing what a model sees, and whether its explanation is faithful.**
     - Bordeaux's Explainable AI for Images.
     - LaBRI work by Jenny Benois-Pineau and colleagues on evaluating explanation maps against human gaze and with no-reference metrics (e.g. arXiv 2212.01222; arXiv 2311.12860).
     - Link back: SPADE's unverified explanations (your own future-work item 7).
     - Plus Advanced Topics in Computer Vision (limited data and compute): what you did by necessity, you want to learn as method.
  - **Close the paragraph with:** the Tutored R&D course in semester 1 and the semester-4 internship and thesis, as the place where these three converge.
- **Evidence:** official courses page and learning outcomes [V].
  - The faculty papers are verified only through search abstracts. **[ASK: read at least one of them properly before citing it.]** The video advice to cite professors is right only if you can discuss the paper in an interview.
  - The courses page does not state which intake it describes [V]. Check it is unchanged for 2027.
- **Technical depth:** name course *content*, not just course titles. At most two course titles in full; at most two faculty references in total.
- **Personal dimension:** every programme element is tied to a specific limitation from your own work. That is what makes it yours.
- **Transition:** studying this chain also means three universities, three countries and a cohort of about 25 from many backgrounds.

### P6: Readiness for the mobility structure (OPTIONAL in v2; default is one or two sentences merged into P7)

- **Role:** answers the consortium and cultural question the videos raise, briefly.
- **Narrative objective:** the reader sees evidence, not adjectives, that moving between Budapest, Madrid and Bordeaux will not be your first experience of working across institutions and cultures.
- **Core discussion:**
  - Two years of remote research with a collaborator in Abu Dhabi, met only online [V].
  - A co-author at the Islamic University of Madinah on another paper [V].
  - Leading teams: FYP group leader; Head of ACM-AI, which ran workshops and school outreach. Mention in one clause only if it serves pair-work and the "local buddy" system [V: learning-outcomes page mentions pair projects and buddies].
- **Exclude:** generic lines about "experiencing European culture", city descriptions, MUN, debate.
- **Transition:** what you want to do with all of this.

### P7: The researcher you want to become (~130 words, including any merged mobility sentence)

- **Role:** a forward-looking resolution that closes the loop with P1.
- **Narrative objective:** the reader understands **what kind of researcher** you intend to be, someone who can reason about a vision system from image formation to explanation, and what you hope to investigate once you have IPCVai's foundations. The thesis direction is an *example* of that identity, not an announcement.
- **Core discussion:**
  - **Primary direction [I: candidate, confirm]:** visual inspection or anomaly localisation whose evidence is faithful at the pixel level. This means combining signal-level analysis with foundation-model features, and evaluating explanations rather than only generating them. It echoes the coarse map in P1 and the "fluent words, coarse pixels" contrast.
  - **Optional secondary direction (one clause):** controlled forgetting of identities in multi-camera systems, which the ECCV paper itself names as a next step [V].
  - **After the programme [ASK]:** PhD or industry R&D? If PhD, say so plainly. If you intend to return to Pakistan to build research capacity, one sentence only, and only if true. Pakistani universities' limited GPU access is a real context [I], but do not turn it into a plea.
  - **Close:** a final sentence that returns to P1's image. The capsule should be not only named but correctly *located*, with an explanation you can trust. Avoid "In conclusion" and "I am confident that I will be an asset".
- **Exclude:** financial need, the scholarship as rescue, gratitude formulas longer than a few words.

**Word budget (v2):** 120 + 160 + 120 + 170 + 190 + 130 = **890**, plus up to 40 for an optional separate mobility paragraph, giving **~930**. This leaves room for natural writing under the 1,000 limit.

---

## D. Experience selection matrix

| Experience | Class | Treatment | Why |
|---|---|---|---|
| SPADE (FYP): frozen ViT + Q-Former, Mahalanobis, 2D-FFT stream, coarse heatmaps, LLM explanations | **Essential** | Main anchor (P1 + P2); 2–3 technical sentences, one result | Your most image-processing-heavy work; carries the hook and the limits that drive the story |
| ECCV 2026 U&ME paper (unlearning, cross-domain spillover) | **Essential** | Main anchor (P4); one finding, one control, one constraint sentence | First-author, accepted, vision venue; shows research method; sketch/photo is an image-domain question |
| The growth turn: from using representations, to studying their behaviour, to wanting the full pipeline (formation, reconstruction, explanation) | **Essential** | End of P4; mirrored in P5; framed as ambition, not deficit | The hinge that makes IPCVai the logical next step |
| IPCVai full chain, linked to gaps | **Essential** | P5 | Required by the FAQ |
| Bytecorp multi-camera tracking + re-ID, 3→6 streams at 3 FPS | **Supporting (strong)** | P3, 3–4 sentences; tool names omitted | Deployment realism; maps to UAM multi-camera; programming evidence |
| VAD survey with Dr Zaheer (300+ papers since Aug 2024) | **Supporting** | One or two sentences in P2 as origin | Your earliest research activity; literature fluency. Zaheer's letter covers the detail |
| Borrowed RTX 4050 laptop | **Supporting** | One sentence in P4, framed as *why you designed methods on frozen features*, not as hardship | Explains a methodological pattern; links to the limited-compute course. Bilal Ahsan's letter tells the story; you give the consequence |
| text2filter (PyPI library: spatial and frequency-domain filters behind a language interface) | **Supporting** if you confirm it reflects real interest in classical filtering [ASK: when and why did you build it?] | Half-clause in P5 | Rare direct evidence of classical image processing and programming (70% criterion) |
| GeoVista/Hydra3D (synthetic seismic forward model, inverse problem; author 4 of 6) | **Optional, high potential** [ASK: your actual role] | One clause in P3 *only* if you worked on the forward model or inversion | Inverse problems and the point-spread function match Bordeaux's reconstruction course word for word. Overclaiming a 4th-author role is dangerous in an interview |
| Computer Vision course (A+) | **Optional → Supporting** if you name one specific topic [ASK] | One clause in P2 | Courses help only when specific; the grade itself is in the transcript |
| Specific IPCVai faculty papers (Benois-Pineau XAI evaluation; VPULab cross-camera association) | **Supporting** *after you read them* | P5, max two | Shows real engagement; risky if unread |
| CGCL paper (Beyond Accuracy, text domain) | **Optional** | At most a half-clause ("the same instinct, in an earlier text-domain paper"), or omit | Same intellectual habit, wrong modality; it costs words a vision letter needs |
| Leadership: ACM-AI head, FYP group leader | **Optional** | One clause in P6 | Supports pair work and team skills; not central to the selection criteria |
| Remote collaboration (Abu Dhabi, Madinah) | **Supporting** | P6 | Concrete evidence for the mobility question |
| Grades, rank 8/101, medals, Dean's List | **Exclude** from prose | — | The CV and transcript already carry them; repeating them reads as CV prose. The 70% assessment reads your transcript directly |
| IELTS 8.5, German A1–A2 | **Exclude** | — | In documents; German is irrelevant to Budapest, Madrid or Bordeaux |
| Urdu discourse / INLG paper | **Exclude** | — | NLP; dilutes the vision thread |
| Wavetec time-series forecasting | **Exclude** | — | Not vision; at most "currently an AI engineer" if you need a present-tense clause |
| TLC public speaking, debating, MUN | **Exclude** | — | Useful for the interview and the video, not the letter |
| Need-based university scholarship; remaining fees covered by your father's employer | **Exclude** | — | Erasmus Mundus selection is merit-based (70/20/10 has no need component); the videos are right on this. It risks reading as a plea and adds nothing the committee scores. The laptop sentence already shows resourcefulness |
| "Why I chose a BS in AI" origin story | **Exclude unless genuine and specific** [ASK] | At most one clause in P2 | The videos conflict on this; generic origin stories are the most common cliché |

**Technical ability vs. intellectual motivation.** In each paragraph, the technical details are evidence *for* a question, not the content itself.

- **The test:** if a sentence would fit equally well in your CV, cut it or turn it into a *why* or a *what I learned*. "Built multi-camera tracking with YOLOv8 and BoT-SORT" is CV. "Halving the frame rate to double the streams showed me how much of what a model can recognise is decided before the model" is letter.
- **The ratio:** about 1 technical sentence to 1 reflective sentence. Never 3 technical sentences in a row.

---

## E. Transition map

```
P1  OBSERVATION   SPADE names a defect fluently, but locates it on a 16x16 grid
     │  hinge: "the question began earlier"
     ▼
P2  ORIGIN + FIRST ANSWER   survey → anomaly = distance from normal → SPADE design
     │  (frozen features + Mahalanobis + 2D-FFT)
     │  hinge: remaining failures were in the image
     │  (orientation, unrealistic defects, patch grid)
     ▼
P3  BEYOND THE BENCHMARK   multi-camera re-ID; sampling, viewpoint and compute trade-offs
     │  (optional) forward model in seismic
     │  hinge: deployment works around a representation; research can interrogate it
     ▼
P4  TURNING POINT   unlearning: concepts live in a shared representation across image domains
     │  → growth turn: used representations → studied them → want the full pipeline
     │  hinge: "that pipeline is what IPCVai teaches"
     ▼
P5  CULMINATION   IPCVai: image before the network (developed) | faithful explanation (developed)
     │  | multi-camera (one clause)
     │  hinge: a chain taught across three countries
     ▼
(P6 optional, merged by default)   remote cross-institution collaboration
     ▼
P7  RESOLUTION   the researcher you want to become; example direction: faithful pixel-level evidence;
                 after: [PhD/industry]; closing image returns to P1
```

**How the progression works:**
- Each paragraph ends on a **limitation or an open question**, and the next paragraph is the attempt to address it. That is what prevents the "and then I did X" feel.
- The only paragraph that does not follow this rule is P6, which is why it is the one to compress.
- **Layering:** the reader learns the same idea three times, at increasing depth:
  - output level (P1: the map is coarse);
  - design level (P2–P3: the image limits the model);
  - research level (P4: representations carry concepts across image domains).

  That is what makes it "evolution" rather than "accumulation".

---

## F. Potential weaknesses and how to guard against them

1. **Technical overload.**
   - Budget at most **4 numbers** in the whole letter. Suggested: 300+ papers; 0.967 AUROC (+5.2); 3→6 streams at 3 FPS; one forgetting figure.
   - No model zoo: no BLIP-2, YOLOv8, BoT-SORT, RT-DETR, ResNet-18, LoRA.
2. **CV repetition.** Run the CV test from section D on every sentence. Medals and grades never appear.
3. **The "gap" backfiring.**
   - The self-diagnosis must be specific (image formation, reconstruction, explanation evaluation) and forward-looking.
   - Never "I lack mathematics". The 70% criterion includes mathematics, and your transcript shows B+ in Linear Algebra and in Probability & Statistics [V].
   - Let the letter *show* mathematics in use (Mahalanobis covariance, Fourier band energies, energy landscapes) rather than discuss it.
4. **Hardship drift.** The laptop is one sentence, about method. No finances, no family.
5. **Programme advert or name-dropping.**
   - P5 must keep the structure "gap → component → what it changes".
   - At most two course titles and two faculty references, and only papers you have read.
   - No praise of cities, food, "rich culture", "prestigious consortium".
6. **Overclaiming.**
   - Use "competitive", not "state of the art", for SPADE.
   - Use "accepted at the U&ME workshop at ECCV 2026", not "published at ECCV".
   - Use "contributed to", not "developed", for Hydra3D.
   - Do not credit the FFT stream with the gain.
7. **Duplicating the referee letters.** Bilal Ahsan tells the laptop story and SPADE details; Zaheer covers the survey. Your letter gives *your* conclusion from each in one or two sentences.
8. **Interview exposure.** You will be asked about everything named. Rehearse a 60-second explanation of each: Mahalanobis scoring; why frequency features; what an energy-based model is; why forgetting spreads; what DINOv2 similarity controls.
9. **AI-sounding prose (for the writing stage).**
   - Avoid: "delve", "tapestry", "pivotal", "fostering", "I am deeply passionate", "cutting-edge", "in today's rapidly evolving world".
   - Avoid triplets of adjectives and em dashes.
   - Use short declarative sentences with concrete nouns.
10. **Vague future.** "Contribute to the field" is not a goal. P7 needs a named problem and a named next stage [ASK].
11. **Opening authenticity.** If the SPADE heatmap was not actually a moment of realisation for you, do not dramatise it. State it as an observation from your own results, which is still strong.

---

## Inconsistencies found across your documents (fix before anything is submitted)

| # | Issue | Where | Recommended action |
|---|---|---|---|
| 1 | **CIFAR-100 result (61% → 1% forget accuracy, 87% utility) is on your CV but not in the ECCV camera-ready.** The final paper (PDF dated 1 Oct 2026) evaluates only DomainNet and CIFAR-10. | Europass CV, Publications | Replace with the camera-ready results (e.g. 98.5% / 99.2% cross-domain forgetting on lion/scissors; 100% forgetting on CIFAR-10 at 98.5% utility), or confirm the CIFAR-100 result appears in a supplement. |
| 2 | **DomainNet: the paper uses 4 of 6 domains (real, sketch, clipart, painting), 26 classes.** My earlier referee guide for Syed Bilal Ahsan says "six DomainNet domains". | Referee_Guide_Bilal_Ahsan.md §5 | I should correct the guide to "four" and republish, before he writes. |
| 3 | **ECCV status:** the portfolio says "Under review"; the CV says accepted. | Research Portfolio (older) | Update the portfolio if you upload it anywhere. |
| 4 | **Urdu paper:** the CV says arXiv preprint, 2,763-instance test set, 44.15% / 68.24%. The portfolio and Rafi guide say INLG 2026 under review, 2,164 instances, 72K pairs. | CV vs portfolio vs Rafi guide | Pick the current facts; update the CV and tell Dr Rafi if needed. |
| 5 | **Laptop source:** the referee guides say Bilal Ahsan asked *his former office* to lend it; your latest message says it was "provided by my office on lend". | Referee guides vs your account | Confirm whose office. Bilal Ahsan will describe it in his letter, and the two accounts must match. |
| 6 | **SPADE claims:** the portfolio says "state of the art on 8 of 13 categories"; the FYP report says "competitive" and has no per-component ablation. The report also expands FFT once as "Frequency Feature Transformations" (it is the Fast Fourier Transform, as §5.3 itself says). | Portfolio vs FYP report | Use "competitive"; fix the expansion in the SPADE manuscript. |

---

## Questions only you can answer

**Priority: these four can change the narrative. Answer them before v3.**
1. **Opener:** was the coarse SPADE heatmap genuinely something that made you think about the gap between describing and localising? Or was the cross-domain tiger forgetting result more intellectually surprising to you?
2. **GeoVista/Hydra3D:** what exactly did you contribute? It links to reconstruction and inverse problems only if your part supports it.
3. **After IPCVai:** PhD, industrial R&D, or both open? Is returning to Pakistan part of the plan?
4. **Origin / Computer Vision course:** was there a specific concept, assignment or problem that influenced you, or a real reason you chose AI in 2022? If not, we do not manufacture one.

**Can wait until the writing stage:**

5. **text2filter:** when and why did you build it?
6. **Bytecorp:** which parts of the tracking/re-ID pipeline were yours? Was viewpoint or lighting a real difficulty?
7. **ECCV:** did the cross-domain spillover appear unexpectedly in your results, or was it the question from the start?
8. **Faculty work:** will you read one Benois-Pineau paper (and optionally one VPULab paper) before we write P5?

---

## G. Final structural recommendation

| # | Central message | Key evidence | Narrative function | Words |
|---|---|---|---|---|
| 1 | My model could name a defect fluently but only locate it coarsely; what a vision model can say is bounded by how it receives the image | SPADE output: LLM explanation vs 16×16 patch heatmap | Hook + thesis question | 120 |
| 2 | I learned how vision systems define "normal", then built one, and went back to the frequency domain when learned features were not enough | VAD survey (300+ papers); SPADE: frozen backbone, Mahalanobis, 2D-FFT; 0.967 AUROC vs a kept baseline | Origin + first answer ("why this field") | 160 |
| 3 | Real deployment taught me that sampling, viewpoint and compute decide what a system can recognise, beyond benchmark scores | Bytecorp multi-camera re-ID, 3→6 streams at 3 FPS; (optional) GeoVista forward model | Practical exploration beyond the benchmark | 120 |
| 4 | Forgetting showed me that concepts live in a representation shared across image domains. My work has moved from using representations to studying them, and now to wanting the full pipeline behind them | ECCV: sketch→photo/painting/clipart spillover, nearest-neighbour control; ResNet-18 on a borrowed laptop GPU | Turning point + growth turn | 170 |
| 5 | IPCVai teaches that pipeline | Developed: image processing + reconstruction (PPKE, UBx); faithful explanation (UBx XAI, one read paper). Brief: UAM multi-camera | Culmination ("why IPCVai") | 190 |
| 6 | (Optional) Working across institutions is already how I work | Two years remote with MBZUAI; Madinah co-author | Mobility; merged into P7 by default | 0–40 |
| 7 | The researcher I want to become: one who can reason from image formation to explanation; example direction; then [PhD / R&D] | SPADE's open items; optional identity forgetting from the ECCV limitations | Resolution; closes the loop with P1 | 130 |
| | | | **Total** | **~890–930** |

**Next step:**
1. You react to the approach and the blueprint and answer the nine questions.
2. We revise the structure.
3. We write paragraph by paragraph, starting with P4 (the hinge), not P1.

---

## v2.1 notes after P1 (19 Nov 2026)

P1 has been approved structurally. It is the v7 text in `ipcvai_letter/drafts/P1.md`, about 105 words.

**Implications for the later paragraphs:**
- **P2:** do not reintroduce SPADE. Open with where the interest began (the survey, 2024), then return to SPADE only for its design decisions (frozen features, Mahalanobis, the frequency stream), about 80–100 words. P2 must also finish the "why this field" answer that P1 opens.
- **P2's logic depends on one open fact:** was the 2D-FFT stream added *after* the coarse-heatmap observation, or was it in the design from the start? If it came after, P2 has a direct link: he saw the grid limit and went back to the signal. It must be stated honestly as a per-patch signal view, not finer resolution.
- **P7's closing echo:** return to "coarse blocks" or "how an image reaches a model".
- **Spare words:** if words run short later, shorten the university name in P1 to "FAST-NUCES, Karachi".

## v2.2: P2 redesigned (19 Nov 2026)

**Confirmed by Ali:** the 2D-FFT frequency stream was added *after* he noticed the coarse heatmaps. In the report it is an FYP-II addition; the FYP-I baseline was ViT + Mahalanobis.

**The new P2 continues straight from P1. There is no flashback to 2024.**

1. **The default approach.** Mahalanobis distance from normal features. The survey (300+ papers) appears only as a clause: this is how most of the field defines an anomaly.
2. **His response to the coarse map.** He went back to the image signal: a per-patch 2D-FFT, with band energies scored against normal patches, as a second stream.
3. **The honest limit.** The stream added texture and frequency information. It did not sharpen the map, because it is still per patch.
4. **At most one result.** 0.967 vs a kept baseline of 0.915, credited to the whole system. There is no per-component ablation.
5. **What it taught him** (this completes the "why this field" answer): the first time he worked with the image as a signal rather than as features.
6. **Transition to P3:** the controlled benchmark vs real video.

**Rules:**
- No language model or Q-Former in P2 (P1 used that side).
- At most three technical terms.
- HPA is included only if Ali says it was also a response to the coarse map.

## v2.3: P1 opening order changed to the pure hook (19 Nov 2026, decided by Ali)

- **P1 opens with the SPADE observation, not with identity.** Degree and university move into a short clause in sentence 2. The year is dropped (it is on the CV). "FAST-NUCES, Karachi" is used.
- **Sentence 3 gives only the cause** (16×16 patch grid, so no score can be finer than one patch). It must not restate the contrast from sentence 1.
- **Wording to use:** "represented", not "reached".
- **Avoid:** "decided", "what is lost".
- **The ending links lightly to IPCVai** (the thread he wants to follow), not "is why I am applying". P5 owns "why IPCVai". The full programme name appears once, at the end of P1.
- **The ending shifts attention from the model to the image it receives.** This sets up P2's move back to the signal (FFT).
- **Merged option text given to Ali in the architecture session** (for reaction, not pasting): see STATUS.md.

## v2.4: P1 locked; consequences for P2–P7 (19 Nov 2026)

P1 final text: `ipcvai_letter/drafts/P1.md` (FINAL), about 130 words.

- **Programme name:** the full name is introduced at the end of P1. Later paragraphs use "IPCVai" only.
- **P5:** P1 already states the question ("what happens to an image before a model ever analyses it, how it is acquired, processed and represented") and links it to IPCVai. P5 must not restate it or repeat the triplet. It answers it concretely: PPKE image processing answers "processed"; Bordeaux Acquisition, Reconstruction answers "acquired" (this connection is now mandatory, because P1 promises acquisition); the XAI connection stays as the second developed one; multi-camera is one clause.
- **P2:** continues from P1's question ("the first thing I tried": back to the image signal via the per-patch 2D-FFT). No LLM. No repeat of "16×16".
- **Budgets:** P2 ~150, P3 ~110, P4 ~170, P5 ~190, P7 ~120 (+ optional mobility clause). Total about 930.
- **P7 echo:** "a heatmap that was not sharp enough" or "before a model ever analyses it".
- **Terminology rule learned on P1:** do not use "low-level/high-level" for SPADE. The ViT-G patch tokens are deep (high-level) features at coarse spatial *resolution*; the issue is resolution.

## v2.5: CV course added; ECCV role clarified (19 Nov 2026)

- **New fact from Ali:** the FAST Computer Vision course (A+, Fall 2025) covered classical CV: the Hough transform, SIFT and feature matching, the camera model (3D world → camera frame → 2D image plane), the fundamental matrix and epipolar constraints.
- **Placement: P3, as a contrast.** The course taught that cameras viewing the same scene are related by geometry (epipolar constraints); at Bytecorp, cross-camera identity was matched by appearance (re-ID) [ASK: was any calibration or geometry used?]. This links to UAM "Vision for Multiple or Moving Cameras". P5 gets a one-clause callback. Do not list course topics.
- **Open questions:** (1) Did Bytecorp use homography, ground-plane mapping or calibration? (2) Did Ali implement any of it himself in the course (F-matrix estimation, stitching, calibration)?
- **Budgets:** P3 ~130, P5 ~175. Total still about 930.
- **ECCV is the climax (P4, ~170 words), not the carrier.** The carrier is P1's question. The paper is named in full in P4 (first author, U&ME workshop at ECCV 2026, with Dr Zaheer, MBZUAI). Dr Zaheer also appears as a clause in P2 (survey).

## v2.6: CURRENT FLOW (consolidated 19 Nov 2026; supersedes earlier paragraph notes where they conflict)

**The thread:** every paragraph shows one version of "what happens to an image before a model analyses it".

| P | Title | Version of the thread | Budget |
|---|---|---|---|
| 1 | The heatmap (LOCKED) | the patch grid | ~130 |
| 2 | Back to the signal | frequency content of the image | ~150 |
| 3 | Real cameras | how the stream is sampled; how cameras relate (geometry vs appearance) | ~130 |
| 4 | What a model holds (ECCV, climax) | one concept across different image domains | ~170 |
| 5 | Why IPCVai | the programme teaches each of these | ~175 |
| 7 | The researcher I want to become | the whole chain; echo of P1 | ~120 |

Total about 875 words, plus about 40 of slack. P6 (mobility) is a clause in P5 or P7.

**P2 moves:**
1. In: the first thing tried in response to P1's question.
2. The default approach: Mahalanobis distance from normal features (clause: the survey with Dr Zaheer at MBZUAI, 300+ papers, showed this is how the field defines anomalies).
3. His response: a per-patch 2D-FFT with band energies scored against normal patches, as a second stream.
4. The honest limit: it added texture and frequency information but did not sharpen the map (still per patch).
5. One result for the whole system: 0.967 vs the kept baseline of 0.915.
6. What it taught: the first time he treated the image as a signal, which is why image processing and not only modelling.
7. Out: benchmark images are controlled; real cameras are not.

**P3 moves:**
1. In: from benchmark to live multi-camera video at Bytecorp.
2. What he owned [ASK].
3. 3→6 streams at 3 FPS: sampling and compute decide what is recognised.
4. CV course contrast: epipolar geometry relates cameras viewing the same scene, while the system matched people by appearance [ASK: was any geometry used? If yes, the framing becomes "where I applied it"].
5. Out: deployment works around models; asking what a model actually holds needed research.

**P4 moves:**
1. In: research let him ask what a model has learned.
2. Credit line: first author, U&ME workshop at ECCV 2026, with Syed Bilal Ahsan and Dr Zaheer.
3. The question: what happens to the rest of the model when one class is forgotten; an EBM makes it observable.
4. The finding: tiger forgotten in sketches is gone from photos, paintings and clipart; retraining did not do this; spill to the nearest class; made controllable with DINOv2 similarity.
5. The insight: one concept lives in a representation shared across very different image statistics.
6. One constraint sentence: ResNet-18 on a borrowed laptop, so the question was scoped honestly.
7. Growth turn: used → studied → want the full pipeline.
8. Out: that pipeline is what IPCVai teaches.

**P5 moves:**
- Do not restate P1's question; answer it concretely.
- **Developed 1, processed + acquired:** PPKE Basic Image Processing Algorithms (continues the FFT from P2) and Bordeaux Acquisition, Reconstruction (continues the camera model from the CV course; Hydra3D clause only if his role is confirmed).
- **Developed 2, what models see:** Bordeaux XAI for Images (evaluating explanation maps), returning to SPADE's heatmaps; one Benois-Pineau paper only if read.
- **Brief:** Madrid multi-camera, as a callback to P3.
- **Close:** Tutored R&D (semester 1) and internship + thesis (semester 4) as where these converge. Optional mobility clause.

**P7 moves:**
1. Identity: a researcher who can reason about a vision system from acquisition to explanation.
2. Example direction: localisation and explanations faithful at pixel level (beyond a patch grid); optional identity-forgetting clause.
3. Next stage [ASK: PhD / industry / Pakistan].
4. Optional mobility clause.
5. Close with an echo of "a heatmap that was not sharp enough".

## v2.7 (20 Nov 2026)
- **P1 FINAL v2:** "how it is processed and then represented" ("acquired" removed by Ali).
- **P5:** the acquisition/reconstruction connection is downgraded from mandatory to recommended. Frame it as the programme extending his question one step further back (image formation).
- **P2 ↔ "processed" (FFT); P4 ↔ "represented" (ECCV).**
