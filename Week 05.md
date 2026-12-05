---
week: 5
status: not-started
---
# Week 05: SVD and PCA

← [Week 04](Week%2004.md) | [00 Start Here](README.md) | [Week 06](Week%2006.md) →

> **By the end of this week:** three concept pages, written in your own words.
> [Singular Value Decomposition](Singular%20Value%20Decomposition.md) · [PCA](PCA.md) · [Orthogonal Procrustes](Orthogonal%20Procrustes.md)

**Work top to bottom.** Whenever a step says *→ page*, open that concept page and add to it before moving on.

## 1. Intuition (~2 hrs)
- [ ] Read David Austin, [We Recommend a Singular Value Decomposition](https://www.ams.org/publicoutreach/feature-column/fcarc-svd) (AMS). A short, pictures-first explanation: every matrix is rotate, stretch, rotate. → draft [Singular Value Decomposition](Singular%20Value%20Decomposition.md)
- [ ] Play with Setosa, [Principal Component Analysis Explained Visually](https://setosa.io/ev/principal-component-analysis/). Drag the points and watch the components move. → draft [PCA](PCA.md)
- [ ] Look back at your Week 4 covariance-eigenvalue plot. In one sentence on [PCA](PCA.md): what were those eigenvectors?

## 2. First practice (~2 hrs)
- [ ] By hand: show that the singular values of A are the square roots of the eigenvalues of AᵀA.
- [ ] By hand: explain why the best rank-k approximation keeps the top k singular values.
- [ ] [MML](<https://mml-book.github.io/book/mml-book.pdf>) ch. 10 (PCA) worked examples: read one, then redo it without looking.

## 3. Lectures and textbook (~3 hrs)
- [ ] Strang 18.06, lecture 29 (SVD) → page
- [ ] [18.06 Problem Set 10](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/pages/assignments/) · [solutions](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/mit18_06s10_pset10_s10_sol/)
- [ ] MML ch. 4.5–4.6 and ch. 10. Compare its definitions with yours. → page
- [ ] [MML](<https://mml-book.github.io/book/mml-book.pdf>) ch. 4 exercises on SVD and matrix approximation, and the rest of the ch. 10 worked examples
- [ ] Optional: Strang 18.065 (Linear Algebra and Learning from Data), early lectures

## 4. Code (~1.5 hrs)
- [ ] Compress a grayscale image with truncated SVD at several ranks. Then run PCA on your embeddings and plot them in 2D. Save it in `Code/week05/`. → pages
- [ ] [Lesson with Claude 3: Reprojecting one survey onto another](Claude%20Lessons.md#lesson-3-reprojecting-one-survey-onto-another). Do the rotation-recovery exercise in [Orthogonal Procrustes](Orthogonal%20Procrustes.md) and save it in `Code/week05/`. → draft [Orthogonal Procrustes](Orthogonal%20Procrustes.md)
- [ ] *Optional side project:* [Computer Vision Project, Milestone 2](Computer%20Vision%20Project.md#milestone-2): look inside your yacht embeddings with PCA

## 5. Lock it in (~1.5 hrs)
- [ ] **Explain it back** with the [explain-back prompt](Claude%20Lessons.md#explain-it-back). Fix what you couldn't answer.
- [ ] **Finish your pages.** Own definition, worked example, links, `status: done`.
- [ ] **Checkpoint.** Answer from your pages, then out loud without them:
  - What are U, Σ, V each doing?
  - How is PCA just SVD on centered data?
- [ ] **Review.** Fill in the [Weekly Review](Weekly%20Review.md) template here. Write every problem-set miss in it.
