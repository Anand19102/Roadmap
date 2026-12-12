# Domain 5: Timed OA and Assessment Strategy

**Target Depth:** Strong. Platform interfaces and test composition change by employer, campus, and vendor — always follow the specific test invitation first.

---

## 8.1 Platform and Assessment Pattern Awareness *(Working to Strong)*

| Platform / Family | Common Assessment Characteristics | Preparation Response |
| :--- | :--- | :--- |
| **HirePro** | Employer-configured campus assessments; aptitude, verbal, reasoning, coding/technical MCQs, sometimes communication/video or proctoring | Practise mixed sections; learn navigation, save/submit behaviour, and test rules from the invite |
| **Mettl / Mercer Mettl** | Configurable aptitude, domain MCQ, coding, and psychometric assessments; may include browser controls/proctoring | Practise timed MCQ + coding; verify allowed tools, tab rules, calculator, and section locks |
| **HackerRank** | Coding challenges, language-specific execution, hidden tests, partial scoring, SQL or technical questions | Practise reading constraints, writing edge-case-safe code, local tests, and submitting early enough to inspect results |
| **SHL** | Ability tests (numerical, inductive, deductive, verbal, workplace); adaptive or timed formats | Practise exact SHL-style question family and pacing; do not assume all sections are present |
| **AMCAT** | Employability assessment (aptitude, English, logical reasoning, domain modules; structure varies) | Build broad aptitude/verbal fluency and practise relevant technical/domain module |
| **TCS / Service-Company OAs** | Combine aptitude/verbal/reasoning with programming logic, coding, or role-specific technical assessment | Prepare breadth, clean coding fundamentals, output prediction, debugging, and communication |
| **Product-Company OAs** | Greater weight on DSA/coding depth, edge cases, complexity, CS fundamentals, sometimes SQL/design | Prioritise independent problem solving, constraints, data structures, tests, and clear complexity analysis |

---

## 8.2 Before the Test *(Strong)*
* Read the invite fully: start/end window, duration, section order, navigation rules, negative marking, sectional cut-offs, allowed languages, IDE/compiler, calculator, and proctoring.
* Prepare device, charger, stable network, permitted browser, ID if required, quiet environment, and backup connectivity.
* Close unnecessary applications; disable notifications; test webcam/microphone only if required; never bypass proctoring or violate rules.
* Keep scratch paper only if permitted; know whether rough work must be shown or submitted.
* Never start a high-stakes assessment while uncertain about login, system compatibility, or time zone.

---

## 8.3 Time Allocation and Question Selection *(Master)*
* **First pass:** Scan the section for direct, familiar, high-confidence questions. Do not spend opening minutes fighting the hardest item.
* **Three-bucket triage:** **A** = quick/high confidence; **B** = solvable with moderate work; **C** = uncertain, lengthy, or unfamiliar. Secure A first, then B; attempt C only when expected value and remaining time justify it.
* **Per-question cap:** If no useful progress after ~60–90 seconds on a standard aptitude item, mark/skip and return if allowed.
* **Multi-question DI/puzzles:** Inspect the whole set before committing; abandon if setup is too costly.
* **Sectional locks:** Respect sectional timers and locked navigation rules.
* **Submission buffer:** Reserve the final **3–5%** of test time for unanswered easy items, code compilation/submission checks, and final submission confirmation.
* **Negative marking:** Calculate whether guessing is rational from penalty and number of options; never assume zero penalty. Do not change an answer purely from anxiety.

---

## 8.4 Coding OA Execution and Debugging Under a Clock *(Strong)*
* Read full statement, input/output format, constraints, examples, and edge cases before coding.
* Identify expected complexity from constraints; choose data structure before implementation.
* Write the simplest correct baseline; avoid unnecessary abstraction under a clock.
* Test: normal case, minimum size, maximum/large case, duplicates, sorted/reverse-sorted, all-equal values, negative/zero values, boundary indices.
* Check off-by-one errors, loop bounds, integer division, overflow assumptions, empty input, multiple test cases, and raw input parsing.
* Trace small examples by hand; remove debug `print()` statements before submitting.
* Classify failures (compile error, runtime error, wrong answer, TLE, MLE) and test one hypothesis at a time.
* Submit a correct partial solution if time is running out, then optimize if feasible.
* For SQL OAs: verify join cardinality, `NULL` behaviour, grouping level, duplicates, tie handling, and ordering.
* For technical MCQs: eliminate impossible choices first; distinguish language semantics from compiler/runtime specifics.

---

## 8.5 Post-Test Review *(Strong)*
* Record question family, time spent, confidence, outcome, and root cause (respect confidentiality rules).
* Classify mistakes: concept gap, misread, calculation, diagram, code logic, edge case, time management, platform navigation, or stress.
* Convert recurring errors into a short drill or Anki card; do not merely reread solutions.
* Track attempted/correct/wrong/skipped, accuracy, time per question, and section scores; adjust one process variable at a time after 2–3 mocks.

### Mastery Gate — OA Readiness
* Complete full-length mocks for aptitude/reasoning/verbal and at least one coding-style assessment in the relevant platform format.
* Maintain stable accuracy and pacing across three consecutive mocks.
* Demonstrate a repeatable skip/return strategy and comply with section navigation rules.
* Submit coding solutions with explicit edge-case checks and enough time for final submission confirmation.
* Maintain an error log showing declining recurring mistake categories.
