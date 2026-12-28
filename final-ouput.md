# CAPSTONE PROJECT PROPOSAL

## Combining Large Language Models and Constraint Reasoning for Explainable Date Selection Based on Vietnamese Customs

**Lecturer:** Lê Minh Đức  
**Group:** 6  
**Group members:**

| Member | Responsibility |
|---|---|
| Tô Thanh Hải | Background, related work and Zotero literature review |
| Phạm Ngọc Hòa — hoa25ms13299 | Project frame, integration and final document coordination |
| Đỗ Quang Hiệp | Proposed solution, architecture and technology |
| Trịnh Đức Dương | Research methodology, project plan and risk management |
| Ngô Anh Đức | Evaluation, results, limitations and presentation review |

**Product:** Ngày Lành  
**Hanoi, 2026**

## Version log

| Version | Date | Author | Changes |
|---|---|---|---|
| 1.0 | 28 Dec 2026 | Phạm Ngọc Hòa | Final submission version adapted to the Capstone Project Proposal template and aligned with the implemented system and logged experiments. |

# 1. Introduction

In Vietnam, the date of a wedding, an engagement ceremony or a business opening is often selected by combining practical requirements with conventions from the Vietnamese lunisolar calendar. Families may consider weekends, unavailable dates, the birth years of participants, Tam Nương and Nguyệt Kỵ days, Hoàng đạo days, age clashes and other almanac rules. The same rule can also be described differently by different sources or traditions.

This project presents **Ngày Lành**, a web-based decision-support system for Vietnamese date selection. The system follows the principle that the language model translates while the solver decides. A parser converts a Vietnamese request into a typed constraint specification. A deterministic calendar engine computes calendar attributes, a constraint solver selects and ranks valid dates, and an independent checker verifies every returned result. When no date satisfies all conditions, the system identifies a minimal conflict and suggests cost-ranked relaxations. The system reports what a selected convention says about a date; it does not claim to predict fortune or real-world outcomes.

## 1.1 Problem Description

The problem has four interacting parts:

- **Calendar conditions:** solar date, Vietnamese lunar date, Can Chi, solar-term month, Trực and Hoàng đạo/Hắc đạo attributes.
- **Customary conditions:** rules such as Tam Nương, Nguyệt Kỵ, Dương Công Kỵ, Sát Chủ, Thọ Tử, Kim Lâu and age-clash rules.
- **Personal conditions:** birth years, unavailable dates, required date ranges and user-defined mandatory requirements.
- **Practical preferences:** weekends, preferred day classes and other soft preferences.

Existing calendar websites usually provide day-by-day information but leave users to combine the rules themselves. General-purpose chatbots accept natural-language requests but may calculate the lunar calendar incorrectly, violate constraints or provide explanations that are not faithful to the actual reasoning process. A wrong recommendation can create financial and social costs because venues, invitations and family arrangements may already have been committed.

The research gap is therefore not simply date lookup. The system must combine Vietnamese language understanding, calendar computation, convention-dependent rules, constraint solving, verification and understandable explanations. In particular, the project addresses the lack of a Vietnamese benchmark for constraint-rich date-selection requests and the lack of explanations that distinguish the user's protected requirements from rules that can be relaxed.

## 1.2 Research Objectives

The general objective is to design, implement and evaluate a hybrid LLM and constraint-reasoning system that accepts Vietnamese date-selection requests, returns verified dates and explains infeasible requests.

| ID | Objective | Measure of success | Final status |
|---|---|---|---|
| O1 | Build the calendar, rule-base and reasoning core. | 15 source-referenced rules, selectable profiles, correct Vietnamese calendar conversion and independent checking. | Met. The system contains 15 rules, multiple convention profiles and a verified calendar engine. |
| O2 | Formalise and explain infeasible requests. | Minimal MUS explanations, cost-optimal MCS relaxations and no relaxation of protected user constraints. | Met on the evaluated benchmark. MUS and MCS results agree with their verification oracles. |
| O3 | Build a Vietnamese benchmark and evaluate parser variants. | VietDateBench with 600 generated items, challenge material, baselines and reproducible evaluation scripts. | Partly met. The 600-item benchmark and baselines are complete; independent challenge review remains incomplete. |
| O4 | Evaluate the integrated system against LLM-only approaches. | Compare rule-based, LLM, QLoRA, LLM-only, CoT and SatLM-style configurations. | Met for the reported local-model experiments. |
| O5 | Assess usability and explanation quality with users. | Within-subjects study using SUS and explanation-satisfaction measures. | Pending. Protocol, consent form and questionnaire are ready, but the study has not yet been run. |

**Research questions.**

- **RQ1.** What methods exist for combining LLMs with formal constraint reasoning, and what are their strengths and weaknesses for culturally grounded date selection?
- **RQ2.** How can Vietnamese date-selection conventions be represented as traceable constraints, and how can a parser translate natural-language requests into them?
- **RQ3.** To what extent does the hybrid pipeline improve valid date selection and conflict explanation compared with LLM-only, chain-of-thought and SatLM-style baselines?

## 1.3 Scope of the Project

| In scope | Out of scope |
|---|---|
| Vietnamese free-text requests for weddings, engagement ceremonies and business openings. | Funerals, medical decisions, investment timing and general fortune telling. |
| Day-level selection within a date window. | Hour-level optimisation, speech input and mobile applications. |
| A Vietnamese lunisolar calendar computed for UTC+7. | Other national calendars and historical interpretation of customs. |
| 15 convention rules with source information and selectable profiles. | Claiming that one tradition is universally correct. |
| Protected, relaxable and soft constraints. | Multi-event optimisation such as jointly selecting an engagement and wedding date with a minimum gap. |
| Rule-based, prompted-LLM and QLoRA parser variants. | Training a foundation model from scratch. |
| A web application, REST API, benchmark and reproducible evaluation harness. | User accounts, payments and large-scale commercial deployment. |

The scientific boundary is explicit: Ngày Lành reports the result of a user-selected cultural convention profile. It does not predict destiny, marriage success, business success or any other real-world outcome.

# 2. Background and Related Work

## 2.1 Background Concepts

The Vietnamese lunisolar calendar combines lunar months with solar terms and uses UTC+7 calculations. Each date can be represented by a lunar date, Can Chi labels, a solar-term month, Trực and day-spirit attributes. These computed attributes are used by the convention rules but are not themselves predictions.

A constraint satisfaction problem contains variables, domains and constraints. In this project, the candidate dates form the domain. Protected constraints represent requirements owned by the user and must never be relaxed. Relaxable constraints represent convention rules that can be removed at a cost if the request is infeasible. Soft constraints express preferences used for ranking feasible dates.

Large language models are useful for translating informal Vietnamese into structured data, but their output is not a formal guarantee. The project therefore limits the neural component to parsing and uses deterministic components for calendar computation, rule application, selection, verification and explanation generation.

## 2.2 Review Method

The literature review used keyword searches and reference snowballing around large language models, symbolic reasoning, constraint programming, scheduling, explainability, Vietnamese NLP and calendar computation. The full project review contains a broader set of references; this proposal summarises 15 representative studies and methods that directly motivate the design.

## 2.3 Review of Related Studies

| Theme | Representative work | Relevance to this project |
|---|---|---|
| LLM planning limits | Valmeekam et al. [2]; Xie et al. [4]; Zheng et al. [3] | Planning and scheduling performance can be low even when the generated answer is fluent. |
| External verification | Kambhampati et al. [1] | LLMs are more useful when an external verifier controls the final decision. |
| Formalise-then-solve | Ye et al. [6]; Pan et al. [7]; Olausson et al.; Liu et al. | Natural language can be translated into a formal representation and delegated to a solver. |
| Optimisation modelling | Ahmaditeshnizi et al. [8]; Hao et al. [9] | LLMs can assist with optimisation modelling, but translation errors remain a central risk. |
| Constraint modelling | Tsouros et al. [11]; Michailidis et al. | Constraint-programming models provide a structured target for generated specifications. |
| Conflict explanation | Junker [12]; Liffiton et al. [13]; Reiter [14] | MUS, MCS and hitting-set methods provide formal ways to explain infeasibility and repairs. |
| Explainability | Turpin et al. [5]; Miller; Vasileiou et al. [15] | A plausible language explanation may not be faithful; explanations should be grounded in the reasoning trace. |
| Structured generation | Willard and Louf; Geng et al.; Tam et al. | JSON-schema and grammar constraints improve syntactic validity but do not guarantee semantic correctness. |
| Vietnamese NLP | Nguyen et al.; Phan et al. | Vietnamese language resources exist, but a benchmark for date-selection constraint parsing is still needed. |

## 2.4 Summary of the Research Gap

The reviewed work suggests four conclusions:

1. LLM-only date selection is not sufficient when calendar calculation and strict constraints matter.
2. A formal specification and external solver can make the decision process verifiable.
3. Infeasible requests need explanations that identify a minimal conflict and offer useful repairs.
4. Cultural rules must be stored with provenance and alternative convention profiles because sources may disagree.

Ngày Lành addresses these gaps with a Vietnamese DateSpec representation, a UTC+7 calendar engine, source-referenced rules, CP-SAT solving, an independent checker, QuickXplain MUS computation, minimum-cost MCS computation and template-grounded Vietnamese explanations.

# 3. Proposed Solution

## 3.1 Solution Description

The system processes a request in the following stages:

1. **Parse.** A rule-based parser, an LLM parser or a QLoRA-adapted parser converts the request into a DateSpec JSON object.
2. **Validate.** The specification is checked against its schema and semantic constraints. Missing required information can trigger clarification.
3. **Expand the profile.** The selected convention profile adds source-referenced rules with costs or weights.
4. **Compute the calendar.** The calendar engine computes all relevant attributes for each candidate date.
5. **Solve and rank.** CP-SAT applies protected and relaxable constraints, then ranks feasible dates according to soft preferences.
6. **Verify.** An independent checker recomputes the returned date and re-evaluates the active constraints.
7. **Explain.** For an infeasible request, QuickXplain identifies a preferred MUS and CP-SAT computes minimum-cost MCS alternatives. Vietnamese explanations are generated from structured evidence using fixed templates.

The system deliberately does not allow an LLM to choose the final date or write unsupported explanations. The LLM may assist with language translation, while deterministic components decide and verify.

### Formal model

Let (D) be the set of candidate dates, (H_p) the protected constraints, (H_r) the relaxable constraints and (S) the soft preferences. A date is feasible when it satisfies every constraint in (H_p \cup H_r). Feasible dates are ranked using:

\[
score(d) = \sum_{s \in S} w_s \cdot satisfied(s,d)
\]

If no date is feasible, the MUS identifies a minimal set of conflicting constraints. An MCS identifies a minimal-cost set of relaxable constraints whose removal restores feasibility. Protected constraints are never included in an MCS.

| Example rule | Group | Representation |
|---|---|---|
| Avoid Tam Nương days | Relaxable or hard according to profile | Lunar day not in {3, 7, 13, 18, 22, 27}. |
| Avoid Nguyệt Kỵ days | Relaxable or hard according to profile | Lunar day not in {5, 14, 23}. |
| Avoid age clash | Relaxable or hard according to profile | Day branch does not oppose the participant's birth-year branch. |
| Avoid Kim Lâu | Relaxable or hard according to profile | Nominal age modulo 9 is outside {1, 3, 6, 8}. |
| Prefer Hoàng đạo | Soft or relaxable according to profile | Day spirit is Hoàng đạo. |
| Prefer weekends | Soft or protected according to user choice | Weekday is Saturday or Sunday. |

## 3.2 Software Architecture

Ngày Lành uses a modular client-server architecture:

| Component | Implementation and role |
|---|---|
| Web client | Next.js and TypeScript interface for request entry, confirmation, results, calendar, profiles and conflict suggestions. |
| API service | FastAPI backend with Pydantic validation and REST endpoints. |
| Parser layer | Deterministic rule-based parser, OpenAI-compatible LLM parser and optional QLoRA parser. |
| Calendar engine | Vietnamese lunisolar conversion based on Hồ Ngọc Đức's algorithm at UTC+7. |
| Rule base | Versioned YAML data containing 15 rules, parameters, profiles, sources and verification statuses. |
| Constraint engine | OR-Tools CP-SAT model for selection, ranking, correction and conflict analysis. |
| Independent checker | Fresh calendar recomputation and brute-force verification of returned results. |
| Explanation module | QuickXplain, minimum-cost MCS and deterministic Vietnamese templates. |
| Deployment | Docker and Docker Compose for reproducible local or server deployment. |

The implementation does not depend on PostgreSQL for the core reasoning path. Rules and benchmark data are stored as versioned project data files so they can be reviewed, tested and regenerated with the repository.

## 3.3 Technology and Tools Used

| Layer | Technology | Reason |
|---|---|---|
| Front end | Next.js, React, TypeScript | Interactive Vietnamese web interface and reusable components. |
| Back end | Python, FastAPI, Pydantic | API development, validation and integration with the solver. |
| Solving | Google OR-Tools CP-SAT | Hard constraints, weighted optimisation and correction-set computation. |
| Calendar | Hồ Ngọc Đức algorithm adapted for the project | Vietnamese lunisolar conversion at UTC+7. |
| Models | OpenAI-compatible API, Ollama, Qwen2.5 and optional QLoRA adapter | Comparison of hosted/local parser configurations. |
| Data | YAML, JSON and CSV | Versioned rules, DateSpec records, benchmark data and experiment outputs. |
| Testing | pytest, Vitest, Playwright and custom evaluation scripts | Unit, integration, UI and benchmark testing. |
| Deployment | Docker, Docker Compose and Caddy/systemd deployment files | Reproducible application deployment. |
| Research | Git, Zotero-compatible BibTeX, Markdown and Pandoc-based document tools | Version control and reproducible reporting. |

## 3.4 Research Methodology

The project follows Design Science Research. It builds an artefact for a relevant decision-support problem and evaluates the artefact through technical verification, controlled experiments and a planned user study.

| Activity | Method | Evidence |
|---|---|---|
| Problem identification | Analyse Vietnamese date-selection practices and prior LLM-solver work. | Problem statement and literature review. |
| Objective definition | Define correctness, explanation, robustness and usability objectives. | Requirements, research questions and alignment matrix. |
| Design and development | Iteratively implement DateSpec, the calendar engine, profiles, solver, checker, API and web application. | Source code, design documents and test plan. |
| Demonstration | Run the complete parse–solve–verify–explain workflow. | Ngày Lành application and deployment configuration. |
| Evaluation | Compare pipeline variants and baselines on VietDateBench. | Logged results, confidence intervals and error analysis. |
| Communication | Produce the proposal, thesis, slides, QA document and reproducible artefacts. | Project documentation and defence materials. |

Ethical safeguards include fictitious birth years in automated benchmark data, no need to store names, informed consent for any future user study and an explicit statement that the system describes conventions rather than predicting fortune.

# 4. Project Plan and Feasibility

## 4.1 Main Development Stages

The project was organised as a 24-week plan, with overlapping development, testing and writing activities.

| Stage | Activities | Completion |
|---|---|---|
| S1. Requirements and literature | Problem definition, literature review, requirements and research questions. | Completed. |
| S2. Knowledge modelling | Calendar rules, source records, profiles and DateSpec schema. | Completed. |
| S3. Core reasoning | Calendar engine, CP-SAT solver, ranking, checker, MUS and MCS. | Completed and tested. |
| S4. Parser and clarification | Rule-based parser, LLM parser, schema validation, clarification and QLoRA experiment. | Completed with limitations documented. |
| S5. Web application | Planner, results, conflict, calendar, rule and profile views. | Completed as a working prototype. |
| S6. Benchmark and experiments | VietDateBench, baselines, ablations, sensitivity and latency measurements. | Completed for the reported configurations. |
| S7. User study | Pilot, recruitment, within-subjects comparison and SUS. | Not completed; materials are ready. |
| S8. Reporting | Thesis, proposal, slides, QA document and reproducibility documentation. | Completed for submission. |

## 4.2 Milestones

| Milestone | Evidence |
|---|---|
| M1. Requirements and research scope | SRS, research questions and alignment matrix. |
| M2. Calendar and rule baseline | Calendar tests, rule table, source records and convention decisions. |
| M3. First end-to-end demonstration | API and web application running through parse, solve and explain. |
| M4. Feature-complete system | Planner, calendar, rule browser, conflict suggestions and deployment files. |
| M5. Evaluation freeze | Benchmark, result snapshots, baseline comparisons and ablation results. |
| M6. Final documentation | Thesis, final proposal, slides, QA document and code archive. |

## 4.3 Feasibility, Risks and Mitigation

| Risk | Impact | Mitigation |
|---|---|---|
| Sources disagree on customary rules. | Different traditions may produce different dates. | Store sources, verification status and alternative profiles explicitly. |
| Calendar conversion error. | Every downstream result may be wrong. | Compare against an independent 1900–2100 reference table and use property-based tests. |
| Parser misinterprets informal Vietnamese. | Correct solving cannot compensate for an incorrect specification. | Schema validation, repair, clarification, rule-based fallback and separate parser evaluation. |
| LLM explanation hallucination. | Users may receive unsupported reasons. | Generate explanations from structured solver evidence with fixed templates. |
| Benchmark template bias. | Scores may overestimate generalisation. | Report template, perturbation and challenge results separately; mark AI-drafted challenge data as pending review. |
| User study recruitment delay. | Usability claims cannot be completed. | Prepare consent, protocol and questionnaire in advance and report the study as pending rather than inventing results. |
| Model cost or local hardware limits. | LLM experiments may be slow or unavailable. | Cache responses, support local Ollama models and retain a deterministic parser fallback. |

The project is technically feasible because the symbolic search space is small, the calendar and constraint engine are deterministic, the required software is open source and the application can run locally through Docker.

# 5. Expected Results and Deliverables

## 5.1 Completed Results

- A working Vietnamese web application named **Ngày Lành**.
- A FastAPI REST API and a Next.js front end.
- A typed DateSpec language with 19 constraint types and protected, relaxable and soft groups.
- A Vietnamese lunisolar calendar engine with Can Chi and related day attributes.
- A source-referenced rule base containing 15 rules and selectable convention profiles.
- A CP-SAT solver that selects and ranks dates.
- An independent checker that re-evaluates every returned date.
- QuickXplain MUS explanations and minimum-cost MCS alternatives.
- Deterministic Vietnamese explanation templates grounded in solver evidence.
- VietDateBench with 600 generated requests, gold specifications and engine-computed answers.
- LLM-only, chain-of-thought, SatLM-style, rule-based and QLoRA comparison configurations.
- Reproducible tests, Docker deployment files, evaluation scripts and documentation.

## 5.2 Measured Results

| Measure | Result |
|---|---|
| Calendar agreement | 100% on the 73,414-day reference comparison after correcting two identified conversion issues. |
| Returned-date verification | 329/329 test items and 139/139 development items passed the independent checker. |
| MUS minimality | 98/98 test and 34/34 development infeasible items passed the minimality check. |
| MCS cost optimality | 91/91 test and 28/28 development items matched the exhaustive oracle cost. |
| Protected constraints | No suggested relaxation removes a protected user constraint. |
| Benchmark | 600 items, with 22.0% infeasible items. |
| LLM baseline comparison | The hybrid pipeline substantially outperformed direct LLM, CoT and SatLM-style baselines on the reported local-model subset. |
| Latency | Symbolic pipeline median approximately 6–7 ms and p95 approximately 15–16 ms on the measured test run. |
| User study | Pending; no usability or SUS score is claimed in this report. |

## 5.3 Deliverables

| Deliverable | Location or description |
|---|---|
| Source code | Backend, frontend, tests, evaluation scripts and deployment configuration. |
| Web application | Ngày Lành planner, calendar, rule browser and conflict interface. |
| Rule base | Versioned rules, sources, profiles and convention decisions. |
| Benchmark | VietDateBench data, datasheet, generation scripts and result snapshots. |
| Documentation | SRS, SAD, DSL specification, test plan, ethics/data-management documents and thesis. |
| Defence materials | Slides and question-and-answer document. |

# 6. Evaluation Plan and Final Evaluation

## 6.1 Evaluation Criteria

| Criterion | Metric | Evidence | Result/status |
|---|---|---|---|
| Calendar correctness | Exact agreement with reference dates | Independent 1900–2100 table | Met: 100% after fixes. |
| Rule correctness | All returned dates satisfy active hard constraints | Independent checker | Met on test and development sets. |
| Conflict quality | MUS subset minimality | Exhaustive predicate check | Met: all evaluated MUSes minimal. |
| Repair quality | MCS cost equals exhaustive optimum | Brute-force oracle | Met: all evaluated MCSes optimal. |
| Parser quality | Schema validity, exact match and field-level F1 | VietDateBench and challenge material | Mixed; template performance is strong but generalisation is limited. |
| End-to-end correctness | Valid top-1/top-5 date and status accuracy | Baseline comparison | Hybrid pipeline outperformed reported LLM-only baselines. |
| Robustness | No-diacritic, noisy and challenge splits | Perturbation and challenge evaluations | Measured and reported with limitations. |
| Performance | Median and p95 latency | Repeated timing runs | Met for the symbolic pipeline. |
| Usability | SUS, task success, time and explanation satisfaction | Within-subjects user study | Pending; protocol and instruments are ready. |

## 6.2 Experimental Design

The evaluation separates parsing errors from reasoning errors. The gold-specification oracle feeds a correct DateSpec directly to the solver, while parser configurations are evaluated independently. The main comparison includes:

- **B1:** LLM-only date selection.
- **B2:** LLM with chain-of-thought prompting.
- **B3:** SatLM-style formalisation followed by solver execution.
- **B0:** random-day and calendar-heuristic baselines.
- **S0:** rule-based parser with CP-SAT, checker, MUS and MCS.
- **S1:** prompted LLM parser with the same symbolic reasoning core.
- **S2:** QLoRA-adapted local parser with the same symbolic reasoning core.
- **O:** gold-specification oracle for isolating the symbolic reasoning component.

The experiments use confidence intervals and report results separately by split and feasibility status. The results also include an explanation ablation, convention-profile sensitivity analysis, latency measurements and robustness tests. The user-study design compares structured MUS/MCS explanations with free-text LLM explanations using counterbalanced within-subjects tasks, SUS items and explanation-satisfaction questions. Because that study was not run, its results are not included as completed evidence.

## 6.3 Acceptance and Integrity Criteria

The system is accepted as technically successful when:

1. Returned dates pass the independent checker.
2. MUS explanations are minimal.
3. MCS suggestions are cost-optimal and never relax protected constraints.
4. Calendar conversion agrees with the independent reference.
5. Baseline comparisons and limitations are reported transparently.

The project does not claim to have completed the user-study objective. The missing user study, the incomplete independent review of the AI-drafted challenge set and the limited number of repeated LLM configurations are reported as limitations rather than hidden or replaced with assumed results.

# 7. Conclusion

This project developed Ngày Lành, a hybrid system for explainable Vietnamese date selection. Its central contribution is the separation of language translation from deterministic reasoning: the parser proposes a structured request, while the calendar engine, rule base, CP-SAT solver and independent checker control the decision. The use of protected, relaxable and soft constraint groups makes it possible to explain not only that a request is infeasible, but also which conditions conflict and which convention rules can be relaxed at the lowest cost.

The technical evaluation shows that the symbolic core is correct on the tested reference data, that returned dates are independently verified, and that MUS/MCS explanations agree with their verification oracles. The benchmark and baseline experiments also show why an LLM-only answer is not sufficient for this task. The main remaining work is the planned user study and further independent review of challenge data. These limitations define the appropriate next steps without weakening the completed technical claims.

# References

[1] S. Kambhampati et al., “Position: LLMs Can’t Plan, But Can Help Planning in LLM-Modulo Frameworks,” *Proceedings of ICML*, 2024.

[2] K. Valmeekam et al., “PlanBench: An Extensible Benchmark for Evaluating Large Language Models on Planning and Reasoning about Change,” 2023.

[3] Z. Zheng et al., “NATURAL PLAN: Benchmarking LLMs on Natural Language Planning,” 2024.

[4] J. Xie et al., “TravelPlanner: A Benchmark for Real-World Planning with Language Models,” 2024.

[5] J. Turpin et al., “Language Models Don’t Always Say What They Think: Unfaithful Explanations in Chain-of-Thought Prompting,” 2023.

[6] K. Ye et al., “SatLM: Satisfiability-Aided Language Models Using Declarative Solvers,” 2023.

[7] B. Pan et al., “Logic-LM: Empowering Large Language Models with Symbolic Solvers for Faithful Logical Reasoning,” 2023.

[8] M. Ahmaditeshnizi et al., “OptiMUS: Scalable Optimization Modelling with Large Language Models,” 2024.

[9] C. Hao et al., “LLMFP: Large Language Models as Feedback Providers for Optimization,” 2025.

[10] C. Hao et al., “Travel Planning with Satisfiability and Large Language Models,” 2025.

[11] G. Tsouros et al., “The Holy Grail of Constraint Modelling: Text to Constraint Models,” 2023.

[12] L. Junker, “QUICKXPLAIN: Preferred Explanations and Relaxations for Over-Constrained Problems,” 2004.

[13] M. Liffiton et al., “Algorithms for Computing Minimal Unsatisfiable Subsets of Constraints,” 2008.

[14] R. Reiter, “A Theory of Diagnosis from First Principles,” *Artificial Intelligence*, 1987.

[15] S. Vasileiou et al., “Generating Traceable Explanations for Scheduling and Constraint Problems,” 2023.

[16] Hồ Ngọc Đức, “Vietnamese Lunar Calendar Algorithms and Data,” project reference implementation.

[17] C. H. Papadimitriou et al., “Google OR-Tools CP-SAT,” software documentation and implementation reference.

[18] A. Bangor, P. Kortum and J. Miller, “An Empirical Evaluation of the System Usability Scale,” *International Journal of Human–Computer Interaction*, 2008.

