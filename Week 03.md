---
week: 3
status: not-started
---
# Week 03: Inner Products, Orthogonality, Projections

← [Week 02](Week%2002.md) | [00 Start Here](README.md) | [Week 04](Week%2004.md) →

## Study (~5 hrs)
- [ ] Strang 18.06, lectures 14–17
- [ ] 3Blue1Brown ch. 9 (dot products and duality)
- [ ] MML ch. 3

## Concepts to write up (~1 hr)
- [ ] [Inner Product](Inner%20Product.md)
- [ ] [Cosine Similarity](Cosine%20Similarity.md)
- [ ] [Orthogonal Projection](Orthogonal%20Projection.md)
- [ ] [High-Dimensional Geometry](High-Dimensional%20Geometry.md) *(added for Claude Lessons)*

## Exercises (~1 hr)
- [ ] Derive the projection matrix P = A(AᵀA)⁻¹Aᵀ.
- [ ] Run Gram–Schmidt by hand on three vectors in R³.

## Code (~1 hr)
- [ ] Take 20 sentence embeddings from any small open model (e.g. `sentence-transformers/all-MiniLM-L6-v2`), compute the cosine similarity matrix, and plot it as a heatmap.
  Save it in `Code/week03/`.

## Problem set: grind (~2 hrs)
Work on paper first, then check the solutions. Write every miss in the Weekly Review.
- [ ] [18.06 Problem Set 5](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/pages/assignments/) · [solutions](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/mit18_06s10_pset5_s10_soln/)
- [ ] [18.06 Problem Set 6](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/pages/assignments/) · [solutions](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/mit18_06s10_pset6_s10_soln/)
- [ ] [MML](<https://mml-book.github.io/book/mml-book.pdf>) ch. 3 exercises
- [ ] Self-test: [18.06 Exam 1](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/pages/exams/), timed, 1 hour, then grade with the solutions

## Lesson with Claude
- [ ] **Before you start the week:** [Lesson 1: Similarity is an angle](Claude%20Lessons.md#lesson-1-similarity-is-an-angle)
- [ ] **After the code:** [Lesson 2: High dimensions are strange](Claude%20Lessons.md#lesson-2-high-dimensions-are-strange). Do the angle-histogram experiment in [High-Dimensional Geometry](High-Dimensional%20Geometry.md) and save it in `Code/week03/`.

## Checkpoint: answer without notes before moving on
- [ ] Why is cosine similarity preferred over raw dot product for embeddings?
- [ ] What is least squares, geometrically?

## Review
Use the **Weekly Review** template here when the week is done.
