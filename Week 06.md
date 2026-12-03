---
week: 6
status: not-started
---
# Week 06: Kernels and Comparing Representations

← [Week 05](Week%2005.md) | [00 Start Here](README.md) | [Week 07](Week%2007.md) →

## Study (~5 hrs)
- [ ] Strang 18.06, lecture 27 (positive definite matrices)
- [ ] Kornblith et al., 2019, *Similarity of Neural Network Representations Revisited* (the CKA paper)

## Concepts to write up (~1 hr)
- [ ] [Gram Matrix](Gram%20Matrix.md)
- [ ] [Positive Semidefinite Matrix](Positive%20Semidefinite%20Matrix.md)
- [ ] [CKA](CKA.md)
- [ ] [Invariance](Invariance.md) *(added for Claude Lessons)*

## Exercises (~1 hr)
- [ ] Prove that X Xᵀ is positive semidefinite.
- [ ] Why does CKA center the Gram matrices first?

## Code (~1 hr)
- [ ] Implement linear CKA in numpy from the paper's formula. Check: CKA(X, X) = 1, and CKA(X, XR) = 1 for a random orthogonal R.
  Save it in `Code/week06/`.

## Problem set: grind (~2 hrs)
Work on paper first, then check the solutions. Write every miss in the Weekly Review.
- [ ] [18.06 Problem Set 9](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/pages/assignments/) · [solutions](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/mit18_06s10_pset9_s10_soln/)
- [ ] Self-test: [18.06 Exam 3](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/pages/exams/) and the [Final](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/pages/exams/). Do the final over two sittings

## Lesson with Claude
- [ ] **Before the CKA paper:** [Lesson 4: What counts as "the same"](Claude%20Lessons.md#lesson-4-what-counts-as-the-same). Fill in the prediction table in [Invariance](Invariance.md) first, then test it in `Code/week06/`.

## Checkpoint: answer without notes before moving on
- [ ] Why compare Gram matrices instead of raw embeddings?
- [ ] What invariances does CKA have, and why do they matter?

## Review
Use the **Weekly Review** template here when the week is done.
