# Advice from Anam Shahzad (IPCVai scholar, Pakistan), Nov 2026

Saved at Ali's request, like ADVICE_Syed_Talal_Wasim.md. Three parts: her first reply (22 Nov), the useful points from her public LinkedIn guide, and her review of the CV and letter (24 Nov). The audit of the letter points is at the bottom. CV points are recorded but not audited yet (Ali: letter first).

---

## 1. First reply (LinkedIn DM, 22 Nov 2026), verbatim

> 1. I think what helped me most was a consistent story. My CV, motivation letter and recommendation letters all pointed to the same goal, so the committee could clearly see where I was coming from and where I wanted to go.
>
> 2. In my motivation letter, I focused on being specific about my long-term goal and connecting my background to it. Looking back, I'd have named more specific modules and partner universities, so I'd definitely recommend doing that.
>
> 3. As for life in the program, the first semester is very foundation-heavy, with a lot of maths and image processing theory, so it's worth refreshing your basics before you start. But even if you don't, its totally fine.
>
> 4. Grades are looked at as part of your whole profile, and your CV grades are excellent. B+ in Linear Algebra and Probability is not a weakness, especially with a first-author ECCV workshop paper. Your research will speak much louder than one or two B+ grades.

## 2. Her public guide (LinkedIn post), points relevant to the letter

- No generic openings ("I have always been passionate about tech").
- Structure: Intro (who you are, why this consortium) > Background (best projects, tools, industry) > Mobility track (why these partner universities) > Future (how the degree connects to career goals, what gap you want to resolve).
- Interview: know your thesis/final-year project inside out; be ready to explain your CV.
- Community experience is a plus.

## 3. Review of the CV and letter (LinkedIn DM, 24 Nov 2026), verbatim

> Hi! Honestly, this is a really impressive application. A few things I'd still look at:
>
> Motivation letter
> - add a header at the top with the program name, your name and the date.
> - Check if there is any word limit for the letter. If yes, you can save space by shortening the tracking paragraph and the Real Madrid part. One line about Madrid is enough.
> - Your 3D vision goal comes quite late. Most of the letter is about anomaly detection, tracking and unlearning, and then 3D appears in the last third, and your 3D anomaly detection experiments are only mentioned at the very end. Hinting at 3D earlier, or mentioning those experiments sooner, would make the goal feel less sudden.
> - Move "I graduated cum laude" up to the beginning in first paragraph. Right now it's hidden in the second-last paragraph.
> - "A method I saw in over 300 papers" sounds like 300 papers used Mahalanobis. Something like "a method that came up often in the 300+ papers I reviewed" would be more accurate.
> - Since Pollefeys and Cremers aren't part of IPCVAI, I'd keep the focus on consortium researchers. Also double-check that Csaba Benedek's and Jenny Benois-Pineau's groups are still active there.
>
> CV
> - Bytecorp (until 11/2026) and Wavetec (from 08/2026) overlap by about three months. Either fix the dates or make the overlap clear.
> - "Journal Name: U&ME Workshop" should say "Venue", since a workshop isn't a journal. Also add "accepted" next to the ECCV paper, just like you wrote "under review" for the IEEE one.
> - A short 2-line "About me" at the top would help, naming your research focus (representation learning, 3D vision).
>
> With a few trims, this will be a very strong application. Best of luck! 😊

---

## 4. Audit of her LETTER points (against locked v4, 999 words, limit 1,000)

Word budget matters for every item: the letter has 1 word of room. Anything added must be paid for.

| # | Her point | Verdict | Reasoning | Word cost |
|---|---|---|---|---|
| L1 | Header with programme name, name, date | **Do it (small)** | Standard for a formal letter; helps a reader who opens the PDF cold. Assume it counts toward the limit, so keep it to one short line, e.g. "Syed Ali Ahmed · IPCVai, 2027 intake · [date]". | about +8 |
| L2 | Word limit exists (1,000), so shorten the tracking paragraph and the Real Madrid part; one line on Madrid | **Partly** | Madrid: agree it can shrink to one sentence and keep "since I was five" and Spanish (the facts Ali chose). Tracking (P3): Ali has protected the "Before Bytecorp" bridge and the ID-switch fix is the "challenge you solved" Talal asked for. Trim one sentence at most, not the paragraph. | about −11 (Madrid), 0 to −12 (P3) |
| L3 | 3D comes too late; hint earlier; mention the 3D experiments sooner | **Agree. Most important point.** | True: the only 3D evidence is one clause in P6 ("My 3D anomaly detection experiments, where 2D features failed..."), so the goal looks sudden and the evidence looks abstract. Ali raised the same concern independently. Fix: describe the stereo-ad (padgeo) project in 2-3 sentences at the start of P5, as the reason for the 3D courses, and shorten the P6 clause to point back to it. See section 5. | about +45 net |
| L4 | Move "I graduated cum laude" to the first paragraph | **Agree** | It is a strong credential buried at the end. Fold it into P1's FAST-NUCES sentence; remove the P6 sentence, which also frees words. | about −10 net |
| L5 | "A method I saw in over 300 papers" misreads as all 300 using Mahalanobis | **Agree** | Fair reading. Fix: "a method that came up often in the 300+ papers I read for a survey of video anomaly detection with Dr Zaheer of MBZUAI". Keep "I read" (Ali protected it) instead of her "I reviewed". | about +3 |
| L6a | Drop Pollefeys and Cremers; keep focus on consortium researchers | **Optional, lean yes if words are short** | Naming outside researchers is not wrong (Talal never objected), and Ali has protected these names. But they cost 9 words and the letter already names three consortium researchers (Benedek, Benois-Pineau) plus courses. If the 3D project needs the room, this is the cleanest cut. Ali's call. | −9 if cut |
| L6b | Check Benedek's and Benois-Pineau's groups are still active | **Already done** | Benois-Pineau: on the IPCVai lecturers list, checked 22 Nov 2026. Benedek: on the PPKE faculty list in our notes; his group page (Machine Perception and Geo-Information Computing, PPKE ITK) was live on 23 Nov 2026 with 2023 point-cloud work (MVPCC-Net). Re-check both pages the day you submit. | 0 |

**Net:** L1 + L3 + L5 add about 56 words; L2 (Madrid) + L4 + L6a save about 30. So about 25 more words must come from somewhere, most likely one P3 sentence or a tighter P5. Exact text in section 5 before anything is applied.

## 5. The 3D project (stereo-ad / padgeo), facts for the letter

Source: /home/owais/stereo-ad/outputs/padgeo_killtest_report.pdf (11 Oct 2026, one day of work, unpublished).
- Question: can matching each image patch only against reference patches that lie near it in 3D beat matching against all of them? 3D geometry came from VGGT-1B, a model that reconstructs 3D from a few images.
- Data: MAD-Sim (toys photographed from many poses), 3 classes x 3 seeds, RTX 4090.
- Result: NO. Image AUROC -2.5 +/- 0.8 points; pixel AUROC +0.1; AUPRO -1.0.
- Key finding: missing parts are 55% of the defective test images and stayed below chance for every variant (45-49% image AUROC). About half of their ground truth lies on white background: a missing part is an absence, so there is no patch to match.
- Do NOT claim: that it was a long project, that it is published, or that geometry helped.

Draft for the start of P5 (to be costed and agreed before applying):
> In each project, I learned just enough to solve the problem in front of me. My most recent one was in 3D. I tested whether matching image patches only against neighbours in 3D, using geometry reconstructed by VGGT, could detect defects on objects photographed from many angles. It could not, and missing parts did worst, below chance, because a missing part is an absence and leaves nothing to match.

Then P6's clause becomes: "That experiment left me with a question." (points back instead of repeating).

## 6. CV points (recorded, audit later)
- C1 Bytecorp/Wavetec overlap: real (both jobs for about three months). Europass has no part-time option. Possible fix: put "(alongside Wavetec from 08/2026)" in the Bytecorp job-title field.
- C2 "Journal Name" vs "Venue": fixed Europass label, cannot change. Adding "accepted" to the ECCV entry is possible and free (e.g. in the journal-name field: "U&ME Workshop, ECCV 2026 (accepted)").
- C3 Two-line "About me": costs about 2 lines on a CV that is exactly 2 pages. Decide later.
