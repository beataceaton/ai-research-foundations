---
week: 3
status: not-started
---
# Week 03: Inner Products, Orthogonality, Projections

← [Week 02](Week%2002.md) | [00 Start Here](README.md) | [Week 04](Week%2004.md) →

> **By the end of this week:** four concept pages, written in your own words.
> [Inner Product](Inner%20Product.md) · [Cosine Similarity](Cosine%20Similarity.md) · [Orthogonal Projection](Orthogonal%20Projection.md) · [High-Dimensional Geometry](High-Dimensional%20Geometry.md)

**Work top to bottom.** Whenever a step says *→ page*, open that concept page and add to it before moving on.

## 1. Intuition (~2.5 hrs)
- [ ] [Lesson with Claude 1: Similarity is an angle](Claude%20Lessons.md#lesson-1-similarity-is-an-angle) → draft [Cosine Similarity](Cosine%20Similarity.md)
- [ ] Watch 3Blue1Brown, [Dot products and duality](https://www.3blue1brown.com/lessons/dot-products)
- [ ] Read Interactive Linear Algebra, [Dot Products and Orthogonality](https://textbooks.math.gatech.edu/ila/dot-product.html) → draft [Inner Product](Inner%20Product.md)
- [ ] Read [Orthogonal Complements](https://textbooks.math.gatech.edu/ila/orthogonal-complements.html) and [Orthogonal Projection](https://textbooks.math.gatech.edu/ila/projections.html) → draft [Orthogonal Projection](Orthogonal%20Projection.md)

## 2. First practice (~2 hrs)
- [ ] By hand: derive the projection matrix P = A(AᵀA)⁻¹Aᵀ.
- [ ] [18.06 Problem Set 5](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/pages/assignments/) · [solutions](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/mit18_06s10_pset5_s10_soln/). Skip and mark anything you haven't met yet.

## 3. Lectures and textbook (~3.5 hrs)
- [ ] Read [Orthogonal Sets](https://textbooks.math.gatech.edu/ila/orthogonal-sets.html) (Gram–Schmidt) and [The Method of Least Squares](https://textbooks.math.gatech.edu/ila/least-squares.html)
- [ ] Strang 18.06, lectures 14–17 → page
- [ ] By hand: run Gram–Schmidt on three vectors in R³.
- [ ] [18.06 Problem Set 6](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/pages/assignments/) · [solutions](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/mit18_06s10_pset6_s10_soln/), plus the Problem Set 5 questions you skipped
- [ ] MML ch. 3. Compare its definitions with yours. → page
- [ ] [MML](<https://mml-book.github.io/book/mml-book.pdf>) ch. 3 exercises

## 4. Code (~1.5 hrs)
- [ ] Take 20 sentence embeddings from any small open model (e.g. `sentence-transformers/all-MiniLM-L6-v2`), compute the cosine similarity matrix, and plot it as a heatmap. Save it in `Code/week03/`. → [Cosine Similarity](Cosine%20Similarity.md)
- [ ] [Lesson with Claude 2: High dimensions are strange](Claude%20Lessons.md#lesson-2-high-dimensions-are-strange). Do the angle-histogram experiment in [High-Dimensional Geometry](High-Dimensional%20Geometry.md) and save it in `Code/week03/`. → draft [High-Dimensional Geometry](High-Dimensional%20Geometry.md)
- [ ] *Optional side project:* [Computer Vision Project, Milestone 1](Computer%20Vision%20Project.md#milestone-1): first matcher with CLIP and cosine similarity

## 5. Lock it in (~2 hrs)
- [ ] **Explain it back** with the [explain-back prompt](Claude%20Lessons.md#explain-it-back). Fix what you couldn't answer.
- [ ] **Finish your pages.** Own definition, worked example, links, `status: done`.
- [ ] **Self-test:** [18.06 Exam 1](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/pages/exams/), timed, 1 hour, then grade with the solutions.
- [ ] **Checkpoint.** Answer from your pages, then out loud without them:
  - Why is cosine similarity preferred over raw dot product for embeddings?
  - What is least squares, geometrically?
- [ ] **Review.** Fill in the [Weekly Review](Weekly%20Review.md) template here. Write every problem-set miss in it.
