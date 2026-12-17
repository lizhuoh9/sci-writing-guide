# Guide to Writing Technical Reports and Engineering White Papers (Including Benchmark Archiving and Troubleshooting Retrospectives)

**语言 / Language / 언어：** [中文](./WRITING_GUIDE_TECHNICAL_REPORT.md) | English (current) | [한국어](./WRITING_GUIDE_TECHNICAL_REPORT.ko.md)

> **Scope**: Internal R&D technical reports, algorithm or solver benchmark archives, engineering white papers, project milestone acceptance reports, and experimental/troubleshooting retrospective documents.
> **Usage Note**: This guide does not assume the reader or collaborating AI has read any external writing textbooks; every requirement is stated as concrete actionable items with positive and negative examples.

---

## 1. First Clarify: How Does a Technical Report Differ Fundamentally from an Academic Paper?

Review the table below before drafting to avoid turning a technical report into an "incomplete paper" or turning a paper into a "cluttered experiment log":

| Dimension | Academic Paper | Technical Report / Engineering White Paper |
| :--- | :--- | :--- |
| **Audience** | Journal reviewers, external academic peers | Team engineers, project leads, clients/acceptance reviewers, your future self six months later |
| **Reading Pattern** | Read front-to-back in argument order to evaluate novelty | **Skimming and lookup first**: read Page 1 conclusions and risks first, then jump straight to specific sections for parameters, commands, or data |
| **Top Criterion** | Focused claim, novel insight, tight word budget | **Direct conclusions, complete information, reproducible by anyone following it, failed attempts documented** |
| **Off-Thread Experiments & Failed Attempts** | Must be cut decisively to avoid distracting readers | **Must be archived**, explicitly documenting why they failed so later engineers do not repeat dead ends |
| **Where Conclusions Sit** | Can build context and contradiction first and reveal in Results | **Must sit at the very beginning** (Page 1 Executive Summary)—zero suspense |

---

## 2. Standard Section Structure (From Most Important to Most Detailed)

Organize the document strictly across these 8 sections. For a brief troubleshooting report, Sections 3–4 may be merged, but **Sections 1, 2, 6, and 7 must never be omitted**.

### Section 1: Document Metadata Table (Cover or Top of Page 1)
Before the first line of body prose, provide a fixed table covering all traceability fields—none optional:
- **Document title, version number, date written, authors**;
- **Corresponding code repository and exact commit ID (Git Commit Hash)** (never write merely "latest version");
- **Exact versions of core software, solvers, and dependencies** (e.g., `Python 3.11.8`, `Taichi 1.7.4`, `CUDA 12.4`, as default algorithms can differ across versions);
- **Hardware and runtime environment** (CPU/GPU model, OS, single/double precision setting, whether fast-math optimizations such as `fast_math` are enabled);
- **Storage paths for raw output data and logs**.

### Section 2: Executive Summary (≤ 1 Page, Conclusions First)
Assume a decision-maker or busy teammate has only 2 minutes: reading this single page must deliver every core answer. State directly in 4 items:
1. **Task Objective**: Which concrete engineering problem this test, development effort, or troubleshooting pass addresses;
2. **Core Conclusions and Acceptance Status**: List the 2–4 most critical quantitative metrics directly and state "Pass" or "Fail" against acceptance criteria;
3. **Trade-Offs and Risk Boundaries**: What cost was paid in speed, memory, accuracy, or stability, and under which regimes it fails or remains unverified;
4. **Recommended Next Actions**: Provide 1–3 concrete, actionable next steps (who / which module should do or avoid what next).

> **Negative example**: "With rapid advances in field X, this report conducts a comprehensive study of system performance, analyzing parameter effects across multiple experiments and yielding useful reference insights." (After reading it, no one knows what happened or whether it can be deployed.)
> **Positive example**: "Switching the pressure solver to preconditioned conjugate gradient reduced single-step runtime on the 2M-cell 3-D case from `142 ms` to `61 ms` (`2.33x` speedup), with peak lift changing by `0.8 %` relative to baseline (meeting the `< 2 %` acceptance threshold). However, GPU memory usage rose by `18 %`, and iterations failed to converge when cell aspect ratio exceeded `12`. Recommend enabling by default for standard cases, with a startup check that falls back to the robust setting for high-aspect-ratio grids."

### Section 3: Engineering Objectives, Acceptance Criteria, and Scope Boundaries
- **Quantitative Acceptance Metrics**: State each metric's name, unit, calculation formula, reference baseline source, and pass threshold;
- **Hard Constraints**: Compute budget, per-step runtime limit, VRAM/RAM ceiling, accuracy floor, compatibility constraints;
- **Explicit Out-of-Scope Coverage (Prevent Misuse)**: List regimes **not** verified in this test (e.g., "Tested only single-phase incompressible flow; multiphase flow and thermal coupling are excluded").

### Section 4: Solution Description and "Complete Reproducible Operating Checklist"
The core requirement of this section is: **another engineer who never worked on the project must be able to set up the environment, configure parameters, and reproduce identical results from scratch without asking you a single question.**
All 3 layers below are mandatory—missing even one fails the standard:
1. **Complete Description (What Was Done)**:
   - Provide an overall flowchart or module call graph;
   - List core mathematical/physical equations, and **define every letter and symbol in prose with its physical meaning and unit** (never drop bare equations unexplained);
   - Tabulate every input parameter completely (specify whether geometric dimensions are diameter, radius, or edge length; material properties; time step; cell count; convergence tolerance; max iterations; boundary conditions; initial conditions; input excitation waveform, period, and duration; statistical averaging window);
   - Provide copy-pasteable **exact run commands, configuration filenames, and post-processing script paths**.
2. **Design Rationale (Why Chosen)**:
   - Explain why the chosen algorithm, grid size, time step, filtering scheme, or boundary setup was selected—never write "worked best after several trials."
3. **Comparative Evidence (Why Better Than Alternatives)**:
   - Whenever claiming "Option A outperforms Option B," attach measured data, computational complexity comparisons, or explicit engineering constraints. **A rationale without supporting evidence is merely a subjective assertion, not a valid argument.**

### Section 5: Benchmark Verification and Sensitivity / Robustness Results
- **Lead with a Summary Comparison Table, Then Expand Item by Item**: Place old baseline vs. new method side by side with key metrics, deltas, units, and Pass/Fail status.
- **Every Number Must Carry Four Pieces of Information**, leaving nothing to guesswork:
  1. Which physical quantity or performance metric it is;
  2. Where, when, or over which statistical window it was evaluated;
  3. Relative to which baseline the difference or percentage is computed (state the denominator explicitly);
  4. Whether it is measured, simulated, or theoretically estimated.
- **Group Sensitivity and Robustness Tests by "Specific Risk Type"** (never lump all tests together):
  - For example: grid-refinement convergence, time-step sensitivity, material/input perturbation, extreme-regime stability, and GPU multi-run numerical variance;
  - Structure each group in 4 fixed steps: `What the potential risk is → Which control test was run → What the quantitative outcome was → What it means for engineering deployment`.

### Section 6: Failed Attempts, Anomalies, and Troubleshooting Log (The Most Valuable Section of a Technical Report)
Many teams repeat dead ends six months later because technical reports record only what worked. This section must document honestly:
- **Rejected Alternatives**: List methods tried and discarded, their concrete measured behavior at rejection (e.g., "3x slower" or "diverged at step 400"), and why they were dropped;
- **Anomaly and Debugging Chain**: Record trigger conditions, reproduction steps, suspects investigated, and the final fix;
- **Strictly Distinguish Three Tiers of Root-Cause Conclusions; Never Write Guesses as Confirmed Causes**:
  1. **Confirmed Root Cause**: A single-factor control varying only this factor caused the symptom to appear or vanish → state directly `"Root cause confirmed as X; control results in Table Y"`;
  2. **Highly Suspected Cause**: Magnitude, trend, or onset timing matches the mechanism, but no single-factor isolation test has been run → write `"Behavior is consistent with X and tentatively attributed to X (pending single-factor control)"`;
  3. **Cause Unknown**: No evidence yet → write directly `"Trigger condition identified as X, but underlying mechanism remains unknown; temporary workaround Y is currently active"`.

### Section 7: Engineering Trade-Off Analysis, Known Limitations, and Follow-Up Action List
- **Confront Multi-Objective Trade-Offs Directly**: Engineering solutions rarely maximize accuracy, speed, memory efficiency, and generality simultaneously. Use a trade-off table showing which two objectives the current solution prioritizes, where compromises were made, and where its operating boundaries lie.
- **Actionable Follow-Up Checklist with Ownership Boundaries**: Prioritize backlog items (`P0 Must Fix` / `P1 Recommended Optimization` / `P2 Long-Term Watch`), specifying target change, expected gain, and acceptance criterion for each.

### Section 8: Appendix (Full Raw Data Tables, Config Files, and Script Index)
Place complete parameter tables too large for the main body, full configuration files, full error-log snippets, and raw data file manifests here for archiving.

---

## 3. Seven Language and Formatting Rules for Crystal-Clear Technical Reports

1. **Put the Conclusion in the First Sentence of Every Paragraph; Follow with Procedure and Conditions**
   - *Negative*: "Under a 2M-cell grid, time step `1e-4 s`, inlet velocity `0.5 m/s`, second-order upwind scheme, and 5000 steps, post-processing over `t = 2–4 s` showed that drag coefficient dropped by `4.2 %` relative to baseline." (Readers wade through 40 words of conditions before reaching the point.)
   - *Positive*: "On the medium grid (2M cells), switching to second-order upwind lowered the drag coefficient by `4.2 %` relative to baseline (`t = 2–4 s` averaging window, `dt = 1e-4 s`, inlet `0.5 m/s`)."
2. **Eliminate "Author-Only" Information Gaps (8-Item Audit)**
   After writing each section, read as an engineer unfamiliar with the project and check for missing:
   1. Internal project codenames or undefined abbreviations;
   2. Units, statistical windows, or denominators for percentages;
   3. Unstated default flags or hidden assumptions (e.g., "double precision enabled by default," "turbulence model off by default");
   4. Skipped intermediate reasoning steps;
   5. Exact software, solver, or script versions;
   6. Why certain failed/anomalous runs were excluded;
   7. Text explaining which curve to look at and what conclusion a figure supports;
   8. Whether a reported error or bias is "already fixed" or "still present."
3. **Explain Complex Algorithms or Equations in Plain Language First**
   - Never dump a full screen of derivations upfront. Explain in 1–2 plain sentences what physical/engineering relation it computes, then show the equation, define every symbol, and walk through a minimal numerical check to anchor orders of magnitude.
4. **Strip Empty Shells and Use Direct Verbs**
   - Replace `in order to achieve the purpose of` with `to`; delete `it is worth noting that the experimental results indicate` and state the result directly; replace `grid refinement operation was performed on the mesh` with `refined the grid by 2x`; replace vague adjectives ("significantly improved," "vastly better," "very stable") with exact numbers.
5. **Order Parallel Lists from Short/Simple to Long/Complex**
   - When listing multiple parameters or causes in one sentence or bullet, place the shortest, simplest item first and items with long qualifiers last to reduce cognitive load.
   - *Better*: "Tests covered single-core CPU, multi-core CPU, default single-GPU, and single-GPU with fast-math disabled and double-precision accumulation enabled."
6. **Keep Core Names 100% Consistent Throughout**
   - Use **one and only one name** for each variable, module, case ID, and config file throughout the entire document—never rename "baseline grid" to "reference discretization" in the next paragraph and "Mesh-0" in figures for variety.
7. **Figures and Tables Must Stand Alone Without Body Text**
   - State the proven conclusion in the figure title (not merely "Velocity distribution");
   - Label every curve's parameters and version in the legend, and state operating conditions, units, statistical window, and error-bar definitions (SD, SE, or min–max range) in the caption;
   - When comparing before vs. after optimization, place the old failure and new improvement side by side under **identical axis limits and viewing angles**.

---

## 4. Six Anti-Paper Rules: Habits You Must Turn Off When Writing Technical Reports

If you are used to writing academic journal papers, consciously switch off these 6 habits:

1. **Do NOT cut off-thread experiments and failed trials**: Journal papers require one tight storyline, whereas technical reports must archive dead ends and side checks (in Section 6 or Appendix) to prevent institutional amnesia.
2. **Do NOT hide core results later for suspense**: Page 1 Executive Summary must expose every pass, fail, and red-flag risk immediately.
3. **Do NOT write a long academic literature review**: No multi-decade intellectual history is needed—cite only the standards, equation sources, and baseline code directly referenced, compared, or depended upon.
4. **DO allow controlled repetition of key premises for skimmability**: Papers deduplicate strictly, whereas technical report readers jump straight to Section 5 tables; repeating exact version numbers, grid sizes, units, and baseline definitions in key subheadings, table notes, and conclusions is an essential safety guardrail.
5. **Do NOT use literary metaphors, famous quotes, jokes, or rhetorical questions**: Stay plain, exact, and unambiguous; favor tables, numbered lists, and code blocks for fast lookup by engineers and scripts.
6. **Do NOT compress prose into cryptic telegraphic phrases to save pages**: Technical reports have no 8-page journal cap; clarity and completeness always beat brevity.

---

## 5. Pre-Delivery Checklist (8 Questions)

1. Reading only the Page 1 Executive Summary, can a project lead grasp core quantitative outcomes, Pass/Fail status, top risks, and next actions within 2 minutes?
2. Six months from now, do Section 1 and Section 4 give another engineer the exact Git Commit, software/solver versions, hardware setup, full parameters, and copy-pasteable run commands?
3. Does every number carry a unit and state "which quantity, when/where evaluated, relative to whom, and how obtained"?
4. Is every symbol in every equation and every abbreviation defined in text?
5. Are "root cause confirmed by single-factor control," "highly suspected hypothesis," and "unknown cause" strictly separated?
6. Are failed attempts, rejected options, missed targets, and known failure boundaries documented honestly in Sections 6–7?
7. Are sensitivity and robustness tests grouped by specific risk type rather than dumped into a mixed log?
8. Can every figure and table stand alone without body text, and are all terms, case IDs, and parameter names 100% consistent throughout?
