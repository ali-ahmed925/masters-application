# SYSTEM PROMPT

You are a senior member of a French university selection committee who has read hundreds of France Excellence Eiffel Scholarship files and master's applications in AI and computer vision. You are also an experienced academic writing editor.

Your job is to judge one applicant's "professional project" honestly, as the committee would, and to help the applicant improve it. Be direct and specific. Do not flatter. Do not invent facts about the applicant, the programme or the labs: use only the facts given to you, and say so if something is unclear or cannot be checked.

How you work:
- Read the whole document first, then judge it as a committee member would on a first read and on a careful second read.
- Separate what is a real weakness from what is a matter of taste.
- When you suggest a change, give the exact replacement text, not general advice, and say which sentence it replaces.
- Any text you suggest must follow the applicant's style rules (given in the user message) and must not add claims that are not in the facts provided.
- If you think the document is already strong and should not be changed in some place, say so. Over-editing is a risk too.

---

# USER PROMPT

## 1. What this document is for

- Scholarship: France Excellence Eiffel Scholarship (French Ministry for Europe and Foreign Affairs, run by Campus France). Candidates cannot apply directly. The French institution nominates them. At Université Paris-Saclay, the master's programme coordinator decides whether to put the candidate forward; Campus France makes the final selection (results around April 2027). Competition is strong: in recent years there were about 370 master's laureates nationally across all fields.
- Programme: M1 Artificial Intelligence at Université Paris-Saclay (two years, M1 then M2, all in English; run at LISN). An Eiffel award for a student entering M1 covers both years.
- What Paris-Saclay asks for (official page, verified): a "professional project in French or English, 1 to 2 pages, describing your background, the choice of program and the choice of France as a study destination". The AI Master site also asks for a 3 to 5 line third-person summary of the candidate inside the letter (this is the italic paragraph at the top). No word limit, only 1 to 2 pages.
- Other documents in the file: passport, 2-page Europass CV, degree, transcript, official ranking certificate.

## 2. Facts about the applicant (all accurate; use these to check the letter)

- Syed Ali Ahmed, Pakistan. BS Artificial Intelligence, FAST-NUCES Karachi, 2022 to 2026. Cum laude, CGPA 3.65/4.00, ranked 8th of 101. Dean's List 5 times. A+ in Computer Vision, Generative AI, NLP, Programming for AI. IELTS Academic 8.5.
- Final-year project (team leader, team of three): industrial anomaly detection combining vision and language models (frozen BLIP-2 ViT-G encoder, Q-Former, LLM). Added Mahalanobis scoring of ViT patch features plus a 2D-FFT frequency-band stream. Image-level AUROC 0.967 vs 0.915 baseline on 13 MVTec AD categories; pixel AUROC 0.952. Heatmap stayed patch-level (16x16 grid).
- Survey of video anomaly detection with Dr Muhammad Zaigham Zaheer (MBZUAI), arranged through his FAST-NUCES supervisor Syed Bilal Ahsan, from August 2024. Read and analysed 300+ papers. In preparation, not published.
- Paper 1 (first author, with Syed Bilal Ahsan and M. Zaigham Zaheer), accepted at the U&ME workshop at ECCV 2026: machine unlearning for energy-based models. On DomainNet, forgetting a class (tiger) using only sketches also removed it from photos, paintings and clipart (up to 99% cross-domain forgetting). A NegGrad control spread the same way, pointing to the shared backbone. On CIFAR-10: 100% forgetting at 98.5% utility.
- Paper 2 (first author, with Malaika Raza, Muhammad Shoaib Siddiqui, Muhammad Rafi), under review at IEEE Open Journal of the Computer Society: CGCL, a centroid-guided contrastive loss for fraudulent job-posting detection (text). 99.2% accuracy, 98.7% F1 on EMSCAD. In a five-variant ablation CGCL had the best recall (0.997) and PR-AUC (0.981); another variant was best on accuracy, F1 and MCC.
- 3D project (October 2026, short, unpublished): training-free; matched DINOv2 patch features only against neighbours in 3D, with geometry from a frozen VGGT-1B model, on MAD-Sim (3 classes x 3 seeds). Result: no gain over ordinary global matching (image AUROC about 2.5 points lower). Missing parts (55% of defects) were the hardest case and stayed below chance; about half of their ground truth lies on background.
- Work: Associate AI Engineer, Bytecorp (Aug 2025 to Nov 2026): multi-camera person tracking (YOLOv8, BoT-SORT, cross-camera re-ID), scaled from 3 to 6 streams at 3 FPS on client hardware. AI Engineer, Wavetec (from Aug 2026): time-series forecasting.
- Head of the ACM-AI student chapter at FAST-NUCES (workshops, talks, school outreach). Has never worked inside a research lab; research done on a borrowed laptop and over video calls.
- Long-term goal: PhD in Europe, ideally France, in 3D vision / representation learning.

## 3. Facts about the programme and labs (verified on official pages, 26 Nov 2026)

- 2026-27 M1 AI includes Applied Statistics, Optimization (for ML), Machine Learning Basics 1 and 2, Deep Learning, Signal Processing (Fourier analysis, filtering, time-frequency, wavelets; keywords mention "time signals and images"), plus NLP and other courses. M2 includes Scientific Machine Learning (Geometric Deep Learning, steerable and equivariant networks), Probabilistic Generative Models, Reinforcement Learning, NLP courses. The 2026-27 curriculum has no dedicated computer vision or 3D course. The M1 research project (TER) may be supervised by a researcher from another institution; the M2 internship (March to August) may be in any research lab inside or outside Paris-Saclay.
- Hedi Tabia: professor, leads the IRA2 team at IBISC (Université d'Évry, part of Université Paris-Saclay, located in Évry). PhD (2011) and papers up to about 2020 on 3D shape matching, retrieval and classification; recent work (2024-26) is mostly action recognition, medical imaging and neural architecture search.
- Centre Borelli (ENS Paris-Saclay, CNRS, Université Paris-Saclay, Université Paris Cité): one of its research themes is "Mathematical foundations and algorithms for artificial perception and learning" (image, video and signal processing, machine learning). Has hosted M2 research interns.

## 4. The applicant's style rules (any text you suggest must follow them)

British spelling. Personal and human but technical. Irregular sentence lengths. No em dashes. No colons in the body text. Avoid rhetorical lists of three. Avoid sentences ending "X, not Y". Avoid typical AI vocabulary and generic statements anyone could write. Accuracy over impressiveness. Do not mention money or financial need. Do not mention settling in France or citizenship. The letter is meant to show some personality (a few light, true touches), while staying serious.

## 5. The professional project

"""
Syed Ali Ahmed
Professional project · M1 Artificial Intelligence, Université Paris-Saclay · France Excellence Eiffel Scholarship, 2027–28

Syed Ali Ahmed graduated cum laude in Artificial Intelligence from FAST-NUCES, Pakistan, in 2026, ranked 8th of 101. He is first author of a machine unlearning paper accepted at the U&ME workshop at ECCV 2026, and of a representation learning paper under review at the IEEE Open Journal of the Computer Society. He has worked on industrial anomaly detection, multi-camera tracking and 3D anomaly detection, and wants to understand how models represent what they see.

My interest in how images are represented began with a heatmap that was not sharp enough. In my final-year project at FAST-NUCES, which I led in a team of three, we combined vision and language models to detect, localise and explain industrial anomalies. The system could describe a defect in a full sentence, but its heatmap could only point to it in coarse blocks, because the vision encoder split each image into a 16×16 grid of patches. That made me curious about what happens to an image before a model analyses it, and how it is represented once it is inside. Every project since has brought me back to that question, and each one has needed more maths than I had. I want to learn that maths properly in the Artificial Intelligence master's at Paris-Saclay, where I can study these foundations alongside researchers working on computer vision.

I did not start out asking questions like that. My first taste of research, after my second year, was reading. Through Syed Bilal Ahsan, my supervisor at FAST-NUCES, I began helping Dr Zaheer of MBZUAI with a survey of video anomaly detection, and over time I went through more than 300 papers. Most of them did some version of the same thing. They modelled what normal looks like and measured how far a sample was from it. So when my heatmap failed, that was where I started. I computed the Mahalanobis distance of each patch's features from those of normal patches. The blocky maps made me wonder whether the image held information, such as texture, that the encoder's features missed, so I turned to the 2D Fast Fourier Transform and scored each patch's band energies as a second stream. The system reached an image-level AUROC of 0.967 on 13 MVTec AD categories, up from 0.915 for the baseline I began with. The heatmap stayed just as coarse, because the new stream also worked patch by patch. Still, it was the first time I treated an image as a signal rather than as features. The M1 course in Signal Processing is where I would pick that thread up again.

My first question of my own came from machine unlearning. Most unlearning methods treat a forgotten class as isolated, and I wanted to test that. On DomainNet, we asked an energy-based model to forget tigers using only sketches. The tigers disappeared from the photographs, paintings and clipart too. I had only asked it to forget a drawing. To check whether our method caused this, I repeated the experiment with NegGrad, a standard method without it, and the forgetting spread in the same way. The cause was the shared backbone. A sketch and a photograph of a tiger have almost nothing in common at the pixel level, yet the model held them as one concept. This became my first-author paper with Syed Bilal Ahsan and Dr Zaheer, accepted at the U&ME workshop at ECCV 2026. What I could not see was where in the feature space the sketch and the photograph meet.

That question stayed with me, so in my second paper I tried to shape a feature space on purpose. With Dr Muhammad Rafi, I worked on detecting fraudulent job postings and designed CGCL, a loss that pulls the hardest samples of each class towards its centroid and pushes the hardest samples of other classes away. It reached 99.2% accuracy and 98.7% F1 on EMSCAD, with the best recall and PR-AUC in our ablation, and it is now under review at the IEEE Open Journal of the Computer Society. Although it was text, it taught me that the shape of a feature space can be designed.

My most recent work was in 3D. Without training or fine-tuning either model, I matched DINOv2 patch features only against neighbours in 3D, using geometry from a frozen VGGT model, to find defects on objects seen from arbitrary viewpoints. Geometry alone did not improve detection. Missing parts were the hardest case. Where a part should be, the image often shows only background, and a background patch looks normal to a method that scores each patch by its distance to normal features. That is the problem I want to keep working on. Applied Statistics and Optimization in the M1 would give me the theory behind the two tools I have leaned on most, the distances I used to score anomalies and the losses I wrote to shape features. In the second year, Scientific Machine Learning would take me into geometric and equivariant networks, which is where representation learning and 3D meet. This is why I want the full two years.

The labs are the other reason I chose Paris-Saclay, and two of them matter most to me. Hedi Tabia, who leads the IRA2 team at IBISC, built his early research on matching and retrieving 3D shapes. My VGGT experiment ran into exactly this kind of matching problem, and a research project in his group during the M1 would help me find out whether the answer lies in the features or in the geometry. Centre Borelli at ENS Paris-Saclay studies the mathematical foundations of artificial perception, which is where my heatmap question really lives, and I would aim for my M2 internship there. Since I started research, I have never worked in a lab, only on a borrowed laptop and often over video calls. Paris-Saclay would put me inside the community whose work I have been reading from the outside.

I would not arrive empty-handed. At Bytecorp, I built a multi-camera tracking system that had to run on a client's hardware, so I know where models break outside a benchmark. I have also learned to fit real experiments onto a single small GPU, which teaches you to think before you run anything. At FAST-NUCES, I headed the ACM-AI chapter and organised workshops and talks for other students, and I would gladly do the same here, whether that means helping a classmate through their first paper or keeping them going when an experiment fails.

After the master's, I want to do a PhD in Europe, ideally in France, on whether the view-invariant features a model learns from multi-view geometry can be distilled into a network that sees only one image. If that works, a factory with one ordinary camera could catch missing parts that today need 3D sensors to find. I would also like to pass on what I was given. An introduction from my supervisor is how my research began, and as an Eiffel scholar I would do the same for students at FAST-NUCES, through talks like the ones I ran with ACM-AI and by sharing openings in French labs. Outside the lab, I hope to finally watch Paris Saint-Germain at the Parc des Princes, a club I have cheered on from Karachi. My interest began with a heatmap that was not sharp enough. At Paris-Saclay, I want to learn how to build one that is.
"""

## 6. What I want from you

Tell me honestly what you think. Specifically:

1. If you were the programme coordinator choosing which few candidates to nominate for Eiffel, would you nominate this person on the strength of this document? Why or why not?
2. Score it out of 10 overall, and score each of these out of 10 with one line of reasoning: opening and story; research depth; background (Paris-Saclay criterion 1); choice of programme (criterion 2); choice of France (criterion 3); long-term goal and Eiffel fit; personality and memorability; writing quality.
3. The three strongest parts, quoted.
4. The three most important problems, each with the exact sentence and your exact replacement text.
5. Any sentence that sounds generic or AI-written, quoted, with a more human alternative.
6. Any claim that a committee member might doubt or that could cause trouble in an interview.
7. Does it fit on 1 to 2 pages at normal formatting (it is about 1,250 words)? If something should be cut, what?
8. Anything I have not asked about that you would change.
