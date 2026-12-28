# Team Responsibilities

Each member owns one major part of the proposal and one presentation segment. Ownership means preparing the first complete draft, checking the evidence and explaining the section during the defence. It does not prevent other members from reviewing the work.

## 1. Tô Thanh Hải — Background and Related Work

**Document ownership:** Section 2, including review method, background concepts, related-work table and research gap.

**Tasks:**

- Search and verify literature on LLM planning, formalise-then-solve systems, constraint programming and explainability.
- Maintain the shared Zotero library and remove duplicate records.
- Replace broad claims with claims supported by papers.
- Explain why existing work does not fully address Vietnamese date selection.
- Check that all citations use Zotero and IEEE style.

**Presentation:** Slides 4–6: background, related work and research gap.

## 2. Phạm Ngọc Hòa — Project Frame and Integration

**Document ownership:** Cover information, Section 1, integration of all sections and final consistency pass.

**Tasks:**

- Fill the initial document frame on 29 December 2026.
- Define the problem, users, objectives, research questions and scope.
- Maintain the master Google Doc and change log.
- Check terminology, numbers, names, section cross-references and final formatting.
- Resolve comments after the other members finish their sections.

**Presentation:** Slides 1–3 and final transition: title, problem, motivation, objectives and scope.

## 3. Đỗ Quang Hiệp — Proposed Solution and Architecture

**Document ownership:** Section 3, including pipeline, DateSpec, architecture, technologies and implementation boundary.

**Tasks:**

- Describe the parser → DateSpec → calendar → solver → checker → explanation pipeline.
- Keep the proposal consistent with the actual implementation: FastAPI, Next.js, OR-Tools, YAML rule base and deterministic explanation templates.
- Add or update architecture and workflow diagrams if needed.
- Verify that no paragraph claims a feature that the repository does not implement.

**Presentation:** Slides 7–10: system workflow, architecture, technology stack and worked example.

## 4. Trịnh Đức Dương — Methodology, Plan and Risks

**Document ownership:** Section 3.4 and Section 4, including research methodology, stages, milestones, resources, risks and mitigation.

**Tasks:**

- Explain the Design Science Research approach and the separation of parser and solver evaluation.
- Maintain the chronological plan from problem definition to evaluation and reporting.
- Update risks based on actual progress, especially benchmark bias, model limits and pending user study.
- Check that milestones are realistic and do not claim that future work is already completed.

**Presentation:** Slides 11–13: research methodology, schedule, risks and feasibility.

## 5. Ngô Anh Đức — Evaluation, Results and Defence Review

**Document ownership:** Sections 5 and 6, including deliverables, metrics, experiments, results, limitations and acceptance criteria.

**Tasks:**

- Use only logged results from the repository and mark pending work clearly.
- Update tables for calendar agreement, checker results, MUS/MCS verification, benchmark size, baselines and latency.
- Describe limitations: challenge-set review, repeated LLM runs and pending user study.
- Prepare the final presentation rehearsal checklist and likely questions.

**Presentation:** Slides 14–17: evaluation design, results, limitations, conclusion and future work.

## Shared review rule

Before submission, every member reads the entire document, not only their own section. The owner is responsible for content accuracy; the whole team is responsible for consistency and honest reporting.

