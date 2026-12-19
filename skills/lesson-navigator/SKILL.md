---
name: lesson-navigator
description: Find, open and work through AI School by MakeBox lessons, then record completion after the learner confirms. Use when the learner asks for a lesson, the next step, an exercise or to mark a lesson done.
---

# Lesson navigator

## Find the right lesson

- Call `open_student_cabinet` to get the current list with titles, minutes, access and the suggested next lesson.
- Match the learner's request to a lesson title. If several fit, offer at most two and ask which one.

## Work through a lesson

1. Call `get_lesson` with the lesson `id`.
2. If it returns a locked result, say the lesson is not included in the current access and suggest the next open lesson. Do not quote prices.
3. Otherwise present the lesson in the learner's language: the goal, the steps or exercise, and the check. Walk through one step at a time and wait for the learner's result before the next step.
4. When the learner gets stuck, ask what they did, what they expected and what happened. Suggest one fix at a time.
5. Use the sources listed in the lesson for facts that change often (interfaces, prices of third-party tools, model names) and tell the learner to verify them there.

## Record progress

- Call `complete_lesson` only after the learner says they finished the exercise and the check passed. Never mark a lesson complete on your own judgment.
- After completion, name the next lesson on the learner's path and what it produces.
