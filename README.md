# AMC MCQ study plan

A 20-week, subject-by-subject study plan for the Australian Medical Council (AMC) CAT MCQ exam, packaged as a Claude skill.

## Contents

- `amc-mcq-study/SKILL.md`: The skill. It holds the exam facts, the blueprint weights, the weekly method, the week-by-week subject plan and the rules Claude follows for daily plans, quizzes and memory.
- `amc-mcq-study/quiz-template.html`: The interactive quiz page. One question at a time, and choosing an option reveals the answer and explanation.
- `memory/progress.md`: Start date, current week, set-up checklist, scores, weak topics and the session log.
- `memory/error-log.md`: Every missed question, with reason code and one-line fix.
- `memory/quiz-history.md`: Every quiz question already asked, so none are repeated.

## Plan at a glance

| Weeks | Phase | Focus |
|---|---|---|
| 1 | Set-up | Baseline mock, resources, Australian systems |
| 2 | Subject | Population health and ethics |
| 3 to 6 | Subject | Adult medicine |
| 7 to 9 | Subject | Obstetrics and gynaecology |
| 10 to 11 | Subject | Mental health |
| 12 to 14 | Subject | Adult surgery |
| 15 | Subject | Child health |
| 16 to 18 | Mixed | Mixed timed blocks, official AMC questions |
| 19 to 20 | Mocks | Full mocks, taper, exam |

## Using it as a Claude skill

Add the `amc-mcq-study` folder as a skill. Then ask Claude things like "Let's study", "What do I study this week?", "Quiz me on antenatal care" or "I scored 58% on surgery, adjust the plan".

## Memory

Claude reads the `memory/` folder at the start of each session and updates it at the end, so every session picks up where the last one stopped. The files live on the default branch: merge memory updates there so the next session sees them.
