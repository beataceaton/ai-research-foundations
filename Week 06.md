---
week: 6
status: not-started
---
# Week 06: Kernels and Comparing Representations (CKA)

← [Week 05](Week%2005.md) | [00 Start Here](README.md) | [Week 07](Week%2007.md) →

> **By the end of this week:** four concept pages, written in your own words.
> [Gram Matrix](Gram%20Matrix.md) · [Positive Semidefinite Matrix](Positive%20Semidefinite%20Matrix.md) · [CKA](CKA.md) · [Invariance](Invariance.md)

**Work top to bottom.** Whenever a step says *→ page*, open that concept page and add to it before moving on.

## 1. Intuition (~2 hrs)
- [ ] Code warm-up: take your Week 3 embeddings X and compute X @ Xᵀ. Compare it with your cosine-similarity heatmap. What's the same, and what's different? → draft [Gram Matrix](Gram%20Matrix.md)
- [ ] [Lesson with Claude 4: What counts as "the same"](Claude%20Lessons.md#lesson-4-what-counts-as-the-same). Fill in the prediction table in [Invariance](Invariance.md) first, then test it in `Code/week06/`. → draft [Invariance](Invariance.md)
- [ ] Read Kornblith et al. 2019, sections 1–3 only (the problem and what a similarity index should be invariant to). Skip the math you can't follow yet and mark it.

## 2. First practice (~1.5 hrs)
- [ ] By hand: prove that X Xᵀ is positive semidefinite. → draft [Positive Semidefinite Matrix](Positive%20Semidefinite%20Matrix.md)
- [ ] By hand: why does CKA center the Gram matrices first?
- [ ] [18.06 Problem Set 9](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/pages/assignments/) · [solutions](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/mit18_06s10_pset9_s10_soln/). Skip and mark anything you haven't met yet.

## 3. Lectures and the paper (~3 hrs)
- [ ] Strang 18.06, lecture 27 (positive definite matrices) → page
- [ ] Read the rest of Kornblith et al. 2019, *Similarity of Neural Network Representations Revisited* → draft [CKA](CKA.md)
- [ ] Go back to the Problem Set 9 questions you skipped.

## 4. Code (~1 hr)
- [ ] Implement linear CKA in numpy from the paper's formula. Check: CKA(X, X) = 1, and CKA(X, XR) = 1 for a random orthogonal R. Save it in `Code/week06/`. → [CKA](CKA.md)
- [ ] *Optional side project:* [Computer Vision Project, Milestone 3](Computer%20Vision%20Project.md#milestone-3): compare CLIP and DINOv2, with your CKA

## 5. Lock it in (~2.5 hrs)
- [ ] **Explain it back** with the [explain-back prompt](Claude%20Lessons.md#explain-it-back). Fix what you couldn't answer.
- [ ] **Finish your pages.** Own definition, worked example, links, `status: done`.
- [ ] **Self-test:** [18.06 Exam 3](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/pages/exams/) and the [Final](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/pages/exams/). Do the final over two sittings; it's fine if this spills into next week.
- [ ] **Checkpoint.** Answer from your pages, then out loud without them:
  - Why compare Gram matrices instead of raw embeddings?
  - What invariances does CKA have, and why do they matter?
- [ ] **Review.** Fill in the [Weekly Review](Weekly%20Review.md) template here. Write every problem-set miss in it.
