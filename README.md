# QuizCraft — EdBytes Milestone 4 (Advanced)

An enhanced three-question quiz built using HTML, CSS and vanilla JavaScript.

## Features
- Exactly three quiz questions and score out of three
- One selection per question
- Immediate correct/incorrect feedback and explanation
- Progress indicator and live score
- Final results view and answer review
- Restart quiz
- Responsive layout and accessible focus states

## Run
Open `index.html` directly in a browser, or use VS Code Live Server.

## Tests
1. Correct run: select the correct choice for all three questions; result must be 3/3.
2. Mixed run: select correct answers for Q1 and Q3 but a wrong answer for Q2; result must be 2/3.
3. Boundary: clicking Next before choosing an answer is disabled.
4. Double-click prevention: a selected answer is locked; score only increments once.
5. Restart: resets score, progress and answer review.
6. Mobile: use browser device mode and check for horizontal overflow.

## Submission test note
Tested correct-answer run (3/3) and mixed-answer run (2/3), with answer locking, progress, review and restart behaviour checked. Replace this note with your own observations after testing.
