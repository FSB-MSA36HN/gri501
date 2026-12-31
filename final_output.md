# **CAPSTONE PROJECT PROPOSAL**

**Semi-Deterministic LLM Reasoning via Constraint Solving for Explainable Fortune-Telling Applications: A Case Study of Vietnamese Date Selection**

*(Suy luận bán tất định bằng mô hình ngôn ngữ lớn thông qua giải bài toán ràng buộc cho các ứng dụng xem bói có giải thích: Nghiên cứu trường hợp chọn ngày theo phong tục Việt Nam)*

**Lecturer:** Lê Minh Đức  
**Group:** 6  
**Group members:**

| Member | Student ID | Responsibility |
|---|---|---|
| Tô Thanh Hải | [to be added] | Background, related work and Zotero literature review |
| Phạm Ngọc Hòa | hoa25ms13299 | Project frame, integration and final document coordination |
| Đỗ Quang Hiệp | 25MS13293 | Proposed solution, architecture and technology |
| Trịnh Đức Dương | [to be added] | Research methodology, project plan and risk management |
| Ngô Anh Đức | [to be added] | Evaluation, results, limitations and presentation review |

**Product:** Ngày Lành  
**Hanoi, 2026**

# **1. Introduction**

Choosing a date for a wedding, an engagement ceremony (*lễ ăn hỏi*) or a shop opening (*khai trương*) is still an important family decision in Vietnam. Many families consult the lunisolar calendar and a set of traditional conventions: they avoid certain lunar days, prefer days labelled *Hoàng đạo*, check whether the day clashes with the birth year of the bride or the owner, and avoid the seventh lunar month. At the same time, they have practical constraints such as weekends, venue availability and travel. Today this reasoning is done by hand with almanac websites, printed calendars or advice from relatives, and the result is rarely explained.

Large language models (LLMs) can understand informal Vietnamese requests, so it is tempting to ask a chatbot to pick the date. Recent research shows, however, that LLMs frequently violate constraints in planning and scheduling tasks [1]–[3] and that their explanations need not reflect how an answer was produced [4]. This project therefore proposes a hybrid system in which the LLM only translates the request into a formal constraint specification, while a constraint solver computes the dates, an independent checker verifies them, and conflict-explanation algorithms explain requests that cannot be satisfied. The system is delivered as a web application named **Ngày Lành** and evaluated on a new Vietnamese benchmark and in a small user study.

The proposal is organised as follows. Section 1 defines the problem, the objectives, the research questions and the scope. Section 2 summarises the related work. Section 3 describes the proposed solution, its architecture, the technologies and the research methodology. Section 4 presents the project plan and the feasibility assessment, Section 5 the preliminary and expected results, and Section 6 the evaluation plan, including data collection and analysis.

## **1.1. Problem Description**

**Real-world problem.** A user who wants a date by Vietnamese custom must combine two kinds of information. The first is personal: the window of acceptable dates, preferred weekdays, dates that are already taken, and the birth years of the people involved. The second is conventional: rules from the almanac tradition such as avoiding the *Tam nương* days (lunar days 3, 7, 13, 18, 22 and 27), the *Nguyệt kỵ* days (5, 14 and 23), days whose earthly branch is in direct opposition (*lục xung*) to a person's birth-year branch, and the "ghost month" (the seventh lunar month). These rules depend on an accurate conversion to the Vietnamese lunisolar calendar, which follows the Chinese rules computed for the UTC+7 meridian [5], [6], and several of them are defined differently by different almanacs. When the user's wishes cannot all be met, which happens easily in a short window, the user also needs to know which wishes conflict and what the cheapest compromise is.

**Context and who is affected.** The problem lies at the intersection of software engineering for decision-support systems and trustworthy artificial intelligence. It affects couples and their families, wedding planners, small-business owners planning an opening, and developers of calendar applications that serve Vietnamese users. Existing perpetual-calendar (*lịch vạn niên*) websites offer day-by-day look-up but do not accept free-text requests, do not combine personal and conventional constraints, do not say which tradition a rule comes from, and do not explain why no date fits. General-purpose chatbots accept free text but give no guarantee that the proposed date satisfies the stated constraints.

**Research gap.** Neuro-symbolic systems that translate natural language into a formal specification and delegate reasoning to a solver have shown clear benefits for logical reasoning, planning and optimisation [7]–[10]. Most of them, however, treat an unsatisfiable specification as a failure instead of explaining it, although the constraint-programming literature provides mature algorithms for minimal conflicts and minimal corrections [11]–[13]. A recent travel-planning system uses solver feedback on unsatisfiable queries to suggest changes [14], but we found no system that separates constraints the user owns from constraints that may be relaxed, attaches a source and a version to culturally dependent rules, supports Vietnamese, and evaluates explanations with users. Chapter 2 of the thesis (the literature review, delivered with this proposal) documents five gaps in detail.

**Importance and urgency.** A wrong date has social and financial costs: venues are booked months ahead and invitations are printed early. Users also deserve to know that recommendations follow conventions they chose, not a claimed prediction of fortune. As LLM chatbots become the default interface for such questions, the risk of confident but unverified answers grows, which makes a verifiable and explainable alternative timely. The project also produces reusable research assets: a Vietnamese benchmark with infeasible requests and a design that can be transferred to other convention-rich scheduling problems.

## **1.2. Research objectives**

The **main objective** of the project is *to design, implement and evaluate, within 24 weeks, a hybrid LLM and constraint-reasoning system that recommends dates for weddings, engagements and business openings according to user-selected Vietnamese convention profiles, returns only dates verified against the stated constraints, and explains infeasible requests with minimal conflicts and cost-optimal relaxations.* The main objective is broken down into three specific objectives that follow the SMART criteria (Table I).

**TABLE I.** SPECIFIC OBJECTIVES AND THEIR SMART CRITERIA

| ID | Specific objective | Measure of success | Deadline |
|---|---|---|---|
| SO1 | *To construct* the knowledge and reasoning core: a calendar engine, a versioned rule table with sources and convention profiles, the DateSpec constraint language, a CP-SAT solver with ranking and an independent checker. | ≥ 15 rules in ≥ 3 profiles, each rule with ≥ 1 cited source and a verification status; lunar dates and Can Chi agree 100% with an independent reference table for 1900–2100; 100% of returned dates pass the independent checker on the benchmark. | Week 10 |
| SO2 | *To construct* the conflict-explanation mechanism: QuickXplain minimal unsatisfiable subsets with the user's protected constraints as background, minimum-cost minimal correction sets over relaxable constraints, and Vietnamese explanations with relaxation suggestions. | 100% of returned MUSes pass the minimality check and 100% of returned MCSes match the cost of an exhaustive oracle on all infeasible benchmark items; no suggestion ever relaxes a protected constraint. | Week 14 |
| SO3 | *To examine* the system empirically: build the VietDateBench benchmark and compare parser variants and baselines; run a user study of the explanations. | Benchmark with ≥ 600 template-based items and 100–150 independently written items, ≥ 20% infeasible; ≥ 3 repeated runs per stochastic configuration with 95% bootstrap confidence intervals; user study with 15–20 participants using SUS and explanation-satisfaction items. | Week 19 |

**Research questions.** Following the course guidance, the project answers three research questions, each in one chapter of the thesis (Table II).

- **RQ1.** What approaches exist for turning natural-language, culture-specific scheduling requests into correct and explainable decisions, and what are their advantages and disadvantages with respect to correctness, explainability, handling of over-constrained requests and support for Vietnamese? *(Answered in Chapter 2 – Literature Review.)*
- **RQ2.** How can a hybrid architecture, in which an LLM only translates Vietnamese requests into a typed constraint specification and a constraint solver with an independent checker computes, verifies and explains the dates, be designed and implemented so that every recommended date and every conflict explanation can be traced to user-selected convention rules? *(Answered in Chapter 3 – Design and Implementation.)*
- **RQ3.** To what extent does the proposed pipeline improve specification accuracy, the constraint-satisfaction rate of the returned dates, and the correctness and perceived quality of conflict explanations, compared with LLM-only, LLM with chain-of-thought and SatLM-style baselines? *(Answered in Chapter 4 – Results and Discussion.)*

**TABLE II.** ALIGNMENT OF RESEARCH QUESTIONS, OBJECTIVES, METHODS AND THESIS CHAPTERS

| RQ | Objective | Method | Chapter |
|---|---|---|---|
| RQ1 | MO (foundation for SO1–SO3) | Structured literature review with keyword search, snowballing and reference verification | Chapter 2 |
| RQ2 | SO1, SO2 | Design science: requirements, architecture, implementation, unit and randomised property testing, oracle checks | Chapter 3 |
| RQ3 | SO3 | Controlled experiments on VietDateBench with baselines and ablations; bootstrap confidence intervals; within-subjects user study | Chapter 4 |

The full alignment matrix, including the hypotheses and metrics for each question, is kept in the project repository (`internship-course/alignment_matrix.xlsx`).

## **1.3. Scope of the Project**

The project title is general, but the experiments are deliberately limited so that they can be completed and evaluated rigorously in 24 weeks. Table III lists what is included and what is not.

**TABLE III.** SCOPE OF THE PROJECT

| Included | Not included |
|---|---|
| Two event families: wedding/engagement and business opening | Funerals, house building, travel, and other event types (the DSL allows them, but they are not evaluated) |
| Vietnamese requests in free text, with or without diacritics | Speech input; languages other than Vietnamese |
| Day-level selection within a window of up to one year | Selection of hours (*giờ hoàng đạo* is displayed but not optimised) |
| Rule table with ≥ 15 convention rules and ≥ 3 selectable profiles, each rule with sources and a verification status | A knowledge graph; claims that one tradition is correct |
| Unary constraints on single days (one event per request) | Multi-event constraints such as a minimum gap between engagement and wedding (described as an extension) |
| Simple clarification when a required field is missing or has low confidence | Multi-turn dialogue management and value-of-information question selection |
| Parser variants: zero-shot, few-shot, QLoRA fine-tuning of a small open model, with and without schema-constrained decoding | Training a new language model from scratch |
| Web application, REST API, benchmark, user study with 15–20 participants | Mobile apps, user accounts and payment; large-scale deployment |

The project also observes a **scientific boundary**: the system reports what a selected convention says about a day; it does not predict fortune, destiny or the success of a marriage or business. This statement is shown in the user interface and documented in the ethics statement.

# **2. Background and Related Work**

This section summarises the background concepts and the state of the art; the full review is Chapter 2 of the thesis, which covers 117 verified references.

**Vietnamese calendar and date-selection conventions.** The Vietnamese calendar is lunisolar: months begin at the new moon, the year has 12 or 13 months, and the leap month is placed using the 24 solar terms (*tiết khí*). Because the calculation uses the UTC+7 meridian, Vietnamese and Chinese calendars occasionally differ, for example in the date of the Lunar New Year. Hồ Ngọc Đức's algorithm, based on astronomical formulas by Meeus, is the de facto open reference implementation [5], [15], and the general theory is given by Reingold and Dershowitz [6]. Each day is labelled with a stem–branch pair from the sexagenary cycle (*Can Chi*), one of the 12 officers (*Trực*), and one of 12 spirits, six of which mark *Hoàng đạo* days. The conventions descend from the almanac tradition codified in the eighteenth-century *Xieji Bianfang Shu* [16] and are studied by historians as cultural practice [17]. In this project they are encoded as rules that users choose, not as facts.

**LLMs as planners.** Prompting techniques such as chain-of-thought and self-consistency improve multi-step reasoning [18], [19], but planning benchmarks show their limits. On TravelPlanner, the best agent in the original study reached a final pass rate of only 0.6% [2]; NATURAL PLAN reports low accuracy on calendar scheduling [3]; and LLMs struggle to correct their own reasoning without external feedback [20], [21]. The LLM-Modulo position argues that LLMs should generate candidates for sound external verifiers [22].

**Formalise-then-solve.** SatLM, Logic-LM and LINC translate problems into declarative specifications for SAT, SMT, logic or theorem-proving engines [7], [8], [23]; LLM+P translates tasks into PDDL [9]; and OptiMUS and LLMFP formulate optimisation models [10], [24]. Constraint programming has been proposed as the natural target for such modelling [25], [26]. These systems make reasoning sound with respect to the specification, but the translation step can still be wrong, and infeasible requests are usually not explained.

**Explaining infeasibility.** A minimal unsatisfiable subset (MUS) is a set of constraints that cannot hold together while every proper subset can; a minimal correction set (MCS) is a minimal set whose removal restores feasibility. MUSes and MCSes are related by minimal hitting-set duality [12], [27]. QuickXplain finds a preferred minimal conflict and supports background constraints that are never blamed [11]; MARCO enumerates MUSes and MCSes [13]; and feasibility-restoration work repairs constraint models with user feedback [28]. Explanations that are contrastive and selective are preferred by people [29].

**Clarification, structured output and adaptation.** LLM confidence can be estimated from agreement between sampled outputs [30], [31], and asking clarifying questions improves interactive semantic parsing [32], [33]. Constrained decoding guarantees that output follows a grammar or a JSON schema [34]–[36], although strict formats can reduce reasoning quality [37]. QLoRA makes fine-tuning of open models feasible on a single GPU [38], [39]. Vietnamese has strong language resources [40], [41], but we found no benchmark for Vietnamese scheduling requests.

Table IV compares representative approaches with the proposed system.

**TABLE IV.** COMPARISON OF REPRESENTATIVE APPROACHES WITH THE PROPOSED SYSTEM

| Approach | Verified answer | Explains infeasibility | Cost-optimal repair | Protected user constraints | Vietnamese |
|---|---|---|---|---|---|
| LLM only, chain-of-thought [18] | No | No | No | No | Partly |
| SatLM, Logic-LM [7], [8] | Yes (w.r.t. specification) | No | No | No | No |
| LLM + SMT travel planning [14] | Yes | Yes (solver feedback) | Partly | No | No |
| QuickXplain, MARCO [11], [13] | n/a (no language input) | Yes | Partly | Yes (QuickXplain background) | n/a |
| Perpetual-calendar websites | Look-up only | No | No | No | Yes |
| **Proposed system** | **Yes (independent checker)** | **Yes (MUS)** | **Yes (min-cost MCS)** | **Yes** | **Yes** |

From this analysis, five gaps follow: (G1) no representation of convention-dependent rules with provenance; (G2) no protected and guaranteed recovery from infeasibility; (G3) no Vietnamese benchmark; (G4) few comparisons with LLM-only baselines on the same infeasible items and few human evaluations of explanations; and (G5) syntactic validity is often reported in place of semantic correctness. G1 is addressed by SO1, G2 by SO2, and G3–G5 by SO3.

# **3. Proposed Solution**

The proposed solution follows the principle "the language model translates, the solver decides". The LLM never chooses a date: it produces a typed specification that the user can inspect, and every date shown to the user is computed and re-verified by deterministic components. This design directly addresses the problems identified in Section 2: answers are sound with respect to the specification, explanations are computed rather than generated, and conventions are explicit, cited and selectable.

## **3.1. Solution Description**

The solution has seven main components.

1) **LLM parser.** It converts a Vietnamese request into a *DateSpec* JSON object: event type, date window, persons with birth years, and three groups of constraints. Three variants are compared: zero-shot prompting, few-shot prompting, and a small open model adapted with QLoRA (Qwen2.5, 1.5B–7B parameters depending on the available hardware). Each variant can run with or without schema-constrained decoding. A deterministic rule-based parser is kept as a non-LLM reference.
2) **Validator and clarification.** A Pydantic schema with 19 constraint types rejects malformed or inconsistent specifications. In self-consistency mode, confidence is estimated from the agreement of several sampled parses. The system asks short clarifying questions when a required field (event type or date window) is missing, when a birth year needed by the age rules is missing, or when the confidence of a field is low.
3) **Calendar engine.** It computes, for each day, the lunar date with leap months, the Can Chi of day, month and year, the solar term, the Trực, the Hoàng đạo/Hắc đạo spirit and the auspicious hours, using Hồ Ngọc Đức's algorithm at UTC+7. The engine is cross-checked against an independent reference table for 1900–2100.
4) **Rule table and profiles.** Each convention rule is a row with an identifier, a definition, sources, a verification status (verified, verified variant, disputed, unverified) and a version. A profile assigns every rule to the relaxable group with a cost, to the soft group with a weight, or switches it off. The calendar-convention choices and their sources are documented in the project repository (`docs/conventions-decision.md`).
5) **CP-SAT solver.** It selects exactly one day from the candidate window, enforces all protected and relaxable constraints, maximises the weighted soft score, and enumerates the top-*k* days.
6) **Independent checker.** It recomputes each returned day from a fresh calendar record and confirms, without using the solver, that every active constraint holds. It also checks the ranking order and compares the number of feasible days with an exhaustive count.
7) **Explanation module.** If no day exists, QuickXplain finds a minimal conflict with protected constraints treated as background, a CP-SAT optimisation finds the cheapest relaxation over the relaxable constraints, and the module fills fixed Vietnamese templates with this evidence. No LLM writes the explanation, so each statement can be traced to a constraint. The output contains up to three relaxation suggestions with the number of dates each would yield and, where possible, a suggestion to extend the date window.

**Formal model.** Let *D* be the set of candidate days, *H<sub>p</sub>* the protected constraints stated by the user, *H<sub>r</sub>* the relaxable constraints (normally convention rules) with costs, and *S* the soft preferences with weights. Each constraint *c* is a predicate *p<sub>c</sub>(d)* on a day. The request is feasible if at least one day satisfies all of *H<sub>p</sub>* ∪ *H<sub>r</sub>*; feasible days are ranked by the score σ(d) = Σ<sub>s∈S</sub> w<sub>s</sub> p<sub>s</sub>(d). For an infeasible request, the minimum relaxation cost is

cost\* = min<sub>d∈Sat(Hp)</sub> Σ<sub>c∈Hr</sub> cost(c) · [p<sub>c</sub>(d) = 0]          (1)

Because all constraints in scope are unary, this quantity can also be computed by exhaustive enumeration, which gives an exact oracle for testing the solver. CP-SAT is still preferred to plain filtering because it provides uniform ranking and top-*k* enumeration, assumption-based unsatisfiable cores, cost optimisation for relaxations, and a direct path to non-unary constraints such as the spacing between an engagement and a wedding [42].

**Worked example.** A bride born in 1998 (Mậu Dần, so days with branch Thân are in opposition) asks for a wedding between 9 and 20 January 2027, which lies in the twelfth lunar month of the Bính Ngọ year; 16 January is unavailable (protected constraint *c<sub>0</sub>*). She wants a weekend (*c<sub>1</sub>*, cost 3), and the profile requires a Hoàng đạo day (*c<sub>2</sub>*, cost 2), no clash with the bride's age (*c<sub>3</sub>*, cost 4) and no Tam nương day (*c<sub>4</sub>*, cost 1). Table V shows the four weekend days, computed with the calendar engine.

**TABLE V.** WEEKEND DAYS IN THE WORKED EXAMPLE AND THE CONSTRAINTS THEY VIOLATE

| Date | Lunar date | Day Can Chi | Spirit of the day | Violates |
|---|---|---|---|---|
| Sat 09/01/2027 | 2/12 | Mậu Tý | Thiên Hình (Hắc đạo) | c<sub>2</sub> |
| Sun 10/01/2027 | 3/12 | Kỷ Sửu | Chu Tước (Hắc đạo) | c<sub>2</sub>, c<sub>4</sub> |
| Sat 16/01/2027 | 9/12 | Ất Mùi | Huyền Vũ (Hắc đạo) | c<sub>0</sub>, c<sub>2</sub> |
| Sun 17/01/2027 | 10/12 | Bính Thân | Tư Mệnh (Hoàng đạo) | c<sub>3</sub> |

No day satisfies every constraint. The unique MUS is {c<sub>1</sub>, c<sub>2</sub>, c<sub>3</sub>}: each weekend day is either a Hắc đạo day or clashes with the bride. The three MCSes are {c<sub>1</sub>}, {c<sub>2</sub>} and {c<sub>3</sub>}, with costs 3, 2 and 4. The cheapest repair relaxes the Hoàng đạo requirement and yields Saturday 9 January; relaxing the weekend wish instead yields 11, 12 and 19 January, and relaxing the age-clash rule yields 17 January. The system shows this contrast to the user and never proposes 16 January, because *c<sub>0</sub>* is protected.

**How the solution meets the goals.** SO1 is met by the calendar engine, the rule table, the DSL, the solver and the checker; SO2 by the explanation module; and SO3 by the benchmark generator, the evaluation runner and the user-study materials. The separation of translation from decision makes it possible to measure each stage separately, which RQ3 requires.

## **3.2. Software Architecture (General)**

The system uses a **client–server architecture** with a **modular monolith** on the server side. A microservice design was considered but rejected because the components share one in-memory calendar model, the expected load is small, and a single deployable unit is easier to test and to reproduce for examiners. Fig. 1 shows the containers and Fig. 2 the processing pipeline.

![Fig. 1](images/c4_container.png)

*Fig. 1. Container view of the Ngày Lành system (C4 model, level 2).*

The **web application** (Next.js) provides the planner, the result list with reasons, the conflict view with relaxation suggestions, a day-detail view, a lunisolar calendar, a rule browser and a profile comparison; it shows only results computed by the backend, which it reaches through a same-origin proxy, so that every date and explanation on screen is traceable to the engine. The **API service** (FastAPI) exposes the REST endpoints `/api/parse`, `/api/solve`, `/api/plan`, `/api/profiles`, `/api/rules`, `/api/calendar/{date}` and `/api/export/ics`. The **reasoning engine** is a Python package with the modules calendar, dsl, rules, parser, solver and explain. The **rule table and profiles** are YAML files versioned in Git, so every result can be traced to a rule version. The **evaluation command-line tool** runs the benchmark, computes metrics and confidence intervals, and stores run logs. The **LLM endpoint** is either an OpenAI-compatible API or a locally served open model with a QLoRA adapter.

![Fig. 2](images/pipeline.png)

*Fig. 2. Processing pipeline: the LLM produces only a typed specification, and deterministic components compute, verify and explain the answer.*

A request travels as follows. The web application sends the text to `/api/plan`. The parser returns a DateSpec and field confidences; if a required field is missing, the API returns clarification questions, and the user's answers are sent back with the next call. Otherwise the engine expands the specification with the rules of the selected profile, compiles one allowed-day vector per constraint, and calls CP-SAT. If the request is feasible, the checker verifies the top-*k* days and the API returns them with reasons (rule, source, and whether the rule is satisfied). If it is infeasible, the explanation module returns the MUS, the minimum-cost MCS, the explanation text and the suggestions. The detailed design (C4 context, container and component views, sequence diagrams, data model and API specification) is in the Software Architecture and Design Document.

## **3.3. Technology and Tools Used**

Table VI lists the main technologies and the reasons for choosing them.

**TABLE VI.** TECHNOLOGIES AND TOOLS WITH THE RATIONALE FOR THEIR SELECTION

| Area | Technology | Rationale |
|---|---|---|
| Programming language (backend) | Python 3.11+ | Mature libraries for constraint solving, LLMs and statistics; same language for engine, experiments and API. |
| Constraint solver | Google OR-Tools CP-SAT [43] | Free and open source; supports optimisation, solution enumeration and assumption-based unsatisfiable cores [42]. |
| API framework | FastAPI, Pydantic v2 | Typed request models generate an OpenAPI specification and a JSON schema for the DSL; asynchronous and lightweight. |
| Calendar | Port of Hồ Ngọc Đức's algorithm [5] | Open, documented, uses UTC+7; can be cross-checked against independent tables. |
| LLM access | OpenAI-compatible chat API; Hugging Face Transformers, PEFT and bitsandbytes for QLoRA [38]; Ollama and MLX for local runs on Apple Silicon | Allows the same prompts to run on a commercial API and on a local open model. |
| Open model | Qwen2.5-Instruct, 1.5B–14B [44] | Multilingual including Vietnamese; the small versions can be fine-tuned on modest hardware, and the 7B and 14B versions run locally with prompting. |
| Constrained decoding | JSON-schema mode of the API or a grammar-constrained decoder [34], [45] | Guarantees syntactically valid DateSpec output, which is measured separately from semantic accuracy. |
| Frontend | Next.js 15, React 19, TypeScript, Tailwind CSS 4 | Component-based, typed, fast to build an attractive and responsive Vietnamese interface; server-side proxy to the API removes the need for browser CORS. |
| Testing | pytest, randomised property tests, Vitest, Playwright | Unit, property, component and end-to-end tests; exhaustive oracles for MUS/MCS checks. |
| Statistics | NumPy, SciPy, Matplotlib | Bootstrap confidence intervals, paired tests and plots. |
| Deployment | Docker Compose, Make, GitHub Actions | Reproducible local start-up for examiners; automated tests before each deployment. |
| Writing and references | Zotero/BibTeX, LaTeX (IEEEtran), Word | IEEE reference style as required by the course. |
| Project management | Git, GitHub issues/projects, weekly log | Traceable progress and supervisor communication. |

## **3.4. Research Methodology**

**Overall approach.** The project follows **design science research** [46], [47], which is suited to software-engineering projects whose main contribution is an artefact that must be shown to solve a real problem [48]. The artefact (the Ngày Lành system and its DSL) is evaluated with **controlled experiments** [49] and a small **user study**, so the overall design is mixed-methods: quantitative metrics for correctness and qualitative feedback for usefulness. A pure survey or a qualitative study alone could not show that the artefact is correct, and a pure experiment without an artefact would not answer RQ2.

**Development and research process.** The project applies the six activities of the design science process model [47], shown in Fig. 3. The problem is identified in Section 1 and in the literature review, and the objectives are set in Section 1.2. The artefact is then designed and developed in two-week increments, demonstrated end to end, and evaluated. Evaluation findings such as defects, convention decisions and parser errors lead back to a new design iteration. The last activity communicates the results in the thesis, the paper and the released benchmark.

![Fig. 3](images/dsr_process.png)

*Fig. 3. Design science research process of the project, with the feedback loop from evaluation to design.*

**Technical and user evaluation.** The parser and the reasoning core are evaluated separately. The core is tested with gold specifications, which isolates solver and explanation errors, and the parser is tested by comparing its output with the gold specification. The full pipeline is then compared with the baselines. The user study examines what these tests cannot show, namely whether people understand the explanations and find them useful. Section 6 gives the criteria.

**Data sources.** The project uses four kinds of data: almanac sources for the rule table, an external reference calendar for cross-checking, benchmark requests with gold specifications, and anonymous user-study responses. Section 6 describes how the benchmark and study data are collected and analysed.

**Ethics and data management.** The benchmark contains synthetic requests with random birth years and no names. The web application has no user accounts and does not store requests on the server. User-study participants are adult volunteers who give informed consent, work on fictitious scenarios and may withdraw at any time; consent forms are kept apart from the study data. Whether formal ethics approval is required must be confirmed with the supervisor before the study starts. Material drafted with generative AI is labelled as such and is not counted as independent human data.

**Limits of the method.** The benchmark is largely generated from templates, so high scores on it do not prove performance on real requests. The checker does not use the solver, but it shares the rule predicates with it, so an error in a rule definition would not be detected by the checker; such errors are addressed by source verification and reference tables. A study with 15–20 participants supports exploratory conclusions only.

# **4. Project Plan**

The project runs for 24 weeks and is organised in six phases that overlap where work can proceed in parallel. Writing starts early: the literature review is drafted in weeks 4–8 and Chapter 3 in weeks 14–17, so that the final weeks are reserved for results, revision and the defence. Progress is recorded in a weekly log, and every supervisor meeting produces minutes with agreed actions; templates for both are included with this proposal.

**Status at submission.** A working prototype of the application, the reasoning engine and the template benchmark was built before the 24-week plan starts, and Section 5.1 reports its first results. The prototype lowers the technical risk but does not replace the plan: each component still has to be reviewed, documented and accepted at its milestone. The independent challenge set, the remaining repeated runs and the user study are still open.

## **4.1. Main development stages**

**Development process.** The phases below implement the design science process described in Section 3.4. Development is iterative, in two-week increments; the first end-to-end demonstration takes place in week 10, the main evaluation in weeks 15–19, and the thesis and paper are written in parallel until week 24. Each increment ends with tests and a supervisor review.

**Work organisation.** The five members share the work as shown in Table VII. Each member prepares the first complete draft of the assigned sections, checks the evidence behind them and presents them in the defence. Every member reads the whole document before submission.

**TABLE VII.** TEAM RESPONSIBILITIES

| Member | Sections | Main responsibilities |
|---|---|---|
| Phạm Ngọc Hòa | 1 and integration | Problem, objectives, research questions and scope; terminology and final consistency check |
| Tô Thanh Hải | 2 and References | Literature search and verification, Zotero library, comparison of approaches and research gap |
| Đỗ Quang Hiệp | 3.1–3.3 | Processing pipeline, DateSpec, architecture, technologies and consistency with the implementation |
| Trịnh Đức Dương | 3.4 and 4 | Research methodology, schedule, milestones, resources and risks |
| Ngô Anh Đức | 5 and 6 | Expected and preliminary results, metrics, experiments, limitations and rehearsal checklist |

**Phase 1 – Inception and requirements (weeks 1–4).** The topic, scope and supervisor are confirmed; the repository and logbook are set up; the literature is searched and every reference is verified; and the requirements are analysed in a Software Requirements Specification with use cases and non-functional requirements. The phase ends with the approved proposal (milestone M1).

**Phase 2 – Knowledge modelling and design (weeks 3–8).** The convention rules are collected from almanac sources and encoded in the rule table with sources, verification status and profiles; the calendar engine is implemented and cross-checked against reference tables; the DateSpec language and its JSON schema are specified; the architecture and design document is written; and Chapter 2 is drafted (M2).

**Phase 3 – Core development (weeks 5–12).** The CP-SAT model, the ranking and the independent checker are implemented, followed by the QuickXplain MUS, the minimum-cost MCS and the Vietnamese explanations. The LLM parser is implemented with prompting, schema-constrained decoding and clarification. The FastAPI backend implements the API contract, and the Next.js web application implements the planner, results, conflict, calendar and rule screens. The first end-to-end demonstration is given in week 10 (M3) and the system is feature-complete in week 12 (M4).

**Phase 4 – Benchmark and experiments (weeks 9–19).** VietDateBench is generated with paraphrases and perturbations, and an independent challenge set is written and double-annotated. A small open model is fine-tuned with QLoRA; the baselines are implemented; the main experiments and ablations are run with repeated runs and bootstrap confidence intervals; and the user study is piloted, run and analysed. Results are frozen in week 19 (M5).

**Phase 5 – Testing and deployment (weeks 5–20).** Unit, randomised property and integration tests are written continuously alongside the code; performance and robustness tests are run in weeks 18–19; and the system is containerised for a reproducible demonstration.

**Phase 6 – Writing, publication and defence (weeks 14–24).** Chapters 3 and 4, then Chapters 1 and 5 and the abstract are written; the survey and position paper is prepared for submission to an IEEE conference; the full draft is sent to the supervisor in week 22 (M6); and the thesis is revised and the defence slides and demonstration video are prepared for week 24 (M7).

## **4.2. Expected schedule (preliminary)**

Table VIII lists the milestones and Fig. 4 shows the Gantt chart. The editable chart (`internship-course/gantt_24_weeks.xlsx` in the project repository) computes calendar dates from the actual start date; with a start on 4 January 2027, week 5 contains the Lunar New Year (6 February 2027) and the holiday continues into week 6, and the tasks that span it include one week of slack.

**TABLE VIII.** PROJECT MILESTONES

| ID | Week | Milestone | Evidence |
|---|---|---|---|
| M1 | 4 | Proposal approved | Approved proposal; supervisor sign-off in the meeting minutes |
| M2 | 8 | Chapter 2 draft and design baseline | Chapter 2 draft; SRS and design document v1; rule table v1 |
| M3 | 10 | First end-to-end demonstration | Demo video of parse, solve and explain; API contract tests pass |
| M4 | 12 | Feature-complete system | All functional requirements implemented; test report |
| M5 | 19 | Experiments and user study frozen | Result tables with confidence intervals; user-study data set |
| M6 | 22 | Full thesis draft | Chapters 1–5 sent to the supervisor |
| M7 | 24 | Final submission and defence | Final thesis, slides, demonstration, code archive |

![Fig. 4](images/gantt_24_weeks.png)

*Fig. 4. Gantt chart of the 24-week plan; diamonds mark milestones M1–M7.*

## **4.3. Feasibility Assessment**

**Technical challenges and workarounds.** The main technical risks and the planned responses are summarised in Table IX; the complete risk register with probability, impact, owner and trigger is kept in the project repository (`internship-course/risk_register.xlsx`).

**TABLE IX.** MAIN RISKS AND MITIGATION

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| Almanac sources disagree on rule definitions | High | Medium | Record every variant with its source; expose variants as parameters and profiles; document every choice. |
| Calendar conversion errors (leap months, UTC+7 boundaries) | Low | High | Use Hồ Ngọc Đức's algorithm; cross-check 1900–2100 against independent tables; randomised property tests. |
| LLM parser accuracy too low on free text | Medium | High | Few-shot examples, schema-constrained decoding, clarification, QLoRA; rule-based fallback; report honestly. |
| No GPU for QLoRA fine-tuning | Medium | Medium | Use a 1.5B or 3B model on a free cloud notebook; reduce the training set; report the model size used. |
| LLM API cost or availability | Medium | Medium | Cache responses; use a small budget cap; run open models locally. |
| Template bias inflates benchmark scores | High | Medium | Independent challenge set; paraphrase and perturbation splits; report results per split. |
| Too few user-study participants | Medium | Medium | Recruit early through classmates and family networks; within-subjects design; report as exploratory. |
| Schedule slip (work, Tết holiday, illness) | Medium | High | Weekly log; one-week buffer in Phase 3; scope cuts defined in advance (the third profile and hour selection are optional). |

**Limitations.** The main limitations are the dependence on rule definitions from popular almanac sources, template bias in the generated benchmark, and the small user-study sample. Their mitigation is given in Table IX and in the risk register.

**Factors that may affect progress.** Progress depends on the members' working hours alongside employment, coordination between the five members, the availability of the supervisor for meetings every two weeks, the Lunar New Year holiday, the response time of annotators and study participants, and access to GPU time. These factors are tracked in the weekly log and reviewed at each supervisor meeting.

**Required resources.** Table X lists the resources and their accessibility.

**TABLE X.** REQUIRED RESOURCES AND THEIR ACCESSIBILITY

| Resource | Use | Accessibility |
|---|---|---|
| Laptop (≥ 16 GB RAM) | Development, solver, experiments with API models | Available (group members' own) |
| GPU (≥ 15 GB VRAM, e.g. a cloud notebook) | QLoRA fine-tuning and local inference | Free tier or low-cost rental; 1.5B model as fallback |
| LLM API credits | Parser variants and baselines | Small budget [TBD: amount agreed with supervisor] |
| Almanac sources and reference tables | Rule definitions and calendar cross-checks | Public websites and books; reference tables under CC BY 4.0 |
| Annotators (2) | Independent challenge set and agreement check | Classmates or colleagues [TBD: names] |
| Participants (15–20) | User study | Volunteers; informed consent |
| Software | OR-Tools, FastAPI, Next.js, PyTorch, LaTeX | Free and open source |

The assessment concludes that the project is feasible: all software is free, the most expensive resource (GPU time) has a smaller-model fallback, and the scope cuts are defined in advance.

# **5. Expected Results**

This section first reports what the existing prototype already shows and then defines the results expected at the end of the project. The two are kept apart so that preliminary numbers are not read as final findings.

## **5.1. Preliminary Results**

All numbers in this subsection come from logged runs stored in the project repository (`code/backend/results/`).

**Calendar and reasoning core.** The calendar engine agrees with the external reference table on the lunar date and on the Can Chi of the day and year for all 73,414 days from 1900 to 2100. VietDateBench v1 contains 600 template-based items, of which 468 are feasible and 132 (22%) are infeasible. On the test split (427 items, 98 infeasible), with gold specifications as input, every top-ranked date is valid, every MUS is minimal and every MCS has the optimal cost. For date windows of 366 days, the 95th percentile of solving and explanation time is 57 ms.

**Parsers and baselines.** Table XI compares the systems with locally served models. The first eight rows use the same stratified subset of 98 test items, whereas the last two use the full test split of 427 items, so the two groups are not directly comparable. The first metric is the share of feasible items whose top-ranked date satisfies all gold constraints. The second is the share of items correctly classified as feasible or infeasible. Because most items are feasible, the second metric is high even for a system that always proposes a date.

**TABLE XI.** PRELIMINARY RESULTS ON THE VIETDATEBENCH TEST SPLIT (PERCENT, WITH 95% BOOTSTRAP CONFIDENCE INTERVALS)

| System | *n* | Top-1 date valid | Status correct | Exact match of spec. |
|---|---|---|---|---|
| B1: LLM only, 7B | 98 | 19.5 [10.4, 28.6] | 75.5 [66.3, 84.7] | n/a |
| B1: LLM only, 14B | 98 | 22.1 [13.0, 32.5] | 78.6 [70.4, 85.7] | n/a |
| B2: chain-of-thought, 7B | 98 | 11.7 [5.2, 19.5] | 39.8 [29.6, 49.0] | n/a |
| B3: SatLM-style, 7B | 98 | 22.1 [13.0, 32.5] | 54.1 [43.9, 64.3] | n/a |
| P1: pipeline, few-shot, 7B | 98 | 66.2 [55.8, 76.6] | 79.6 [71.4, 87.8] | 31.6 |
| P1+C: few-shot with schema, 7B | 98 | 76.6 [66.2, 85.7] | 92.9 [86.7, 98.0] | 26.5 |
| P1+C: few-shot with schema, 14B | 98 | 76.6 [66.2, 85.7] | 92.9 [87.8, 96.9] | 45.9 |
| P1+C+Q: self-consistency and clarification, 7B | 98 | 79.2 [70.1, 87.0] | 90.8 [84.7, 95.9] | 29.6 |
| P2: pipeline, QLoRA, 1.5B | 427 | 98.8 [97.6, 99.7] | 99.1 [98.1, 99.8] | 96.5 |
| B0: pipeline, rule-based parser | 427 | 100.0 [100.0, 100.0] | 100.0 [100.0, 100.0] | 100.0 |

With the same 7B model, the pipeline with schema-constrained decoding returns a valid first date far more often than the LLM alone (76.6% against 19.5%). Schema constraints do not raise the exact match of the specification, which supports measuring syntactic and semantic correctness separately.

**Limits of these results.** The scores of the QLoRA and rule-based parsers are in-distribution, because the training data and the rules follow the same request templates as the benchmark. On 20 seed requests written outside the templates, the exact match of the QLoRA parser falls from 96.5% to 35.0%. Only B1 and P1+C with the 7B model have been run three times; the other LLM configurations have one run. The zero-shot parser has not been evaluated. A further 147 challenge requests were drafted with AI assistance and still await human review, so they are not reported as independent evidence. The user study has not been conducted.

## **5.2. Expected Outcomes and Deliverables**

At the end of the project, the following measurable results are expected. Values marked [TBD] will come from the final experimental runs; no final result is assumed in advance.

- **A complete web application, Ngày Lành,** that accepts Vietnamese free-text requests, asks clarifying questions when needed, shows ranked dates with reasons and sources, explains conflicts with relaxation suggestions, shows a day-by-day lunar calendar and a rule browser, and exports a chosen date to a calendar file.
- **A REST API and reasoning engine** with at least 15 cited convention rules in at least three profiles, a 19-type constraint language, a CP-SAT solver, an independent checker, and MUS/MCS explanation, with automated tests.
- **The VietDateBench benchmark** with at least 600 template-based items and 100–150 independently written challenge items, gold specifications, gold answers, gold MUS/MCS for infeasible items, and a datasheet [50].
- **Experimental results** for three parser variants, each with and without schema constraints, and four baselines (B0–B3), reported with 95% confidence intervals: specification exact match and field-level F1 [TBD], schema validity [TBD], constraint-satisfaction rate of returned dates [TBD], infeasibility detection [TBD], MUS minimality and MCS optimality rates (target 100%), and latency [TBD].
- **User-study results** from 15–20 participants: SUS scores [TBD] and explanation-satisfaction ratings for structured versus free-text explanations [TBD].
- **Written products:** the thesis (Chapters 1–5), a survey and position paper in IEEE conference format, the requirements, design, test and data-management documents, and the defence slides.

The deliverables are the source code, the deployed or containerised application, the benchmark, the fine-tuned adapter (if the GPU is available), the documents, and a demonstration video.

# **6. Evaluation Plan**

The evaluation checks each specific objective with explicit criteria and separates the pipeline stages so that errors can be attributed to the right component.

**Technical evaluation and verification (SO1, SO2).** The components are checked with unit and randomised property tests, with an independent re-check of every returned date, and with exhaustive oracles for the conflict explanations. The calendar engine must agree 100% with an independent reference table for 1900–2100 on the lunar date and Can Chi, and 100% of the returned dates must pass the independent checker. For infeasible items, 100% of the MUSes must be minimal and 100% of the MCSes must match the cost found by the exhaustive oracle. No suggestion may relax a protected constraint.

**Parser and end-to-end accuracy (SO3, RQ3).** Table XII lists the systems that are compared. Metrics are schema validity, exact match and field-level F1 of the specification, agreement between the feasible-day set induced by the predicted specification and the gold set (an analogue of test-suite accuracy in text-to-SQL [51]), constraint-satisfaction rate of the returned dates, accuracy of the feasible/infeasible status, and latency.

**TABLE XII.** SYSTEMS COMPARED IN THE EXPERIMENTS

| ID | System | Purpose |
|---|---|---|
| B1 | LLM only: the LLM reads the request and returns dates | Shows how often an unaided LLM violates constraints |
| B2 | LLM with chain-of-thought [18] | Tests whether step-by-step reasoning is enough |
| B3 | SatLM-style declarative prompting [7] | Tests a general formalise-then-solve approach without the DSL |
| B0 | Rule-based parser, random day and calendar-heuristic baselines | Non-LLM reference points |
| P0–P2 | Proposed pipeline with zero-shot, few-shot or QLoRA parser | Effect of the parser variant |
| +C | P0–P2 with schema-constrained decoding | Separates syntactic from semantic validity |
| +Q | Proposed pipeline with clarification (simulated user) | Effect of clarification |

**Data collection.** Benchmark items are generated from templates, paraphrased and perturbed, and complemented by a challenge set of 100–150 requests written or revised by annotators who did not see the templates. AI-drafted requests enter the challenge set only after human review. Two annotators label the challenge set independently, and their agreement is reported with Cohen's kappa. Gold specifications are written from the generation slots or by annotators, never by running the parser; gold answers are computed by the engine.

**Data analysis.** Every stochastic configuration is run at least three times. Results are reported as means with 95% bootstrap confidence intervals [52], and differences between systems are tested with the paired bootstrap [53], [54]. Results are reported separately for the template, paraphrase, perturbation and challenge splits, and for feasible and infeasible items. A robustness test applies meaning-preserving perturbations such as removing diacritics [55]. User-study data are analysed with descriptive statistics and the Wilcoxon signed-rank test, and open comments are coded thematically.

**Usability and explanation quality.** A within-subjects study with 15–20 participants compares structured explanations (MUS and MCS with suggestions) with free-text LLM explanations, with counterbalanced order. Measures are task accuracy and time, the System Usability Scale [56], [57], and explanation-satisfaction items adapted from Hoffman et al. [58]. Participants give informed consent, and no personal data beyond age group and familiarity with the conventions are stored.

**Non-functional criteria.** Performance: end-to-end latency per request with the API parser [TBD: target agreed with the supervisor] and solver time per request; stability: no unhandled errors in the end-to-end test suite; maintainability: automated tests for all modules; and reproducibility: the benchmark and all experiments can be regenerated with one command.

# **References**

[1] K. Valmeekam, M. Marquez, A. Olmo, S. Sreedharan, and S. Kambhampati, “PlanBench: An extensible benchmark for evaluating large language models on planning and reasoning about change,” in Advances in Neural Information Processing Systems 36 (Datasets and Benchmarks Track), 2023, pp. 38975–38987. doi: 10.52202/075280-1693.

[2] J. Xie et al., “TravelPlanner: A benchmark for real-world planning with language agents,” in Proc. 41st Int. Conf. Machine Learning (ICML), in PMLR, vol. 235. 2024, pp. 54590–54613. Available: https://arxiv.org/abs/2402.01622

[3] H. S. Zheng et al., “NATURAL PLAN: Benchmarking LLMs on natural language planning.” arXiv preprint arXiv:2406.04520, 2024. Available: https://arxiv.org/abs/2406.04520

[4] M. Turpin, J. Michael, E. Perez, and S. R. Bowman, “Language Models Don’t Always Say What They Think: Unfaithful Explanations in Chain-of-Thought Prompting,” in Advances in Neural Information Processing Systems 36, 2023. Available: https://arxiv.org/abs/2305.04388

[5] N. D. Ho, “Computing the Vietnamese Lunar Calendar (Cách tính âm lịch Việt Nam).” Web page and reference source code (JavaScript/Java); archived copy, 2004. Available: https://web.archive.org/web/20220316060200/http://www.jaist.ac.jp/%7Ednthao/index_files/Am_lich/calrules.html

[6] E. M. Reingold and N. Dershowitz, Calendrical Calculations: The Ultimate Edition, 4th ed. Cambridge, U.K.: Cambridge University Press, 2018. doi: 10.1017/9781107415058.

[7] X. Ye, Q. Chen, I. Dillig, and G. Durrett, “SatLM: Satisfiability-aided language models using declarative prompting,” in Advances in Neural Information Processing Systems 36, 2023, pp. 45548–45580. doi: 10.52202/075280-1974.

[8] L. Pan, A. Albalak, X. Wang, and W. Y. Wang, “Logic-LM: Empowering large language models with symbolic solvers for faithful logical reasoning,” in Findings of the Association for Computational Linguistics: EMNLP 2023, 2023, pp. 3806–3824. doi: 10.18653/v1/2023.findings-emnlp.248.

[9] B. Liu et al., “LLM+P: Empowering large language models with optimal planning proficiency.” arXiv preprint arXiv:2304.11477, 2023. Available: https://arxiv.org/abs/2304.11477

[10] Y. Hao, Y. Zhang, and C. Fan, “Planning Anything with Rigor: General-Purpose Zero-Shot Planning with LLM-based Formalized Programming,” in Proc. 13th Int. Conf. Learning Representations (ICLR), 2025. Available: https://openreview.net/forum?id=0K1OaL6XuK

[11] U. Junker, “QUICKXPLAIN: Preferred explanations and relaxations for over-constrained problems,” in Proc. 19th National Conf. Artificial Intelligence (AAAI), 2004, pp. 167–172.

[12] M. H. Liffiton and K. A. Sakallah, “Algorithms for Computing Minimal Unsatisfiable Subsets of Constraints,” Journal of Automated Reasoning, vol. 40, no. 1, pp. 1–33, 2008, doi: 10.1007/s10817-007-9084-z.

[13] M. H. Liffiton, A. Previti, A. Malik, and J. Marques-Silva, “Fast, Flexible MUS Enumeration,” Constraints, vol. 21, no. 2, pp. 223–250, 2016, doi: 10.1007/s10601-015-9183-0.

[14] Y. Hao, Y. Chen, Y. Zhang, and C. Fan, “Large Language Models Can Solve Real-World Planning Rigorously with Formal Verification Tools,” in Proc. 2025 Conf. Nations of the Americas Chapter of the Association for Computational Linguistics (NAACL), 2025, pp. 3434–3483. doi: 10.18653/v1/2025.naacl-long.176.

[15] J. Meeus, Astronomical Algorithms, 2nd ed. Richmond, VA, USA: Willmann-Bell, 1998. Available: https://library.kaist.ac.kr/search/ctlgSearch/posesn/view.do?bibctrlno=486582&se=b0&ty=B

[16] Yunlu and others (compilers), Qinding Xieji Bianfang Shu (Imperially Endorsed Treatise on Harmonizing Times and Distinguishing Directions), 36 juan. Beijing, China: Qing Imperial Court (Siku Quanshu edition), 1741. Available: https://ctext.org/datawiki.pl?if=en&res=586327

[17] T. F. Aylward, The Imperial Guide to Feng-Shui and Chinese Astrology: The Only Authentic Translation from the Original Chinese. London, U.K.: Watkins, 2007. Available: https://archive.org/details/isbn_9781842931769

[18] J. Wei et al., “Chain-of-Thought Prompting Elicits Reasoning in Large Language Models,” in Advances in Neural Information Processing Systems 35, 2022. Available: https://arxiv.org/abs/2201.11903

[19] X. Wang et al., “Self-Consistency Improves Chain of Thought Reasoning in Language Models,” in Proc. 11th Int. Conf. Learning Representations (ICLR), 2023. Available: https://arxiv.org/abs/2203.11171

[20] J. Huang et al., “Large Language Models Cannot Self-Correct Reasoning Yet,” in Proc. 12th Int. Conf. Learning Representations (ICLR), 2024. Available: https://arxiv.org/abs/2310.01798

[21] K. Stechly, K. Valmeekam, and S. Kambhampati, “Chain of Thoughtlessness? An Analysis of CoT in Planning,” in Advances in Neural Information Processing Systems 37, 2024, pp. 29106–29141. doi: 10.52202/079017-0917.

[22] S. Kambhampati et al., “Position: LLMs Can’t Plan, But Can Help Planning in LLM-Modulo Frameworks,” in Proc. 41st Int. Conf. Machine Learning (ICML), in PMLR, vol. 235. 2024, pp. 22895–22907.

[23] T. Olausson et al., “LINC: A neurosymbolic approach for logical reasoning by combining language models with first-order logic provers,” in Proc. 2023 Conf. Empirical Methods in Natural Language Processing (EMNLP), 2023, pp. 5153–5176. doi: 10.18653/v1/2023.emnlp-main.313.

[24] A. AhmadiTeshnizi, W. Gao, and M. Udell, “OptiMUS: Scalable optimization modeling with (MI)LP solvers and large language models,” in Proc. 41st Int. Conf. Machine Learning (ICML), in PMLR, vol. 235. 2024, pp. 577–596. Available: https://arxiv.org/abs/2402.10172

[25] D. Tsouros, H. Verhaeghe, S. Kadıoğlu, and T. Guns, “Holy Grail 2.0: From Natural Language to Constraint Models.” arXiv preprint arXiv:2308.01589, 2023. Available: https://arxiv.org/abs/2308.01589

[26] K. Michailidis, D. Tsouros, and T. Guns, “Constraint Modelling with LLMs Using In-Context Learning,” in Proc. 30th Int. Conf. Principles and Practice of Constraint Programming (CP), in LIPIcs, vol. 307. 2024, pp. 20:1–20:27. doi: 10.4230/LIPIcs.CP.2024.20.

[27] R. Reiter, “A Theory of Diagnosis from First Principles,” Artificial Intelligence, vol. 32, no. 1, pp. 57–95, 1987, doi: 10.1016/0004-3702(87)90062-2.

[28] I. Senthooran et al., “Human-Centred Feasibility Restoration in Practice,” Constraints, vol. 28, no. 2, pp. 203–243, 2023, doi: 10.1007/s10601-023-09344-5.

[29] T. Miller, “Explanation in Artificial Intelligence: Insights from the Social Sciences,” Artificial Intelligence, vol. 267, pp. 1–38, 2019, doi: 10.1016/j.artint.2018.07.007.

[30] L. Kuhn, Y. Gal, and S. Farquhar, “Semantic Uncertainty: Linguistic Invariances for Uncertainty Estimation in Natural Language Generation,” in Proc. 11th Int. Conf. Learning Representations (ICLR), 2023. Available: https://arxiv.org/abs/2302.09664

[31] M. Xiong et al., “Can LLMs Express Their Uncertainty? An Empirical Evaluation of Confidence Elicitation in LLMs,” in Proc. 12th Int. Conf. Learning Representations (ICLR), 2024. Available: https://arxiv.org/abs/2306.13063

[32] Z. Yao, Y. Su, H. Sun, and W. Yih, “Model-based Interactive Semantic Parsing: A Unified Framework and A Text-to-SQL Case Study,” in Proc. 2019 Conf. Empirical Methods in Natural Language Processing (EMNLP-IJCNLP), 2019, pp. 5446–5457. doi: 10.18653/v1/D19-1547.

[33] E. Stengel-Eskin and B. Van Durme, “Did You Mean...? Confidence-based Trade-offs in Semantic Parsing,” in Proc. 2023 Conf. Empirical Methods in Natural Language Processing (EMNLP), 2023, pp. 2621–2629. doi: 10.18653/v1/2023.emnlp-main.159.

[34] B. T. Willard and R. Louf, “Efficient Guided Generation for Large Language Models.” arXiv preprint arXiv:2307.09702, 2023. Available: https://arxiv.org/abs/2307.09702

[35] S. Geng, M. Josifoski, M. Peyrard, and R. West, “Grammar-Constrained Decoding for Structured NLP Tasks without Finetuning,” in Proc. 2023 Conf. Empirical Methods in Natural Language Processing (EMNLP), 2023, pp. 10932–10952. doi: 10.18653/v1/2023.emnlp-main.674.

[36] S. Geng et al., “Generating Structured Outputs from Language Models: Benchmark and Studies.” arXiv preprint arXiv:2501.10868, 2025. Available: https://arxiv.org/abs/2501.10868

[37] Z. R. Tam, C.-K. Wu, Y.-L. Tsai, C.-Y. Lin, H. Lee, and Y.-N. Chen, “Let Me Speak Freely? A Study on the Impact of Format Restrictions on Large Language Model Performance,” in Proc. 2024 Conf. Empirical Methods in Natural Language Processing: Industry Track, 2024, pp. 1218–1236. doi: 10.18653/v1/2024.emnlp-industry.91.

[38] T. Dettmers, A. Pagnoni, A. Holtzman, and L. Zettlemoyer, “QLoRA: Efficient finetuning of quantized LLMs,” in Advances in Neural Information Processing Systems 36, 2023. Available: https://arxiv.org/abs/2305.14314

[39] E. J. Hu et al., “LoRA: Low-rank adaptation of large language models,” in Proc. 10th Int. Conf. Learning Representations (ICLR), 2022. Available: https://arxiv.org/abs/2106.09685

[40] D. Q. Nguyen and A. T. Nguyen, “PhoBERT: Pre-trained language models for Vietnamese,” in Findings of the Association for Computational Linguistics: EMNLP 2020, 2020, pp. 1037–1042. doi: 10.18653/v1/2020.findings-emnlp.92.

[41] D. Q. Nguyen, L. T. Nguyen, C. Tran, et al., “PhoGPT: Generative pre-training for Vietnamese.” arXiv preprint arXiv:2311.02945, 2023. Available: https://arxiv.org/abs/2311.02945

[42] L. Perron, F. Didier, and S. Gay, “The CP-SAT-LP Solver,” in Proc. 29th Int. Conf. Principles and Practice of Constraint Programming (CP), invited talk, in LIPIcs, vol. 280. 2023, pp. 3:1–3:2. doi: 10.4230/LIPIcs.CP.2023.3.

[43] L. Perron and F. Didier, “OR-Tools CP-SAT solver, v9.12.” Google, 2025. Available: https://developers.google.com/optimization/support/cite

[44] Qwen Team et al., “Qwen2.5 technical report.” arXiv preprint arXiv:2412.15115, 2024. Available: https://arxiv.org/abs/2412.15115

[45] Y. Dong et al., “XGrammar: Flexible and efficient structured generation engine for large language models,” in Proc. 8th Conf. Machine Learning and Systems (MLSys), 2025. Available: https://proceedings.mlsys.org/paper_files/paper/2025/hash/5c20ca4b0b20b0bd2f1d839dc605e70f-Abstract-Conference.html

[46] A. R. Hevner, S. T. March, J. Park, and S. Ram, “Design Science in Information Systems Research,” MIS Quarterly, vol. 28, no. 1, pp. 75–105, 2004, doi: 10.2307/25148625.

[47] K. Peffers, T. Tuunanen, M. A. Rothenberger, and S. Chatterjee, “A Design Science Research Methodology for Information Systems Research,” Journal of Management Information Systems, vol. 24, no. 3, pp. 45–77, 2007, doi: 10.2753/MIS0742-1222240302.

[48] E. Engström, M.-A. Storey, P. Runeson, M. Höst, and M. T. Baldassarre, “How Software Engineering Research Aligns with Design Science: A Review,” Empirical Software Engineering, vol. 25, no. 4, pp. 2630–2660, 2020, doi: 10.1007/s10664-020-09818-7.

[49] C. Wohlin, P. Runeson, M. Höst, M. C. Ohlsson, B. Regnell, and A. Wesslén, Experimentation in Software Engineering. Berlin, Germany: Springer, 2012. doi: 10.1007/978-3-642-29044-2.

[50] T. Gebru et al., “Datasheets for Datasets,” Communications of the ACM, vol. 64, no. 12, pp. 86–92, 2021, doi: 10.1145/3458723.

[51] R. Zhong, T. Yu, and D. Klein, “Semantic Evaluation for Text-to-SQL with Distilled Test Suites,” in Proc. 2020 Conf. Empirical Methods in Natural Language Processing (EMNLP), 2020, pp. 396–411. doi: 10.18653/v1/2020.emnlp-main.29.

[52] B. Efron, “Bootstrap Methods: Another Look at the Jackknife,” The Annals of Statistics, vol. 7, no. 1, pp. 1–26, 1979, doi: 10.1214/aos/1176344552.

[53] P. Koehn, “Statistical Significance Tests for Machine Translation Evaluation,” in Proc. 2004 Conf. Empirical Methods in Natural Language Processing (EMNLP), 2004, pp. 388–395.

[54] R. Dror, G. Baumer, S. Shlomov, and R. Reichart, “The Hitchhiker’s Guide to Testing Statistical Significance in Natural Language Processing,” in Proc. 56th Annual Meeting of the Association for Computational Linguistics (ACL), 2018, pp. 1383–1392. doi: 10.18653/v1/P18-1128.

[55] M. T. Ribeiro, T. Wu, C. Guestrin, and S. Singh, “Beyond Accuracy: Behavioral Testing of NLP Models with CheckList,” in Proc. 58th Annual Meeting of the Association for Computational Linguistics (ACL), 2020, pp. 4902–4912. doi: 10.18653/v1/2020.acl-main.442.

[56] J. Brooke, “SUS: A ‘quick and dirty’ usability scale,” in Usability Evaluation in Industry, P. W. Jordan, B. Thomas, B. A. Weerdmeester, and I. L. McClelland, Eds., London, U.K.: Taylor & Francis, 1996, pp. 189–194. doi: 10.1201/9781498710411-35.

[57] A. Bangor, P. T. Kortum, and J. T. Miller, “An Empirical Evaluation of the System Usability Scale,” International Journal of Human–Computer Interaction, vol. 24, no. 6, pp. 574–594, 2008, doi: 10.1080/10447310802205776.

[58] R. R. Hoffman, S. T. Mueller, G. Klein, and J. Litman, “Metrics for Explainable AI: Challenges and Prospects.” arXiv preprint arXiv:1812.04608, 2018. Available: https://arxiv.org/abs/1812.04608
