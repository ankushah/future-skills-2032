# Future Skills Studio: 2032

A six-week, hands-on course on reading evidence, working with AI, thinking in systems, and solving problems with people. Ten lessons use plain language, diagrams, optional GIFs, quick checks, and a printable workbook.

**[Open the live course](https://ankushah.github.io/future-skills-2032/)** · [Start Lesson 1](https://ankushah.github.io/future-skills-2032/lesson-01.html) · [Study plan](https://ankushah.github.io/future-skills-2032/plan.html) · [Print the workbook](https://ankushah.github.io/future-skills-2032/Future%20Skills%20Workbook.pdf)

## Who this plan is for

| Learner | Start here | Finish with |
| --- | --- | --- |
| Teens and adult beginners | **Paper track**, 15–25 minutes per session. No coding, account, or paid AI tool required. | A paper help-desk demo, a simple system diagram, and an explanation of what the system should do when it is unsure. |
| Working developers new to AI | **Engineer track**, 45–60 minutes per session. Familiarity with Java/Spring Boot and React helps; AI experience is not expected. | A small working demo and a portfolio case study for applied AI or forward-deployed engineering, where you build and test solutions alongside users. |
| Parents, tutors, and mentors | Start with the paper track. Ask the learner to predict an answer, work it out, then teach it back; use the tutor key after the attempt. | A short explanation in the learner's own words, plus one misconception to revisit. |

Choose one track first. You can try the other later. The engineering project is a guided assignment, not an application already built in this repository.

## What to do, week by week

Use up to five sessions per week. For each topic: read the example, try the task, check your answer, explain it without notes, and save one piece of work.

| Week | Practice | Save this |
| --- | --- | --- |
| 1 · [Lessons 1–2](https://ankushah.github.io/future-skills-2032/lesson-01.html) | Read both chart axes. Check three AI claims against a source. | A labeled chart sketch and a corrected answer. |
| 2 · [Lessons 3–4](https://ankushah.github.io/future-skills-2032/lesson-03.html) | Clean duplicate and missing records. Compare a rule with a model or a mock answer. Draw normal and failure paths. | A clean sample dataset and a system diagram. |
| 3 · [Lessons 5–6](https://ankushah.github.io/future-skills-2032/lesson-05.html) | Decide who can see which data. Sketch two screens, watch one person use one, then revise it. | A permissions table and a before/after screen sketch. |
| 4 · [Lesson 7](https://ankushah.github.io/future-skills-2032/lesson-07.html) | Interview a pretend user. Repeat their problem back, agree on a goal, and write down one constraint. | A discovery note and a measurable goal for a small trial. |
| 5 · [Lessons 8–9](https://ankushah.github.io/future-skills-2032/lesson-08.html) | Measure speed and errors against the old process. Estimate one resource cost. Decide when to stop the trial. | A scorecard, a stop rule, and an estimate with units. |
| 6 · [Lesson 10](https://ankushah.github.io/future-skills-2032/lesson-10.html) | Build the smallest demo for your track. Rehearse one answerable, one ambiguous, and one unsupported request. | A three-minute demo and a short explanation of one limitation. |

### Finish line: Paper track

- [ ] Draw how a pretend club help desk receives and reviews a request.
- [ ] Write three fictional requests and a short club guide. Mark which request the guide can answer and which ones need a human.
- [ ] Show a partner the demo and explain one design decision and one way it could go wrong.

### Finish line: Engineer track

- [ ] Describe the user's current workflow, one pain point, and how you would measure improvement against the existing process.
- [ ] Write ten synthetic support tickets with expected outcomes before building. Include a normal case, ambiguous input, missing evidence, and a timeout case.
- [ ] Build a minimal **React form → Spring Boot → read-only runbooks → model or stub → validation → human review** flow. Use fake data only. A draft never sends itself.
- [ ] Compare the solution with a simple rules baseline. Report correct outcomes and manual-review cases separately. If using a stub, label the results as workflow tests, not proof of model quality.
- [ ] Demo a supported answer with its source, and a failure that goes to manual review. Save an architecture diagram, test scorecard, and one-page case study with a rollback rule.

If you use Codex, ask for a plan and one failing test first. Keep each change small, review the diff, and run the tests yourself. Start with a stub if you do not have an API key.

## Use the files offline or on paper

- **Offline:** Choose **Code → Download ZIP**, extract it, and open `index.html` in a browser. External references need internet access. Lesson checkmarks stay in that browser when local storage is available.
- **Print:** Open the [workbook PDF](Future%20Skills%20Workbook.pdf) for exercises and the tutor key. Print the relevant lesson too if you want the worked example alongside the exercise. Each lesson also has **Print / PDF**. Animations are off by default and have still diagrams and captions.
- **Reference:** Use the [glossary](https://ankushah.github.io/future-skills-2032/glossary.html) and [source notes](https://ankushah.github.io/future-skills-2032/sources.html) as needed. The employer survey reports expectations, not a forecast for an individual job.

## Maintain and redeploy the site

GitHub Pages serves the repository root from `main`. Edit the relevant HTML, CSS, or JavaScript; check links and images locally; then push to `main` and verify the Pages build and the updated live page. There is no Redocly, npm, or separate build step. Keep personal information, credentials, and real support tickets out of this public repository.
