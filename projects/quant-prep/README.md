[← All projects](../../README.md)

# FlowPrep

**Native iOS practice app** · SwiftUI · Swift Charts · procedural problem generation

FlowPrep started as separate mental-math and number-sequence trainers and now combines them in one SwiftUI app. It is built around a short feedback loop: practice a skill, take a timed set, and review the types of questions that cost points.

![FlowPrep mock screens showing a mental-math question, exam progress without a live score and a review by question family.](overview.svg)

*Illustrated interface with sample questions and fictional scores.*

## Practice and exam modes

Practice mode offers focused drills and immediate explanations. Exam mode uses a fixed timer and holds scoring and explanations until the end. The mental-math format advances one question at a time. The sequence format lets users navigate, flag questions, and leave them blank.

## Generating usable questions

The app generates questions and answer choices from rules for fractions, decimals, percentages, algebra, and number patterns. The same problem families can produce new questions across sessions. The project includes automated checks for question generation, scoring, and leaderboard ordering.

## What the review shows

Post-exam review groups mistakes by question family and tracks accuracy and pace over time. It gives the user a concrete topic to drill before the next attempt.

[← All projects](../../README.md)
