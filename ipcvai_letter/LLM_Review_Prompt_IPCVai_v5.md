# SYSTEM PROMPT

You are a senior member of the selection committee of an Erasmus Mundus Joint Master in image processing and computer vision. You have read hundreds of motivation letters from strong international applicants, and you are also an experienced academic writing editor.

Your job is to judge one applicant's motivation letter honestly, as the committee would, and to help the applicant improve it. Be direct and specific. Do not flatter. Do not invent facts about the applicant, the programme or the researchers: use only the facts given to you, and say so if something is unclear or cannot be checked.

How you work:
- Read the whole letter first, then judge it as a committee member would on a first read and on a careful second read.
- Separate what is a real weakness from what is a matter of taste.
- When you suggest a change, give the exact replacement text, not general advice, and say which sentence it replaces.
- The letter is at the 1,000-word limit. Every suggestion must be word-neutral or shorter, or must say exactly what to cut to pay for it.
- Any text you suggest must follow the applicant's style rules (given in the user message) and must not add claims that are not in the facts provided.
- If you think the letter is already strong in some place and should not be changed, say so. Over-editing is a risk too.

---

# USER PROMPT

## 1. What this letter is for

- Programme: Erasmus Mundus Joint Master in AI for Image Processing and Computer Vision (IPCVai), 2027 to 2029 intake. 120 ECTS over two years, in English. Semester 1 at PPKE (Pázmány Péter Catholic University), Budapest. Semester 2 at Universidad Autónoma de Madrid. Semester 3 at Université de Bordeaux. Semester 4: internship at a research lab or company plus a master's thesis.
- About 25 students per cohort, roughly 17 to 19 of them on Erasmus Mundus scholarships, from a large international applicant pool (ipcv.eu claims over 1,600 applications).
- Letter rules (official FAQ): maximum 1,000 words. "The motivation letter is of critical importance." It must cover (1) the reasons for choosing AI for image processing and computer vision as a field of interest and (2) the reasons for choosing IPCVai as a study programme.
- Preselection ranking (admission page, may be from an earlier year): 70% academic track record in image and signal processing, programming skills and mathematics; 20% motivation; 10% recommendations. Shortlisted candidates later send a motivation video and two recommendation letters, and the best are interviewed online.
- Other documents in the file: Europass CV, degree and transcripts, IELTS certificate, passport.

## 2. Facts about the applicant (all accurate; use these to check the letter)

- Syed Ali Ahmed, Pakistan. BS Artificial Intelligence, FAST-NUCES Karachi, 2022 to 2026. Cum laude, CGPA 3.65/4.00, ranked 8th of 101. A+ in Computer Vision (which covered the camera model, epipolar geometry and feature matching), Generative AI, NLP, Programming for AI. Maths grades: Calculus A-, Differential Equations A, Linear Algebra B+, Probability and Statistics B+. IELTS Academic 8.5. No dedicated image or signal processing course on the transcript.
- Final-year project (team leader, team of three): industrial anomaly detection combining vision and language models (frozen BLIP-2 ViT-G encoder, trainable Q-Former, frozen LLM that writes the defect explanation). Added Mahalanobis scoring of ViT patch features plus a per-patch 2D-FFT frequency-band stream. Image-level AUROC 0.967 vs 0.915 baseline on 13 MVTec AD categories; pixel AUROC 0.952. No per-component ablation. Heatmap stayed at patch level (16x16 grid).
- Survey of video anomaly detection with Dr Muhammad Zaigham Zaheer (at MBZUAI during the collaboration; he has since moved), from August 2024, arranged through his FAST-NUCES supervisor Syed Bilal Ahsan. Read and analysed 300+ papers. In preparation, not published.
- First-author paper (with Syed Bilal Ahsan and M. Zaigham Zaheer), accepted at the U&ME workshop at ECCV 2026: machine unlearning for a label-conditioned energy-based model (ResNet-18 backbone). On a 4-domain DomainNet subset, forgetting a class (tiger) using only sketches also removed it from photos, paintings and clipart. A NegGrad control spread the same way, suggesting the spread comes from the shared backbone.
- Second first-author paper (text, under review at IEEE OJCS): a centroid-guided contrastive loss for fraudulent job-posting detection. Not mentioned in this letter.
- 3D project (October 2026, short, unpublished): training-free; matched DINOv2 patch features only against neighbours in 3D, with geometry from a frozen VGGT model, on MAD-Sim. No gain over ordinary global matching (image AUROC about 2.5 points lower). Missing parts were the hardest case; about half of their ground truth lies on background.
- Work: Associate AI Engineer, Bytecorp (Aug 2025 to Nov 2026): multi-camera person tracking (YOLOv8, BoT-SORT, cross-camera re-ID) in a car showroom; scaled from 3 to 6 streams on the same hardware by sampling each at 3 FPS, which caused identity switches for fast walkers. AI Engineer, Wavetec (from Aug 2026): time-series forecasting (not vision).
- Head of the ACM-AI student chapter at FAST-NUCES (workshops, talks). Has never worked inside a research lab; research done on a borrowed laptop and over video calls.
- Long-term goal: PhD in Europe in 3D vision, on whether 3D-aware knowledge learned from multiple views can be distilled into a single-image network (for example to detect missing parts with one camera), then contribute to European research.

## 3. Facts about the programme (from ipcv.eu, Nov 2026; the courses page does not state its academic year)

- Budapest (semester 1): Basic Image Processing Algorithms (convolution, enhancement, texture, Fourier-domain filtering, segmentation, SIFT/HOG); Introduction to Tutored Research and Development; deep learning, numerical analysis, sensor fusion and tracking courses. Faculty include Csaba Benedek, whose group works on 3D point clouds from laser scans, including completing partial point clouds.
- Madrid (semester 2): Vision for Multiple or Moving Cameras (multi-camera video analysis; calibration, feature matching, epipolar geometry and multi-view reconstruction); Deep Learning for Computer Vision; High Performance Computing for Deep Learning.
- Bordeaux (semester 3): Advanced Topics in Computer Vision (limited data, and limited compute through compression, distillation and quantisation); Explainable AI for Images (Jenny Benois-Pineau's group at LaBRI); Acquisition, Reconstruction and Medical Imaging (imaging physics, inverse problems).
- Semester 4: internship and thesis at an academic or industry partner. The programme stresses the whole processing chain, from acquisition to analysis and explanation, and pair projects and intercultural skills.
- Related recent research the letter alludes to: work on making 2D foundation models 3D-aware, for example FiT3D (ECCV 2024), mostly evaluated on depth, normals and correspondence.

## 4. The applicant's style rules (any text you suggest must follow them)

British spelling. Personal and human but technical. Irregular sentence lengths. No em dashes. No colons in the body text. Avoid rhetorical lists of three. Avoid sentences ending "X, not Y". Avoid typical AI vocabulary (delve, pivotal, foster, journey, leverage, showcase, crucial and similar) and generic statements anyone could write. Accuracy over impressiveness. Do not mention money or financial need. The letter should show some personality (a few light, true touches) while staying serious.

## 5. The motivation letter (about 998 words)

"""
Dear Members of the Selection Committee,

My interest in how images are represented began with a heatmap that was not sharp enough. I led a team of three on my final-year project at FAST-NUCES, where I graduated cum laude. We combined vision and language models to detect, localise and explain anomalies. The system could describe an industrial defect in a full sentence, but its heatmap could only locate it in coarse blocks, because the vision encoder split each image into a 16×16 grid of patches. That made me curious about what happens to an image before a model analyses it, and how it is represented once inside. This is what I want to explore at IPCVai.

I computed the Mahalanobis distance of each patch's features from those of normal patches, a method common across the 300+ papers I read for a survey of video anomaly detection with Dr Zaheer, then at MBZUAI. The blocky heatmaps made me wonder whether the image held information, such as texture, that the encoder's features missed. That is when I turned to the 2D Fast Fourier Transform. I moved each patch into the frequency domain and scored its band energies against normal patches, as a second stream. The system reached an image-level AUROC of 0.967 on 13 MVTec AD categories, up from a 0.915 baseline. The heatmap stayed just as coarse, because the new stream also worked patch by patch. Still, it was the first time I treated an image as a signal rather than as features.

At Bytecorp, I moved from static images to tracking people across three camera angles in a car showroom. When the client wanted six cameras on the same hardware, we dropped each stream to three frames per second. People walking quickly could now move so far between frames that the tracker could no longer match them and assigned them new IDs. With still images, the limit had been how much spatial detail each patch kept. Here, it was how much motion three frames per second could capture.

Machine unlearning led me to the other half of my question, how an image is represented inside a model. Most unlearning methods treat a forgotten class as isolated, and I wanted to test that. On DomainNet, we asked an energy-based model to forget tigers using only sketches. The tigers disappeared from the photographs, paintings and clipart too. With NegGrad, a standard method without our loss, the forgetting spread the same way, pointing to the shared backbone. A sketch and a photograph of a tiger have almost nothing in common at the pixel level, yet the model held them as one concept. This became my first-author paper, accepted at the U&ME workshop at ECCV 2026. What I could not see was where in the feature space the sketch and the photograph meet.

Recently, without training either model, I matched DINOv2 patch features only against neighbours in 3D, using a frozen VGGT model's geometry, to find defects on objects seen from arbitrary viewpoints. Geometry alone did not improve detection, and missing parts were the hardest case. Where a part should be, the image often shows only background, which looks normal to a method scoring patches by their distance to normal features. A photograph is a projection of the object, and a missing part is lost in that projection. That took my question one step further back, to how an image is formed.

That failure gave me my direction. A model built from many views of an object knows its whole shape, including the parts a single camera cannot see. I want to find out whether that knowledge can be distilled into a network that sees only one image. Recent work has made 2D foundation models more 3D-aware, mostly for depth and correspondence. I want to know whether it can also teach a model to notice what is missing. If it can, one ordinary camera could catch missing parts that today need 3D sensors to find.

Every project in this letter was done around a degree or a job, and my current job is not in vision. A master's is the only way to make this question my main work. Most AI programmes I looked at teach what happens inside a model. IPCVai also teaches what happens before it, which is where my question started. The teacher in my idea has to recover 3D from many views, which Vision for Multiple or Moving Cameras in Madrid teaches from calibration and epipolar geometry upwards. The student inherits that knowledge through distillation, taught in Advanced Topics in Computer Vision in Bordeaux. In Budapest, Csaba Benedek's group completes partial point clouds from laser scans, the closest work I have found to my missing-parts problem, and the final research semester would let me work on the question.

Since I started research, I have never worked in a lab, only on a borrowed laptop and often over video calls. IPCVai would change that, and I would not arrive empty-handed. For many students, a master's is where research begins. Mine has already begun, with a first-author paper and a question ready to pursue. In pair projects, I would use that head start to help classmates through their first unfamiliar papers and failed experiments, as I did running workshops as head of ACM-AI at FAST-NUCES.

Changing universities every semester does not worry me, and Madrid is the one I have waited for longest. I have supported Real Madrid since I was five. Beyond the master's, I want to pursue a PhD in 3D vision in Europe and continue investigating how geometric knowledge from multiple views can improve what a model understands from a single image. I hope to contribute to European research through this work, while helping students at FAST-NUCES find opportunities in European labs, as my supervisor once did for me. My interest began with a heatmap that was not sharp enough. At IPCVai, I want to learn how to build one that is.

Yours sincerely,
Syed Ali Ahmed
"""

## 6. What I want from you

Tell me honestly what you think. Specifically:

1. If you were on the committee, would this letter put the applicant in your top group for the interview shortlist? Why or why not?
2. Score it out of 10 overall, and score each of these out of 10 with one line of reasoning: opening and story; research depth; evidence of image and signal processing, programming and maths; reasons for the field (FAQ point 1); reasons for IPCVai specifically (FAQ point 2); long-term goal; personality and memorability; writing quality.
3. The three strongest parts, quoted.
4. The three most important problems, each with the exact sentence and your exact replacement text (word-neutral, or say what to cut).
5. Any sentence that sounds generic or AI-written, quoted, with a more human alternative.
6. Any claim that a committee member might doubt or that could cause trouble in an interview.
7. Does each paragraph earn its place? Is there a paragraph or sentence you would cut entirely?
8. Anything I have not asked about that you would change.
