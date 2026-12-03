---
week: 5
status: not-started
---
# Week 05: SVD and PCA

← [Week 04](Week%2004.md) | [00 Start Here](README.md) | [Week 06](Week%2006.md) →

## Study (~5 hrs)
- [ ] Strang 18.06, lecture 29 (SVD)
- [ ] MML ch. 4.5–4.6 and ch. 10 (PCA)
- [ ] Optional: Strang 18.065 (Linear Algebra and Learning from Data), early lectures

## Concepts to write up (~1 hr)
- [ ] [Singular Value Decomposition](Singular%20Value%20Decomposition.md)
- [ ] [PCA](PCA.md)
- [ ] [Orthogonal Procrustes](Orthogonal%20Procrustes.md) *(added for Claude Lessons)*

## Exercises (~1 hr)
- [ ] Show that the singular values of A are the square roots of the eigenvalues of AᵀA.
- [ ] Explain why the best rank-k approximation keeps the top k singular values.

## Code (~1 hr)
- [ ] Compress a grayscale image with truncated SVD at several ranks. Then run PCA on your embeddings and plot them in 2D.
  Save it in `Code/week05/`.

## Problem set: grind (~2 hrs)
Work on paper first, then check the solutions. Write every miss in the Weekly Review.
- [ ] [18.06 Problem Set 10](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/pages/assignments/) · [solutions](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/mit18_06s10_pset10_s10_sol/)
- [ ] [MML](<https://mml-book.github.io/book/mml-book.pdf>) ch. 4 exercises on SVD and matrix approximation
- [ ] [MML](<https://mml-book.github.io/book/mml-book.pdf>) ch. 10 (PCA) worked examples: redo them without looking

## Lesson with Claude
- [ ] **After SVD:** [Lesson 3: Reprojecting one survey onto another](Claude%20Lessons.md#lesson-3-reprojecting-one-survey-onto-another). Do the rotation-recovery exercise in [Orthogonal Procrustes](Orthogonal%20Procrustes.md) and save it in `Code/week05/`.

## Checkpoint: answer without notes before moving on
- [ ] What are U, Σ, V each doing?
- [ ] How is PCA just SVD on centered data?

## Review
Use the **Weekly Review** template here when the week is done.
