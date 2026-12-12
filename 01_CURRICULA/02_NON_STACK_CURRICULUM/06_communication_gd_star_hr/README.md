# Domain 6: Communication, GD and Behavioural / HR Interviews

**Target Depth:** Strong (Project Defense: Master). Communicate clearly, give evidence, show judgement, and make your actual contribution easy to understand.

---

## 9.1 60–90 Second Self-Introduction *(Strong)*
Flexible structure (never a memorised script):
1. **Present:** Degree, year, institution, and current area of technical focus.
2. **Evidence:** One or two relevant projects or experiences; state what you personally built or improved.
3. **Strength:** One or two defensible strengths supported by behaviour (e.g., structured problem solving, explaining technical ideas, persistence in debugging).
4. **Direction:** Kind of internship/role you are seeking and why it fits your current skills.
5. **Close:** Natural transition inviting the interviewer to explore a project or skill.

*Avoid:* Family biography, irrelevant school history, inflated adjectives, listing every technology, claiming undefendable expertise, or speaking for 2+ minutes when asked for a brief intro.

---

## 9.2 STAR Story Bank *(Strong)*
Prepare **8–10 truthful stories** (Situation, Task, Action, Result + short reflection). Prepare both a **30-second summary** and a **90-second detailed version** for each. Quantify results only when measured.

| Story Category | Evidence to Prepare |
| :--- | :--- |
| **Ownership** | A task you took responsibility for; how you clarified scope and completed it |
| **Problem solving** | A difficult bug or ambiguous problem; hypotheses, tests, and final fix |
| **Teamwork** | A collaboration where roles, communication, or coordination mattered |
| **Conflict / disagreement** | How you listened, separated facts from assumptions, and reached a workable decision |
| **Failure / setback** | A real mistake; impact; accountability; corrective action; changed behaviour |
| **Learning quickly** | A new tool/concept learned to complete a defined task; evidence of application |
| **Leadership / initiative** | A time you organised work, supported others, or improved a process without relying on title |
| **Pressure / prioritisation** | Competing deadlines; trade-offs; what you delivered and what you communicated |
| **Ethics / integrity** | A situation involving accuracy, attribution, confidentiality, or refusing to overstate work |

---

## 9.3 11-Point Project-Defence Framework *(Master)*
1. **Problem and user:** Who has the problem, what they need, and why it matters.
2. **Scope:** Core use cases and explicit non-goals.
3. **Architecture:** Client/API/service/data layers; major components and why they exist.
4. **Request/data flow:** Trace one important user action end-to-end (validation → business logic → DB → response).
5. **Data model:** Entities, relationships, constraints, indexing choices, and trade-offs.
6. **Failure handling:** Validation failures, unavailable dependencies, timeouts, malformed inputs, recovery.
7. **Security:** Authentication, authorisation, ownership boundaries, secret handling, risks considered.
8. **Testing:** What is tested, what is mocked, negative cases, known gaps.
9. **Trade-offs:** Why modular monolith, chosen DB, retrieval method, chunking strategy, or deployment path fit the scope.
10. **Personal contribution:** Distinguish your code/design/debugging from teammates', tutorials, generated code, and scaffolding.
11. **Limitations and next steps:** One or two real limitations and a prioritised improvement.

### 8-Step Bug-Defense Mini-Framework
* Symptom & reproducible steps → expected vs. actual behaviour → smallest failing example → hypotheses → evidence/logs/tests → root cause → fix → regression test → remaining risk.
* Never say "I fixed a bug" without describing the failure and verification. For unresolved bugs, explain what you isolated, ruled out, and the next experiment.

---

## 9.4 Group Discussion *(Strong)*
* **Opening:** Define the topic and frame 2–3 dimensions without pretending exhaustive knowledge.
* **Structure:** Context → key arguments → evidence/examples → counterpoint → synthesis.
* **Contribution:** Enter early enough to be heard without interrupting; add a new point, clarify a distinction, or summarise disagreement.
* **Listening:** Refer accurately to a previous speaker's point before extending or challenging it.
* **Disagreement:** Challenge the argument, not the person ("I see the point; another consideration is...").
* **Balance:** Concise turns; invite quieter members; neither dominate nor remain silent.
* **Closure:** Summarise agreement, unresolved trade-offs, and a practical conclusion if asked. If unfamiliar, reason from first principles and state assumptions without inventing facts.

---

## 9.5 Common HR Questions *(Strong)*
* Tell me about yourself; why this role/company; why should we hire you; what do you know about the role?
* Strengths and development areas; feedback received; how you respond to criticism.
* Failure, conflict, difficult teammate, deadline pressure, leadership moment, ethical decision.
* Why CSBS; which area of technology interests you and why; what you are learning now.
* Project you are proud of; what you would change; personal contribution.
* 3–5 year learning goals; relocation, work mode, joining date, higher studies, other offers, compensation (answer honestly and consistently).
* **Questions to ask:** Role expectations, team structure, onboarding, success criteria, mentorship, technology/problem area.

---

## 9.6 Delivery and Interview Etiquette *(Working to Strong)*
* Speak at a measured pace; short sentences; pause before complex answers; avoid filler chains.
* Use a whiteboard/diagram for architecture, DB normalisation, scheduling, or network flow.
* When unsure: state what you know, identify uncertainty, and reason carefully — never bluff.
* Answer the exact question first, then add context. Keep camera, audio, attire, and background professional; send concise follow-ups only when appropriate.

### Mastery Gate — Interview Communication Readiness
* Deliver a natural 60–90 second introduction without reading.
* Tell at least 8 STAR stories with clear personal actions and truthful outcomes.
* Explain the flagship project for 3–5 minutes and answer follow-ups on architecture, bugs, trade-offs, and limitations.
* Participate in a mock GD with balanced airtime, listening, and synthesis.
* Answer common HR questions consistently and ask two role-relevant questions.
