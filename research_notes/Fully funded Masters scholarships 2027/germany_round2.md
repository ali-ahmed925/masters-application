# Germany Round 2 - gap-fill (universities, state fees, APS, blocked account, visa) - as of 8 Nov 2026
(Chunk 1 saved mid-task; later chunks appended below. File did not exist when coordinator asked to resume.)

## 1. Scope & method
- Opened with WebFetch (official): uni-heidelberg.de tuition-fee page and Deutschlandstipendium page; uni-saarland.de APS page; academy.rwth-aachen.de scholarships page; rwth-aachen.de scholarship database listing; b-it-center.de application page.
- BLOCKED / failed (not worked around): pakistan.diplo.de, nairobi.diplo.de, germanyinafrica.diplo.de, auswaertiges-amt.de (HTTP 400 to automated fetch, also with plain curl default UA); daad.de finance pages and daad.pk (connection reset); make-it-in-germany.com (bot-verification page); aps-pakistan.org (DNS not found); uni-tuebingen.de fee page (text truncated, fee table not reached).
- Items marked "search-snippet" come from a WebSearch result summary of an official page I could not open; treat as PARTLY VERIFIED.

## 2. Cross-cutting facts (priority items)

### 2.1 APS certificate - Pakistan
- Saarland University (official) says APS currently operates in China, Vietnam and India only; Pakistan not mentioned: https://www.uni-saarland.de/en/studies/international/further-info/certificate-authenticity-aps.html . Round-1 DAAD EPOS page likewise said only China. uni-assist Pakistan page lists HEC attestation, no APS (round 1).
- Contradicting: consultancy/blog sites (e.g. visaflow, hsconsultants, ProPakistani article) say APS mandatory for Pakistan / "Academic Evaluation Centre at German Embassy Islamabad"; a Studienkolleg blog says Pakistanis do NOT need APS. All secondary; I found NO official page requiring an APS certificate for Pakistan and no official Pakistan APS fee/processing time. The embassy's own page (pakistan.diplo.de) was blocked to me.
- Verdict: probably NOT required for university admission (uni-assist/HEC attestation route). Not 100% closed: confirm with the target university international office and the embassy/consulate Karachi checklist. Do not pay any "APS Pakistan" agent.
- Cost/processing for Pakistan: not published / unverified. (Do not use India's EUR 200 figure.)

### 2.2 Blocked account (Sperrkonto) 2026/27
- EUR 992/month = EUR 11,904/year for visa purposes (multiple commercial guides for 2026; search-snippet of DAAD/Federal Foreign Office pages states 992/month). Some sites still show EUR 934 (11,208) = outdated. Official page not opened (blocked) => PARTLY VERIFIED.
- Scholarship holders: Federal Foreign Office mission page (search-snippet, germanyinafrica.diplo.de/zadz-en/sperrkonto/388600): a recognised scholarship can replace the blocked account; if scholarship < EUR 992/month, the shortfall must be covered by a blocked account. Implication: ELIZA/relAI/SECAI at EUR 934 would leave EUR 58/month x 12 = EUR 696 gap (inference; confirm with embassy). Account opening fee approx EUR 70-150 (snippet).
- Zero-savings applicant: cannot self-fund EUR 11,904; only a scholarship letter (or a Verpflichtungserklaerung from a German resident) works. A scholarship must be confirmed BEFORE visa application.

### 2.3 German national visa fee
- EUR 75 (embassy information sheet Cairo, Feb 2025, and Accra mission; search-snippet). Waived for foreign nationals receiving a scholarship from public funds during their stay (same snippet) - plausible for DAAD/Zuse-School; not verified for foundations. Payable in local currency (PKR) at mission. Pakistan-specific page blocked. Minors half price. PARTLY VERIFIED.

### 2.4 uni-assist
- Round 1: EUR 75 first application, EUR 30 each additional per semester (uni-assist FAQ). Not re-opened this round.

### 2.5 Deutschlandstipendium (EUR 300)
- University of Heidelberg (official): EUR 3,600/yr = EUR 300/month, half federal and half private donors; income-independent; "aller Nationalitaeten"; awarded once a year for the winter semester; usually first about two semesters then up to end of degree; Master's not explicitly mentioned but not excluded; deadline on separate page: https://www.uni-heidelberg.de/de/freunde-foerderer/deutschlandstipendium/was-ist-das-deutschlandstipendium
- KIT career-service page (search-snippet): open to all nationalities, up to Master's level, EUR 300/month, one year: https://www.careerservice.kit.edu/en/studierende/foerderprogramme/deutschlandstipendium/
- Search-snippet summary of several universities: Master's students eligible in principle; international students may apply if enrolled at a participating university; deadlines/duration set by each university (e.g. Freiburg 31 Mar 2026; some universities "12 months extendable"). So YES in principle, but only AFTER enrolment; EUR 300 only; not a pre-arrival solution. Category C add-on.

### 2.6 Baden-Wuerttemberg non-EU tuition
- EUR 1,500 per semester at all BW state universities for non-EU/EEA students in undergraduate and consecutive Master's programmes (Heidelberg official page). Exemptions: asylum status, severe disability, leave of absence, practical semester; discretionary exemption up to 5% of fee-paying internationals (Heidelberg statute); hardship waiver (Erlass) under section 7 LHGebG only if unpaid and NOT for first-semester students. Scholarships are NOT listed as an exemption ground on the Heidelberg page. Exemption deadlines at Heidelberg: 15 Jul (winter) / 15 Jan (summer); Master's applicants with early deadlines may file together with admission. Source: https://www.uni-heidelberg.de/de/studium/studienorganisation/beitraege-gebuehren/studiengebuehren-fuer-internationale-studierende
- Constitutional Court of BW upheld the fee (case 1 VB 29/18, Nov 2022) (search-snippet).
- Consequence: Heidelberg, Tuebingen, Freiburg, Stuttgart, KIT, Mannheim, Konstanz, Ulm cost EUR 3,000/year tuition + semester fee on top of living costs unless a scholarship (ELIZA etc.) separately covers it - ELIZA pages do not state they pay it.

### 2.7 RWTH Aachen
- Regular RWTH Master's (e.g. Computer Science, Data Science): no tuition for international students (NRW pays), semester fee approx EUR 300 (RWTH International Academy page, search-snippet) - so low-cost route, no scholarship.
- RWTH International Academy fee-based Master's: EUR 24,000 total; Global Talent Scholarship = up to 35% of tuition, High Potential Student Grant up to 25%, deadlines 1 Mar (non-EU) via RWTHonline: https://www.academy.rwth-aachen.de/en/services/scholarships (opened). Page lists no CS/Data Science/AI programme. => D for this applicant.
- RWTH scholarship database (opened) lists for incoming Master's: Studienabschluss-Stipendium (Bachelor/Master, hardship, EUR 500/month per search-snippet, reopens 2027 - dates not verified), exchange scholarships, junior research fellowships with Asian partner universities (IIT Madras, India, Tsinghua, Korea, Japan, Taiwan, Alberta) - not Pakistan. https://www.rwth-aachen.de/go/id/dyiv/lidx/1
- b-it Bonn-Aachen: official application page lists no scholarships or tuition; deadlines MSc HCIS and Life Science Informatics 1 Mar (1 Oct start); Autonomous Systems 1 Jun / 1 Dec (recurring, year not stated); admission tied to Fraunhofer lab placement; contact info@bit-center.de. No funding found. https://www.b-it-center.de/academics/application/

### 2.8 KIT
- KIT maths page (search-snippet): KIT cannot offer stipends; non-EU EUR 1,500/semester. KIT Deutschlandstipendium available (above). Begabtenstiftung Informatik exists (eligibility for internationals unknown). No KIT-specific funded Master's found.

### 2.9 Constructor University (Bremen)
- Search-snippet of constructor.university pages: Computer Science & Software Engineering MSc tuition EUR 11,925/semester; one-off enrolment fee EUR 640 EU / 940 non-EU; merit scholarship considered automatically; Academic Achievement Scholarship up to EUR 11,000/yr (scholarships page) vs EUR 10,000 (financing page) - sources disagree; Full Tuition Talent Scholarship (100% tuition) via separate selection; early action 1 Oct 2026 - 1 Feb 2027, rolling 2 Feb - 31 Jul 2027. Even 100% tuition leaves living costs and blocked account unsolved; category C at best. (Pages to be opened in next chunk.)

### 2.10 HPI Potsdam
- Search-snippet of hpi.de: last found Master (Computer Science) international scholarship was EUR 1,100/month for up to 24 months, deadline 8 Nov 2024 (HISTORICAL 2024); official HPI scholarship page (opened round 1) lists only Bachelor scholarships for 2026/27. Not confirmed for 2027. IDE research school = PhD/postdoc only.

## 2b. Chunk 2 findings (university-level)

### 2.11 Constructor University (opened https://constructor.university/scholarships, Fall 2027)
- Full Tuition Talent Scholarship: 100% tuition for standard duration, bachelor/master applicants, selection via Global Talent Examination (must be completed by 29 Oct 2026, 14:00 UTC - PASSED 10 days ago) + application + possible interview; university application deadline "TBA". Talent Scholarship = full tuition via extended achievement award plus optional deferral (up to EUR 10,000). Academic Achievement Scholarship: up to EUR 11,000/yr, automatic, page says based on "high school GPA" (so unclear for Master's). Alumni 50% reduction only for Constructor graduates. Living costs NOT covered by any. Tuition otherwise EUR 11,925/semester (search-snippet). Category C at best (tuition only); the Talent exam deadline has passed for this round - ask admissions if a later sitting exists. Pakistani eligibility: no nationality limit seen. Upfront: none verified. Verification: Partly verified.

### 2.12 KIT Deutschlandstipendium (opened https://www.careerservice.kit.edu/en/studierende/foerderprogramme/deutschlandstipendium/)
- All nationalities; Master's eligible (Bachelor certificate used for assessment); must be enrolled at KIT and hold a German bank account; EUR 300/month for one year, half federal/half private; application window 13-30 Apr 2026 (HISTORICAL), NEXT 14-29 Apr 2027 (CONFIRMED on page); decisions Oct/Nov. So an applicant starting at KIT in WS 2027/28 can apply in Apr 2027 only if already enrolled - practically in the following year (Apr 2028) unless KIT accepts admitted-not-yet-enrolled students (unverified). Category C add-on.

### 2.13 TU Darmstadt (opened https://www.tu-darmstadt.de/studieren/studierende_tu/internationale_studierende_1/studienfinanzierung_und_stipendien_international/studienfinanzierung_stipendien/index.en.jsp)
- Graduation Scholarship: at least EUR 250/month, 1-6 months, thesis phase, GPA 2.5 or better, enrolled students only; windows 1-15 Apr and 1-15 Oct. DAAD "More Equal Opportunities" 6 x EUR 500, needs 6 months' residence in Germany. HessenFonds: refugees only. DAAD Prize: one award/yr. Page itself: each scholarship requires enrolment - applicants from abroad mostly cannot apply. => No pre-arrival funding at TU Darmstadt beyond ELIZA (round 1).
- Thomas Weiland Wissenschaftsstiftung MINT Master scholarship: search-snippet only - up to 25 scholarships for MINT students starting a Master's at a renowned German university WS 2026/27 or SS 2027, EUR 750/month, deadline reported 30 Jun (cycle unconfirmed), contact kontakt@thomas-weiland-wissenschaftsstiftung.de; TU Darmstadt page says 2025 call was for TU Darmstadt Master's; nationality rule not seen. UNVERIFIED LEAD - needs official check (see UNVERIFIED section).
- CS Master's admission (search-snippet): winter 1 Jun-15 Jul, summer 1 Dec-15 Jan. Hesse non-EU tuition: not verified.

### 2.14 TU Berlin
- No Master's scholarship for incoming international CS students found (search-snippet): DAAD Prize EUR 1,000 for enrolled students (window 15 May-31 Jul 2026, closed); ENHANCE short exchange visits EUR 934/month 1-3 months (partners Chalmers, NTNU, Polimi, RWTH, UPV, Warsaw) for enrolled TU Berlin students; Naumann-Etienne (Georgia Tech) for outgoing students. Berlin charges no non-EU tuition for most programmes (HWR example, search-snippet; not state-law verified). SBW Berlin scholarship (round 1) remains the Berlin-specific route.

### 2.15 Stuttgart
- INFOTECH Master page (search-snippet): University of Stuttgart cannot award scholarships; refers to DAAD/embassies: https://www.infotech.uni-stuttgart.de/application/requirements/ ; MSc Computer Science (English, ~40 places/yr, autonomous systems major) https://www.f05.uni-stuttgart.de/en/cs/prospective-students/msc-computerscience/ . BW EUR 1,500/semester applies (state law; Heidelberg page). Cyber Valley: no Master's scholarship found. (A search summary claimed BW has no Master's fees - WRONG; contradicted by official Heidelberg page.)

### 2.16 DAAD STIBET (search-snippet of DAAD FAQ PDFs 2024-2026, e.g. https://static.daad.de/media/daad_de/pdfs_nicht_barrierefrei/faqs_stibet_2026_anpassung_2026.pdf)
- University-administered, Federal Foreign Office money: study-completion scholarships (1-6 months, up to 12) for enrolled international students in hardship; max EUR 992/month, min partial EUR 250. Not available pre-arrival. Category C/emergency add-on; not a route in.

### 2.17 Other state tuition (partial)
- DAAD (search-snippet): Bavaria - fees for non-EU may apply and are set by each institution (TUM EUR 4,000-6,000/sem, round 1); Saxony allowed non-EU fees since 2013 (old source); Hamburg fees vary by programme (HAW example MPH EUR 2,400). Hesse and NRW: no info found except RWTH regular Master's tuition-free (above). Treat as: check each programme page's "tuition fee" line on the DAAD International Programmes database.

### 2.18 Saarland University / SIC (search-snippet of uni-saarland.de pages; https://www.uni-saarland.de/en/studies/scholarship/types.html opened - lists only FES, HSS, RLS, Deutschlandstipendium, no amounts)
- No tuition for Bachelor's and consecutive Master's; semester fee only (snippet from uni-saarland.de). Cheapest living cost among ELIZA sites.
- IMPRS-CS: "limited number of scholarships for excellent students" selectable in the SIC Master's application portal (snippet of uni-saarland.de Visual Computing MSc and SIC pages) - amount/deadline/Master's scope NOT verified; round 1 judged IMPRS-CS doctoral. UNVERIFIED LEAD - ask SIC admissions.
- Saarland Scholarship: only for students in final study phase (deadline 28 Feb / 31 Jul). Deutschlandstipendium: EUR 300, all nationalities, apply 1-30 Jun each year (snippet). Scholarship for Equal Opportunities (about EUR 500/month): listed deadline 5 Nov 2026 = just closed; requires being enrolled.
- Page-age caveat: all snippet-level.

### 2.19 Mannheim (search-snippet of uni-mannheim.de; official pages not opened - fetch failed)
- MSc Data Science (also Social Data Science, Business Informatics): non-EU tuition EUR 1,500/semester (~EUR 6,000 over 4 semesters) + semester fee approx EUR 194; Deutschlandstipendium EUR 300/month open to international students but does not cover tuition; tuition waiver/deferral only with proof of need and no other financing. No dedicated Data Science Master's scholarship found. https://www.uni-mannheim.de/en/academics/before-your-studies/programs/mannheim-master-in-data-science/

## 3. Summary table (new entries only; round-1 items not repeated)
| Country | Scholarship | Cat | Stipend | 2027 deadline | Status 8 Nov 2026 | Pakistani eligibility | Link |
|---|---|---|---|---|---|---|---|
| DE | RWTH Aachen regular MSc (Computer Science, Data Science etc.) - tuition-free route, no scholarship | C-like (no tuition; living costs self-funded) | none | RWTH general: Non-EU 1 Mar (Academy programmes); regular CS dates not checked | n/a | Open to all (no tuition for internationals, snippet) | https://www.academy.rwth-aachen.de/en/services/scholarships |
| DE | Constructor Univ. Full Tuition Talent Scholarship | C | none (tuition only) | Global Talent Exam by 29 Oct 2026 (PASSED); univ. deadline TBA; early action to 1 Feb 2027 (snippet) | exam window closed; ask about later sitting | No nationality rule seen | https://constructor.university/scholarships |
| DE | Deutschlandstipendium (KIT / Heidelberg / Saarland / Mannheim) | C add-on | EUR 300/mo | KIT 14-29 Apr 2027 (CONFIRMED); Saarland 1-30 Jun (annual, snippet); others per university | needs enrolment first | All nationalities, Master's eligible (KIT official) | https://www.careerservice.kit.edu/en/studierende/foerderprogramme/deutschlandstipendium/ |
| DE | TU Darmstadt Graduation Scholarship | C (thesis phase) | >= EUR 250/mo, 1-6 months | 1-15 Apr / 1-15 Oct | enrolled only | Yes, if enrolled | TU Darmstadt funding page above |
| DE | Thomas Weiland Wissenschaftsstiftung MINT Master | B? (unverified EUR 750/mo) | unverified | WS 2026/27 or SS 2027 only per official teaser; 2027/28 not published | UNVERIFIED | unknown | https://www.thomas-weiland.org |
| DE | DAAD STIBET | C emergency | up to EUR 992/mo, 1-6 months | per university | post-arrival only | enrolled only | DAAD FAQ PDF (above) |
| DE | HPI Potsdam MSc CS scholarship | B (hist. EUR 1,100/mo) | unverified for 2027 | 8 Nov 2024 (HISTORICAL) | no 2026/27 call found | unverified | https://hpi.de/en/studies/your-studies-at-hpi/study-with-a-scholarship/ |

## 4. Detailed records (those that merit one)

### (a) Open/closing 8 Nov 2026 - Feb 2027
No new fully/substantially funded scheme found with a deadline in this window. Constructor early-action admissions run to 1 Feb 2027 (snippet) but its Talent exam closed 29 Oct 2026. TU Darmstadt CS Master's summer-semester admission closes 15 Jan 2027 (snippet) - relevant only for a summer-2027 start with ELIZA.

### Germany - Constructor University Full Tuition Talent Scholarship
- Provider / URL: Constructor University Bremen gGmbH, https://constructor.university/scholarships
- Programs: e.g. MSc Computer Science and Software Engineering https://constructor.university/programs/graduate-education/computer-science-software-engineering (tuition EUR 11,925/semester per snippet); other data/AI MSc not checked.
- Category: C - tuition only (100%) for standard duration; Never fully funded.
- Covers: tuition | stipend none | accommodation no | airfare no | insurance no | visa no.
- NOT covered: living costs, enrolment fee EUR 940 non-EU (snippet), blocked account.
- Stipend vs cost: n/a (no stipend); Bremen about EUR 900-1,100/month self-funded (unsourced estimate).
- Proof of funds: yes for visa (EUR 11,904/yr) - fatal for a zero-savings applicant unless another stipend appears.
- Pakistani eligibility: Conditional (no nationality rule on page).
- Requirements: Global Talent Examination + application + possible interview; admission offer needed; GPA/IELTS not retrieved.
- Cycle: exam deadline 29 Oct 2026 14:00 UTC (CONFIRMED, PASSED); application deadline "TBA"; early action 1 Oct 2026-1 Feb 2027 (snippet).
- Fees: none verified.
- Fit: Eligibility Likely-needs-confirmation | Competitiveness unknown | Practical feasibility Low (no living funds).
- Verification: Partly verified (scholarships page opened; programme page snippet only).

### Germany - Deutschlandstipendium (international Master's students) - answer to coordinator question
- YES: EUR 300/month (EUR 3,600/yr; half federal, half private donors), income-independent, all nationalities, Master's eligible (KIT: official; Heidelberg: official, "aller Nationalitaeten"; Mannheim: snippet says open to international students, tuition not covered). BUT: enrolment first, university-set windows (KIT 14-29 Apr 2027; Heidelberg once a year for WS; Saarland 1-30 Jun), duration about 1 year renewable. Category C add-on; cannot meet visa funds proof.

## 5. Closed - next cycle
- Constructor Talent Exam (29 Oct 2026) - next sitting unannounced.
- TU Darmstadt Graduation Scholarship Oct 2026 window closed; next 1-15 Apr 2027 (enrolled only).
- TU Berlin DAAD Prize (31 Jul 2026), Saarland Equal Opportunities (5 Nov 2026): enrolled students only, irrelevant pre-arrival.

## 6. UNVERIFIED leads
- Thomas Weiland Wissenschaftsstiftung MINT Master scholarships: official TU Darmstadt page and thomas-weiland.org teaser confirm up to 25 federal-level MINT Master scholarships for WS 2026/27 or SS 2027 starters (https://www.tu-darmstadt.de/thomas-weiland-stiftung). EUR 750/month and 30 Jun deadline appear only in a search listing. Nationality/international eligibility not stated. Email kontakt@thomas-weiland-wissenschaftsstiftung.de. Worth asking: could fit a summer-2027 start (e.g. ELIZA 25 Apr cut-off combos).
- Saarland IMPRS-CS Master's scholarships (see 2.18).
- HPI Master scholarship (EUR 1,100/mo historical, 8 Nov 2024 deadline): ask studinfo@hpi.de whether a 2027 round exists.
- Baden-Wuerttemberg-Stipendium (EUR 700/mo): appears to be for outgoing exchange, not incoming degree students.
- Begabtenstiftung Informatik (KIT), Porsche IT Campus RWTH scholarship, Studienabschluss-Stipendium RWTH (EUR 500/mo hardship, final phase): details not opened.

## 7. No realistic path (one line each)
- KIT, Stuttgart, Mannheim, Heidelberg: no university-funded Master's scholarship for incoming internationals found; BW charges EUR 1,500/semester (Heidelberg official; KIT snippet; Mannheim snippet). Stuttgart INFOTECH page says the university cannot award scholarships.
- RWTH/b-it, TU Berlin, TU Darmstadt (beyond ELIZA), Hamburg, Paderborn, Bielefeld, Passau, Ulm, Bonn/Lamarr, Goettingen, Jena, Kiel, Osnabrueck, Konstanz, FAU, Freiburg (beyond ELIZA), LMU (beyond relAI), Leipzig, Tuebingen (beyond ELIZA): either no incoming-Master's scholarship found in the pages I reached, or NOT researched (Hamburg, Paderborn, Bielefeld, Passau, Ulm, Bonn, Goettingen, Jena, Kiel, Osnabrueck, Konstanz, FAU, Freiburg, LMU, Leipzig were not searched - search/fetch budget; no claim made).
- DAAD-HEC joint, Hochschulpartnerschaften: not re-opened this round; DAAD Pakistan list in round 1 shows no CS Master's.

## 8. Flags
- Search-engine summary for Stuttgart claimed BW has no Master's fees: wrong (official Heidelberg page: EUR 1,500/semester for consecutive Master's).
- APS: commercial sites and some blogs claim it is mandatory for Pakistan; official university page (Saarland) names only China, Vietnam, India. No official Pakistan APS fee/time found - treat any paid "APS Pakistan" service with caution.
- Blocked account: EUR 934 (11,208) still appears on older sites; 2026 commercial guides say EUR 992 (11,904). Official page blocked to me; confirm on the Karachi consulate checklist.
- Scholarship below EUR 992/month (ELIZA/relAI/SECAI EUR 934) may require topping up the blocked account for the difference (Federal Foreign Office snippet) - inference, confirm.
- Constructor's Academic Achievement Scholarship: EUR 11,000 (scholarships page) vs EUR 10,000 (financing page, snippet); page says selection is on "high school GPA".
- Blocked/unreachable this round: auswaertiges-amt.de and *.diplo.de (HTTP 400), daad.de/daad.pk (connection reset), make-it-in-germany.com (bot check), aps-pakistan.org (DNS), uni-mannheim.de fee page and Tuebingen fee page (fetch failed/truncated). Not worked around.
