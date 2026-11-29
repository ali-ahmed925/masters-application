# Reference Guide for Dr Muhammad Rafi

Prepared by Syed Ali Ahmed, 15 November 2026. For the referee's use only.

This note is background for any reference you write for me. Everything below is factual and taken from my CV, papers and code, except where marked **[you to confirm]**, which only you can say. You know me from three sides — the Information Retrieval course, our CGCL paper, and personally — so please write from what you observed, in your own words and judgement, including anything you think I still need to improve.

## Where your letter will be used

| Deadline | Programme | Letters required | Note |
|---|---|---|---|
| 8 Dec 2026 | Commonwealth Shared Scholarship (UK MSc) | 2 signed | Tight; earliest request |
| 15 Dec 2026 | UBC Computer Science MSc | 3 | — |
| 15 Dec 2026 / 27 Feb 2027 | Tsinghua (Chinese Government Scholarship) | 2, associate professor or above | Only if your rank qualifies |
| 3 Jan 2027 | KAUST MS | 3 | Letter within 7 days of deadline |
| 11 Jan 2027 (letters by 18 Jan) | Erasmus Mundus DEAI (Data Engineering & AI) | 2 | Strong topical fit for you |
| 12 Jan 2027 | Erasmus Mundus EDISS (Data-intensive Intelligent Software) | 2, letterhead + stamp | Strong topical fit |
| 17 Jan 2027 | Erasmus Mundus EMILDAI (Law, Data and AI) | 2 | — |
| 15 Feb 2027 | VISTEC (Thailand) | 2 | — |

Most portals email you an upload link after I submit (please check spam). Letters: 1–2 pages, English, institutional letterhead, signed and stamped. I suggest one core letter plus a short tailored paragraph per programme type (see section 8).

---

## Deliverable B — Section-by-section guidance

### 1. Introduction: you and your relationship with me
- **Communicate:** two or three sentences about yourself first — position, Department of Artificial Intelligence and Data Science at FAST-NUCES, your research field and years in it, and one or two markers of standing (publications, venues, IEEE membership, students supervised). Then the three capacities in which you know me.
- **Evidence:** Information Retrieval course instructor **[you to confirm: semester and my grade]**; co-author (last author) of the CGCL paper on which I am first and corresponding author **[you to confirm: your role — supervision, method advice, review]**; personal acquaintance.
- **Example:** "I am [title] in the Department of Artificial Intelligence and Data Science at FAST-NUCES Karachi, working on [area] for [n] years. I have known Syed Ali Ahmed since [year], first as a student in my Information Retrieval course, then as first author of a paper I co-authored, and personally over that period."

### 2. Academic performance
- **Evidence:** CGPA 3.65/4.00, Cum Laude; 8th of 101 (top 8%); Gold Medal (7th semester), Bronze Medal (4th semester); Dean's List five times, Rector's List once. **[you to confirm]** my IR grade and what stood out in your course.
- **Example:** "He graduated eighth of 101 in BS Artificial Intelligence. In Information Retrieval he [grade / a specific project or question]."

### 3. Research contribution: CGCL
- **Evidence:** "Beyond Accuracy: Centroid-Guided Contrastive Loss for Structured Fraudulent Job Posting Detection" (Syed Ali Ahmed, Malaika Raza, Muhammad Shoaib Siddiqui of the Islamic University of Madinah, and you). On EMSCAD, a public benchmark with 4.8% fraudulent postings, published methods already report accuracy near 99%. My argument was that they ignored whether the latent space actually separated the classes. CGCL keeps a centroid per class, pulls the hardest same-class samples in and pushes the nearest other-class samples past a margin, combined with class-weighted cross-entropy and ADASYN oversampling. Results: 99.2% accuracy, 98.7% F1, Adjusted Rand Index 0.953; a five-seed ablation against weighted cross-entropy, ADASYN and centre loss gives joint-best recall 0.997 and highest PR-AUC 0.981. Compared TF-IDF, Word2Vec and GloVe representations. Code released on GitHub. Status: under review at the IEEE Open Journal of the Computer Society **[you to confirm on the day you write]**.
- **Why it matters:** shows I can find a gap, design a method, and test it honestly against the obvious alternatives.
- **Example:** "Another fraction of a percent of accuracy would not have been a contribution. Ali argued that the latent space itself was disorganised and designed a loss to fix it; the Adjusted Rand Index of 0.953 is the evidence, and he ran a five-seed ablation against the obvious alternatives before claiming anything."

### 4. Research method, and the link to vision
- **Evidence:** ablations across six loss variants and five seeds; latent-space visualisation over 3,000 training epochs showing the classes separating; controls chosen to rule out gains from oversampling alone.
- **Link to vision (use for vision programmes):** CGCL is representation learning. The same idea — organising a learned feature space — runs through my later work: centroid and contrastive objectives underlie the person re-identification I built at Bytecorp, and scoring by distance in a feature space is how my SPADE anomaly detector works. Fraud at 4.8% prevalence is itself an anomaly-detection problem under severe imbalance.
- **Example:** "The paper is about text, but its subject is how to make a feature space separate what matters — the thread of his later computer-vision work."

### 5. Writing and international collaboration
- **Evidence:** first and corresponding author; worked with a co-author at the Islamic University of Madinah, whose Deanship of Scientific Research funded the work. **[you to confirm]** the state of my drafts and how I handled your comments.
- **Example:** "As corresponding author he handled the manuscript and our exchanges with our co-author in Madinah; my comments were [addressed promptly and completely]."

### 6. Character (where you know me personally)
- Only what you have seen: reliability, how I take criticism, how I treat others, persistence. One specific incident is worth more than several adjectives.
- **Facts you may cite:** Head of the ACM-AI executive committee (workshops, competitions, school outreach); Head of the Public Speaking House, The Literary Club (member to head over three years, led debating teams); FAST MUN winner and Outstanding Diplomat.

### 7. Strengths and an area to develop
- **Suggested, confirm or replace:** strength — looks past the headline metric to what the model has learned. Area to develop — depth in the mathematics behind the methods, or running several projects at once. Please do not include a weakness you have not observed.

### 8. Tailoring paragraph by programme
- **DEAI / EDISS / EMILDAI (data engineering, data-intensive software, data and AI):** IR course; CGCL data pipeline (null handling, ADASYN, three text representations); co-author of an INLG 2026 paper (under review) for which I helped build a 72,000-pair synthetic dataset and a 2,164-instance human-verified Urdu test set.
- **KAUST / UBC / research MSc:** two first-author papers before graduating (ECCV 2026 workshop accepted; CGCL under review), largely on my own initiative.
- **Commonwealth Shared (UK):** academic record plus research independence, and potential to contribute back in Pakistan.
- **Computer-vision programmes:** the representation-learning link in section 4.

### 9. Endorsement
- Give a comparison group with a denominator.
- **Example:** "Among the [n] students I have taught or co-authored with over [years], he is in the top [x]. I recommend him without reservation."

---

## Deliverable C — Mini-template

1. **Who I am.** "I am [title], Department of Artificial Intelligence and Data Science, FAST-NUCES Karachi; my research is in [area], [one line of standing]."
2. **How I know him.** "Instructor in Information Retrieval ([semester]), co-author on CGCL, and someone I know personally."
3. **Academic record.** "Eighth of 101, CGPA 3.65, Cum Laude; in my course he [observation]."
4. **Research.** "First author of CGCL, a centroid-guided contrastive loss that reorganised the latent space on a 4.8%-fraud benchmark: 99.2% accuracy, ARI 0.953, five-seed ablations against weighted cross-entropy, ADASYN and centre loss."
5. **How he works.** "He questioned whether accuracy was the right target, built the experiment to answer it, and handled the manuscript and an international co-author as corresponding author."
6. **Fit (tailor).** Data programmes: retrieval and data pipelines. Research MSc: independence. Vision programmes: representation learning.
7. **Character.** "[One specific personal observation.]"
8. **Recommendation.** "Among the [n] students I have taught, he is in the top [x]; I recommend him without reservation."
