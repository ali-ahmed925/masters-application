# CEE + Turkiye + Russia: Round-2 gap-fill (as of 8 Nov 2026)
(Builds on central_eastern_europe_turkiye.md. Only NEW or CORRECTED facts are listed here. Complete; unresolved items are listed under Gaps.)

## 1. Scope & method
- Fetched with curl + text extraction (WebFetch is blocked for these domains: "unable to verify domain"). Pages opened 8 Nov 2026: stipendiumhungaricum.hu (home, /apply/), apply.stipendiumhungaricum.hu (course 2720, course finder), hec.gov.pk SHSP page + "Study fields.xlsx", turkiyeburslari.gov.tr (home, /calendar, IsDB announcement).
- The SH course finder (apply.stipendiumhungaricum.hu/courses/) is a JavaScript app: the programme list is NOT in the static HTML, so a full per-university SH programme list could not be scraped. The HEC study-fields spreadsheet (official) was parsed instead; programme-level SH status is checked only where a course page was opened.
- Not reachable: education-in-russia.com (JS), propakistani.pk (403), Serbian/Bulgarian ministry sites, ITU/Gebze/IYTE/Hacettepe pages. Web search is US-only and returns snippets, which I used only for discovery.

## 2. Summary table (new/updated rows)
| Country | Scholarship | Cat. | Stipend | 2027 deadline | Status 8 Nov 2026 | Pakistani eligibility | Link |
|---|---|---|---|---|---|---|---|
| Hungary | Stipendium Hungaricum 2027/28 | B | HUF 43,700/mo + dorm/housing (round 1) | NOT published | Unannounced; SH home still says "Application is closed for the 2026/27 academic year" | Confirmed | https://stipendiumhungaricum.hu/ |
| Turkiye | Turkiye Burslari 2027 | A | TRY 9,500/mo etc. (round 1) | NOT announced; standing calendar 10 Jan - 20 Feb (no year) | Unannounced | Confirmed | https://turkiyeburslari.gov.tr/calendar |

## 3. Detailed findings

### 3.1 Stipendium Hungaricum 2027/28 - status and Pakistan quota
### Takeaway
No 2027/28 call is published on any official page as of 8 Nov 2026. The only call visible is 2026-27, so all 2027/28 dates remain ESTIMATED.

### Cited findings
- SH home page still reads "Application is closed for the 2026/27 academic year" with a link to "call for applications" and "news"; no 2027/28 text anywhere on the page (fetched 8 Nov 2026) - https://stipendiumhungaricum.hu/
- SH /apply/ FAQ: "there is only one application deadline each year"; missing it means applying a year later; admission examinations take place later, between March-May - https://stipendiumhungaricum.hu/apply/
- HEC Pakistan page is still titled "Stipendium Hungaricum Scholarship Program 2026-27", deadline "15 January 2026, 16:00 PST" on both HEC and SH portals; no 2027-28 mention - https://www.hec.gov.pk/english/scholarshipsgrants/lao/SHSP/Pages/default.aspx
- Seats on that (2026-27) HEC page: Bachelor 200 (all disciplines), One-Tier Master's 70 (20 Medicine, 10 Dentistry, 40 other), Master's 100 (all available disciplines), PhD 30. Seats are for Pakistani/AJ&K nationals ("invites applications from Pakistani/AJ&K nationals"), so Master's 100 is a Pakistan quota - same page. (Round 1 was unsure; the page text frames all seat counts as HEC's Pakistan allocation.) The 2027-28 quota is unpublished; treat 100 as the last known figure.
- HEC-approved study fields file (2026-27 cycle, official): https://www.hec.gov.pk/english/scholarshipsgrants/lao/SHSP/Documents/Study%20fields.xlsx . Master's ("MA") rows relevant to this applicant, under major discipline "Computer Science and Information Technology": Computer Science for Autonomous Systems; Data Science; Bioinformatics; Geobioinformatics; Computer Science Engineering; Business Informatics; Computer Science; Computer Science for Autonomous Driving; Medical Biotechnology. Others: Economic Science > Social Data Science; Engineering Science > Cyber Security Engineering; Natural Science > Applied Mathematics, Mathematics, Computational and Cognitive Neuroscience, Geoinformatics; Social Science > Computational Social and Behavioural Science; Political Science > International Cybersecurity Studies. There is NO sub-field literally named "Artificial Intelligence" in the Master's list, so AI-profile applicants must apply under "Computer Science", "Data Science" or "CS for Autonomous Systems" and pick the AI-heavy university programme.
- Széchenyi Istvan University (Gyor) MSc Computer Science, English, 4 semesters/120 ECTS: Pakistan is in the SH "territory" list; IELTS Academic 6.5 / TOEFL iBT 85 minimum; programme content is "artificial intelligence, digital twins ... and high performance computing"; contact admissions.sze.hu - https://apply.stipendiumhungaricum.hu/courses/course/2720

### Inferences
- Last cycle: call published 17 Nov 2025, deadline 15 Jan 2026 (round 1). Same pattern implies a call mid/late Nov 2026 and a deadline ~mid-Jan 2027 (ESTIMATED).
- Because the HEC fields file is the screen HEC applies, applying under "Computer Science" or "Data Science" keeps the applicant inside approved fields.

### Gaps
- Per-university SH programme list (ELTE, BME, Obuda, Szeged, Debrecen, PPCU, Corvinus, Pannon, Miskolc, Pecs): course finder is JS-rendered; not yet resolved.


### 3.1b HAT (HEC Higher Education Aptitude Test) - official ETC data
### Takeaway
TIME-CRITICAL: the next HAT (MS/MPhil) round, #5 of 2026, has registration closing 22 Nov 2026 and the test on 13 Dec 2026 (result 31 Dec 2026), i.e. before the expected SH deadline of ~mid-Jan 2027. The 2026 Oct round (25 Oct) already closed on 2 Oct. HAT is valid 2 years.

### Cited findings
- HEC Education Testing Council (ETC) Test Calendar 2026 (revised 25 Aug 2026), HAT MS/MPhil rows [announcement | last date online registration | roll-slip | test date | result]: #1 07.12.2025 | 15.01.2026 | 26.01.2026 | 01.02.2026 | 20.02.2026; #2 15.03.2026 | 30.03.2026 | 10.04.2026 | 19.04.2026 | 08.05.2026; #3 17.05.2026 | 07.06.2026 | 19.06.2026 | 05.07.2026 | 31.07.2026; #4 06.09.2026 | 02.10.2026 | 16.10.2026 | 25.10.2026 | 16.11.2026 (*revised); #5 08.11.2026 | 22.11.2026 | 04.12.2026 | 13.12.2026 | 31.12.2026 - https://www.hec.gov.pk/english/services/students/etc/Documents/Test%20Calendar%20for%20Year%202026%20-%20Revsied%20on%2025.08.2026.pdf (page https://www.hec.gov.pk/english/services/students/etc/Pages/Test-Calendar.aspx)
- ETC Announcements page (fetched 8 Nov 2026) shows "HAT (MS/MPhil & PhD) - Portal Closed on 02.10.2026", HAT held 25 Oct 2026, and a separate Overseas-Scholarship HAT held 19 Sep 2026; the round-5 portal opening is not yet posted on that page (calendar says announcement 08.11.2026) - https://www.hec.gov.pk/english/services/students/etc/Pages/Announcements.aspx . The calendar footnote says HAT/USAT dates were revised "to align registration timelines with the Commonwealth Scholarship Portal".
- Official HAT advertisement (earlier round, 5 Jul 2026 test): qualifying score 50 of 100, scores valid 2 years, tests quarterly in major Pakistani cities, test fee payable by 1Link/1Bill consumer number, "non-refundable and non-transferable", applicants register at etc.hec.gov.pk, choose a test centre at registration (cannot be changed; centre needs a minimum of 250 applicants), roll number slip a week before; fee AMOUNT is NOT printed on the ad - https://www.hec.gov.pk/english/services/students/etc/PublishingImages/Pages/HAT%20Advertisement.jpeg
- Syllabus/format (official "Approved Content Weightages for HEC HAT Regular Streams"): 100 MCQs, 120 minutes. HAT-I (Engineering & Technology, Computer Science, Mathematics, Statistics, Physics): English/Verbal Reasoning 30%, Analytical Reasoning 30%, Quantitative Reasoning 40% - https://www.hec.gov.pk/english/services/students/etc/Documents/Approved%20Content%20Weightages%20for%20HEC%20HAT%20Regular%20Streams..pdf . Applicant should choose HAT-I (category cannot be changed after submission - ETC FAQ https://www.hec.gov.pk/english/services/students/etc/Pages/FAQ's.aspx).
- Test-day: printed roll slip + original CNIC/passport; transparent clipboard and black/blue ball pen (OMR sheet); no phones, calculators, smartwatches - ETC FAQ.
- SH eligibility rule (2026-27 cycle): minimum 50% in HAT (score on or after 15 Jan 2023 per FAQ, 15 Jan 2024 stated elsewhere; cycle-specific), "GAT-General by NTS is not applicable", only HEC USAT/HAT; "the applicant is only required to submit the registration fee of USAT/HAT" - HEC SH FAQ https://www.hec.gov.pk/english/scholarshipsgrants/lao/SHSP/Pages/FAQs.aspx
- SH 2026-27 cycle timing for comparison: HAT registration "tentatively" from 8 Dec 2025, test 1 Feb 2026, that result being "the final opportunity for eligibility" - HEC SH How-to-Apply page. So HEC accepted a HAT taken AFTER the SH deadline last cycle; in 2027 the 13 Dec 2026 sitting is the safe one.
- Fee: Rs 2,000 per candidate appears only on third-party sites (eduvision.edu.pk, gotest.com.pk, per search snippets) - UNVERIFIED on an official page.

### Inferences
- Applicant should register for HAT-I round 5 (portal closes 22 Nov 2026), paying via 1Link before then; roll-slip 4 Dec. If missed, next sitting would be in the 2027 calendar (not published yet; 2026 pattern was Feb, Apr, Jul, Oct, Dec).

### Gaps
- Official fee amount; whether the 2027/28 SH call will accept HAT scores from before a particular date (cycle rule: 2 years).
- Test cities list (portal-only; JS app).


### 3.1c Stipendium Hungaricum: English-taught CS/AI/Data-type Master's with Pakistan in the SH territory list (from SH course pages)
### Takeaway
I scanned SH course pages by ID (https://apply.stipendiumhungaricum.hu/courses/course/<id>; IDs 1-3300 plus part of 3301-4200) and parsed each page's "territory" list. 13 full-degree English MSc programmes in CS/AI-adjacent fields list Pakistan. They are pages from the closed 2026/27 round, so the 2027/28 list must be re-checked when the call opens. None is titled "Artificial Intelligence" or "Data Science"; AI content sits inside the CS programmes.

### Cited findings (all pages: https://apply.stipendiumhungaricum.hu/courses/course/<id>; all 4 semesters/120 ECTS, English, Pakistan in territory list unless noted)
| ID | Programme | University, city | English requirement stated | Notes |
|---|---|---|---|---|
| 318 | MSc Computer Science Engineering | BME, Budapest | B2; only the certificates listed on the page accepted | /courses/course/318 |
| 1630 | MSc Autonomous Vehicle Control Engineering | BME, Budapest | IELTS min 5.0 / Cambridge B2 First | vehicle-control/autonomy, not pure AI |
| 441 | MSc Computer Science (Budapest) | ELTE Faculty of Informatics | B2 oral+written | ELTE specialisations (AI, Data Science, Cybersecurity) are described on inf.elte.hu, round 1 |
| 1637 | MSc Computer Science for Autonomous Systems | ELTE Faculty of Informatics | B2 | needs BSc CS or >= 80 ECTS in CS |
| 2646 | MSc Computer Science (Szombathely) | ELTE (Szombathely campus) | B2 | |
| 570 | MSc Computational and Cognitive Neuroscience | ELTE | B2 (listed in HEC fields) | not CS |
| 708 | MSc Computer Science Engineering | Obuda University, Budapest | IELTS 5.5+ / TOEFL 69+ / FCE / CAE | lowest English bar |
| 792 | MSc Computer Science Engineering | Pazmany Peter Catholic Univ., Budapest | proficiency needed; result not needed at application | |
| 921 / 1017 | MSc Computer Science Engineering / MSc Computer Science | Univ. of Debrecen | B2 (a Debrecen page elsewhere quotes IELTS 6.0) | |
| 1194 | MSc Computer Science Engineering | Univ. of Miskolc | B2 | |
| 1236 | MSc Computer Science Engineering | Univ. of Pannonia, Veszprem | B2 | |
| 1380 | MSc Computer Science Engineering | Univ. of Pecs | see international.pte.hu/admission/entry-requirements | |
| 1530 | MSc Computer Science | Univ. of Szeged, Faculty of Science and Informatics | B2 | entry: BSc CS or close equivalent; details u-szeged.hu computer-science-msc |
| 2120 | MSc Computer Science Engineering | Szechenyi Istvan Univ., Gyor | IELTS 6.5 / TOEFL 85 (B2+) | |
| 2720 | MSc Computer Science | Szechenyi Istvan Univ., Gyor | IELTS 6.5 / TOEFL 85 | AI, digital twins, HPC content; contact admissions.sze.hu |
| 2716 / 369 | MSc Business Informatics | Szechenyi Univ. (Gyor) / Corvinus Univ. (Budapest) | B2+ (Szechenyi) | business-oriented |
| 2104 | MSc Geoinformatics | Univ. of Debrecen | IELTS 6.0 | geo-data |
| 1638, 2151, 2625 | MSc Applied Mathematics (ELTE, Szeged) / Mathematics (BME) | | | maths route |
- Partial-study (1-2 semester exchange) duplicates exist for the same programmes (IDs 1780, 1810, 1848, 1875, 2013, 2021, 2647): the applicant must select the FULL-DEGREE mode (HEC How-to-Apply warns that most programmes appear twice and the mode cannot be changed after the deadline) - https://www.hec.gov.pk/english/scholarshipsgrants/lao/SHSP/Pages/How-to-Apply.aspx
- ELTE Data Science MSc, ELTE Artificial Intelligence MSc, Debrecen Data Science MSc, and any "Data Science" row were NOT found among SH course pages (only a Hungarian-language ELTE "Survey statistics and data analytics", ID 2122, Pakistan not listed). So the HEC "Data Science" field name probably maps to a programme under a different title; treat ELTE AI/DS as NOT confirmed in SH (round 1 said ELTE lists them on its own site).
- Each SH application chooses up to several priorities (SH site: "edit my priorities" in FAQ) - https://stipendiumhungaricum.hu/apply/ (number of priorities not extracted).

### Inferences
- Best fits for an AI profile: ELTE CS for Autonomous Systems (1637) and ELTE CS (441), BME CS Engineering (318), Szeged CS (1530), Debrecen CS (1017), Szechenyi CS (2720, AI-heavy). IELTS 6.5 at Szechenyi is met by the claimed 8.5, subject to the certificate.

### Gaps
- Scan of IDs 3301-4200 incomplete at writing; programmes with IDs above ~3300 (likely newer additions or Hungarian-language) may be missing. Per-programme AI/DS tracks within each CS MSc not enumerated.

### 3.2 Turkiye Burslari 2027 timeline
### Takeaway
No 2027 call announced yet; the latest official announcements are the 2026 ones (published 29 Dec 2025 and 29 Jan 2026), so the call typically appears around the turn of the year.

### Cited findings
- Home page news list (fetched 8 Nov 2026) shows only: "Turkiye Scholarships 2026 Applications" (29 Dec 2025), "YTB - IsDB Joint Scholarship Program 2026 Application Period" (29 Jan 2026), IsDB meeting (2 Feb 2026) - nothing for 2027 - https://turkiyeburslari.gov.tr/
- Calendar page: "General Application Period: January 10 - February 20", no year printed - https://turkiyeburslari.gov.tr/calendar
- IsDB joint programme 2026 announcement: application dates 10 January - 20 February 2026; benefits stipend, accommodation, tuition, health insurance, one-year Turkish course, one-time round-trip airfare; open to IsDB member countries (Pakistan is an IsDB member - general knowledge, not verified on that page) - https://turkiyeburslari.gov.tr/announcements/ytb-islamic-development-bank-isdb-joint-scholarship-program-2026-applicaiton-period-122
- Note the IsDB announcement says airfare is one-time round-trip.

- Required documents (YTB "Application in 5 steps"): ID/passport, photo, diploma or temporary certificate, transcript, "International exam results (GRE, GMAT, SAT, etc.) if required by the chosen university or program", language test results (e.g. TOEFL) "if required by the chosen university or program"; "Most of these programs require international admission test results (GRE, GMAT...)"; all awardees without C1 Turkish, including those placed in English-medium programmes, must do the 1-year Turkish course - https://turkiyeburslari.gov.tr/applysteps
- Eligibility numbers: graduate candidates need 75% academic achievement; Master's age limit under 30 - https://turkiyeburslari.gov.tr/scholarshipsprograms
- Application is free of charge, online - YTB home page "Applications are received online through the online application system, free of charge" - https://turkiyeburslari.gov.tr/

### Inferences
- A 2027 call dated 10 Jan - 20 Feb 2027 is plausible but ESTIMATED; the calendar page has no year and no 2027 notice exists yet. The only way to learn which English-taught CS/AI programmes accept GRE-less applicants is the TBBS programme search (login-only/JS); not accessible to me.

### Gaps
- The YTB programme search (list of English-taught CS/AI/Data programmes at each university) is not reachable without the application system; not enumerated.

### 3.3 Turkish universities - IELTS / GRE verification (new, official pages)
### Takeaway
IELTS is a trap in Turkiye: YOK-linked rules mean METU does not accept any IELTS Academic taken after 23 Dec 2022, and Bogazici lists IELTS 6.5 for its own admission but says IELTS does not satisfy the YOK requirement. GRE-or-ALES is mandatory at METU Informatics and Bogazici. No GRE-free, IELTS-accepting, funded AI/CS Master's was verified.

### Cited findings
- METU Graduate School of Informatics (Data Informatics MS-thesis, Cybersecurity, Multimedia Informatics, Information Systems, Cognitive Science, Bioinformatics, Medical Informatics, HPC double degree): "All programs ... require Graduate Exam scores ... valid ALES or GRE" (GRE valid 5 years); English proficiency required (KPDS/UDS/YDS not accepted); "IELTS Academic Exam taken after December 23, 2022 is not valid" (older IELTS usable only within 2 years of the exam, so effectively no IELTS); TOEFL iBT "Home Edition" not valid if taken after 14 Apr 2022; METU-EPE exam is held during the application period; foreign applicants pay the application fee by bank transfer (amount on https://oidb.metu.edu.tr/en/fees, not opened); 2 reference letters and an intent letter - https://ii.metu.edu.tr/application-requirements . Fall 2026-27 application window was 23 Feb - 27 Mar 2026 (HISTORICAL; Fall 2027 dates not published) - https://ii.metu.edu.tr/important-dates-programs-opened-application . No funded stipend published there; METU's scholarship page (round 1) lists tuition exemptions/assistantships only.
- METU Graduate School of Natural and Applied Sciences has an "Artificial Intelligence Engineering" MS/PhD page - https://fbe.metu.edu.tr/en/artificial-intelligence-engineering (opened; admission/stipend details not extracted) and the Northern Cyprus campus page https://apply.ncc.metu.edu.tr/program.php?pid=s274 lists MS AI Engineering (not Turkiye proper; not assessed).
- Bogazici (department page of Civil Eng. used as the template for graduate rules; the Computer Eng. international page is https://ce.bogazici.edu.tr/en/pages/international-students/874 ): MS minimum GPA 2.50/4.00; GRE Quantitative >= 153 or ALES Quant >= 75; English via BUEPT >= 60, TOEFL iBT 79 + TWE 22, or IELTS Academic 6.5 with Writing 6.5; "BUEPT / IELTS ... are not accepted by YOK" so a YDS/UDS/KPDS >= 55 equivalent may also be needed - https://ce.bogazici.edu.tr/en/pages/international-students/874 . (The page quoted is the Civil Engineering rule block; Computer Engineering thresholds not separately confirmed.) No funding information found.
- TOBB ETU (Ankara) Graduate School of Engineering and Science 2026-27 tuition TRY 375,000 per year for Computer Eng., EEE, Cyber Security etc.; scholarship types: Full, Research (100% tuition), Project, 50% tuition; availability "may vary by programme"; stipend amount NOT stated - https://www.etu.edu.tr/en/uluslararasi/sayfa/ogrenim-ucreti-ve-burs-olanaklari-2 . Department of Artificial Intelligence Engineering exists (undergraduate pages seen) - https://www.etu.edu.tr/en/bolum/yapay-zeka-muhendisligi/sayfa/bolum-hakkinda . Category C at best (tuition only).
- ITU (fbe.itu.edu.tr) and Gebze Technical, IYTE, Hacettepe, AYBU, Medipol, Altinbas: official admissions pages did not load via curl (connection errors) or search returned only old/third-party text. ITU's graduate admissions page, per a search snippet, lists "ALES or GRE" and an English exam among documents - NOT opened. Gebze: only a 2023-24 international announcement seen (quota 6 for Computer Eng.). All UNVERIFIED.

### Inferences
- With IELTS 8.5 unrecognised at METU/Bogazici (YOK), the applicant would need TOEFL iBT or PTE (or the university's own English test) plus GRE (or ALES, which is Turkish-language/Turkiye-only). GRE-free paths in Turkiye must go through Turkiye Burslari programmes whose university does not require GRE - not verified.

### Gaps
- Whether any Turkish public university grants GRE-free admission to Pakistani Master's applicants in English CS/AI with funding; ITU/Gebze/IYTE/Hacettepe/AYBU/Medipol/Altinbas requirements; Ozyegin; Fall 2027 deadlines for Bilkent, Sabanci, Koc (unannounced).

### 3.4 Poland, Czechia, Romania, Serbia, Bulgaria, Russia (new checks)

#### Poland
- NAWA site (fetched 8 Nov 2026) lists only the Zawacka NAWA "incoming offer 2026/2027" and outgoing offer 2027/2028 for exchanges; no Banach 2027 call is visible on the page text - https://nawa.gov.pl/en/students/foreign-students . Round 1 already verified Pakistan is NOT on the Banach 2026 list; nothing new changes that. No Poland-Pakistan bilateral scheme found. WUT/AGH/Wroclaw Tech rector's scholarships for new international Master's students: not found in official pages (PWr says foreign fee-paying students pay fees; https://rekrutacja.pwr.edu.pl/en/for-foreigners/fee-paying-basis-of-studies-and-scholarship-holders/after-admission/payments/ - not read in detail). Verdict: no funded path found; D.

#### Czechia
- Search found only aggregators for CTU/BUT/JCMM; BUT has internal scholarship rules (https://www.vut.cz/en/board/internal-legislation-but/-d303557/the-scholarship-rules-of-but-p318202, not opened) and an English MSc IT & Artificial Intelligence branch (https://www.vut.cz/en/students/programmes/branch/18351 etc., not opened). Round 1: Czech Government Scholarship list excludes Pakistan; JCMM requires Czech. No new funded path. D. UNVERIFIED lead: BUT/CTU merit scholarships ~CZK 12,000-16,000 (aggregator only).

#### Romania
- UPB (Politehnica Bucharest) publishes 2026-27 tuition fee tables (https://fils.upb.ro/wp-content/uploads/2026/07/Tuition-fee-system-2026-2027.pdf, https://www.international.upb.ro/assets/docs/2026/regulations/POLITEHNICA_Bucharest_tuition_fees.pdf) - amounts not read. Babes-Bolyai fees reported by aggregators EUR 220-950/month (unverified). No funded English MSc scheme for non-EU students found; MFA scholarship remains Romanian-language (round 1). D.

#### Serbia
- "World in Serbia" Government scholarship (Ministry of Education): for NAM member/observer states (127 countries; Pakistan is a NAM member by general knowledge but the project description does not list countries in the text I extracted); candidates are NOMINATED by their governments; benefits free tuition, accommodation, meals, health insurance, RSD 18,000/month; BUT first year is Serbian-language preparation and the studies are in Serbian ("possibility of consultations in English"); 2026 application deadline was 1 June 2026 (closed) - https://prosveta.gov.rs/wp-content/uploads/2026/05/WORLD-IN-SERBIA-PROJECT-DESCRIPTION-2026-2027-2028.pdf . Verdict: Category D for English AI; next call ~spring/summer 2027 (ESTIMATED). Pakistan eligibility: Unverified.

#### Bulgaria
- Official MON/studyinbulgaria pages blocked (403/connection errors). A Korean university notice shows a 2026-27 Bulgarian Government scholarship (tuition waiver + dorm + stipend) applied for via the Bulgarian embassy in the applicant's country - https://cse.snu.ac.kr/en/community/notice/25042 (secondary). Pakistan quota: UNVERIFIED; the route would be the Bulgarian embassy in Islamabad. UNVERIFIED lead.

#### Slovenia, Croatia
- No new verification beyond round 1 (no Pakistan-accessible degree scheme).

#### Russia - Government quota (Rossotrudnichestvo / Russian House)
- Provider: Russian Ministry of Science and Higher Education quota, portal education-in-russia.com (JS site; text not extractable); nominations in Pakistan only via the Russian House (Russian Center for Science and Culture) per the Russian Embassy spokesperson quoted by Geo.tv; scholarship covers entire study period, admission and tuition exempt, "includes a monthly stipend" but travel and daily living costs borne by recipient (statement of the same article; internally mixed) - https://www.geo.tv/latest/631796-russia-rolls-out-scholarship-programme-for-pakistani-students (2026-27 cycle article).
- 2027/28: no official call found. Secondary guide (opportunityinside.com, aggregator) says universities such as MISIS wrote 15 Dec 2026 and 15 Jan 2027 on quota pages (UNVERIFIED); 2026/27 cycle ran to 15 Jan 2026 (secondary). propakistani.pk reported on 4 Nov 2026 "Russia announces scholarships for Pakistani students with monthly stipend" (page blocked, 403; not read) - treat as a signal that the 2027/28 round has been announced and check education-in-russia.com / Russian House.
- Stipend for Master's under the quota: not verified from an official page (commonly cited around RUB 15,000-ish for Master's - NOT verified, do not use). Innopolis, Skoltech, HSE, ITMO, MIPT individual funding: not researched (time).
- Risks (brief, general): sanctions-related banking friction (SWIFT limits, cards), limited flights, reputational/academic recognition concerns for some employers; HEC attestation of Russian degrees normally available (unverified).
- Fit: Eligibility Likely-needs-confirmation; Competitiveness unknown; Practical feasibility Moderate; Category B (tuition + stipend, no airfare) provisional.

## 4. Flags
- Turkiye: YOK rules make IELTS useless at METU (IELTS Academic after 23 Dec 2022 not valid) and not YOK-valid at Bogazici; the applicant's IELTS 8.5 should NOT be assumed to work in Turkiye. TOEFL iBT / PTE / university test needed.
- HAT is NOT the GRE; the 50% HAT is needed for SH. HAT round 5 portal closes 22 Nov 2026 (test 13 Dec 2026): the single most time-critical item. HAT category: HAT-I.
- ETC's own calendar footnote says HAT/USAT dates were revised on 25 Aug 2026 to align with the Commonwealth portal; round 4 was moved from 2 Aug to 2 Oct registration (calendar footnote *). Third-party sites quote conflicting HAT dates; use the ETC calendar.
- SH course finder is JS-rendered; my programme list comes from per-course pages and may be incomplete (IDs >3300 partly scanned).
- Geo.tv says Russian scholarship "includes monthly stipend" yet "daily living costs borne by recipients": do not describe as fully funded without the official Russian terms.
- propakistani.pk blocked from this environment (403): item not read.

## 5. Summary additions (new records only)
| Country | Scholarship | Cat. | 2027 deadline | Status 8 Nov 2026 | Eligibility |
|---|---|---|---|---|---|
| Hungary | SH 2027/28 | B | not published; est. ~15 Jan 2027 | unannounced; HAT round 5 (reg. closes 22 Nov 2026, test 13 Dec 2026) | Confirmed |
| Turkiye | TOBB ETU MSc research scholarship | C | not published | unannounced | unverified |
| Turkiye | METU Informatics MS | C | Fall 2027 not posted (Fall 2026 was 23 Feb-27 Mar 2026) | unannounced; needs GRE/ALES, no IELTS | conditional |
| Russia | Russian Govt quota 2027/28 | B (prov.) | not confirmed (est. Dec 2026-Jan 2027, UNVERIFIED) | possibly open | conditional |
| Serbia | World in Serbia | D | 1 Jun 2026 (closed; next ~mid 2027 est.) | closed | unverified |
