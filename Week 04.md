---
week: 4
status: not-started
---
# Week 04: Eigenvalues and Symmetric Matrices

← [Week 03](Week%2003.md) | [00 Start Here](README.md) | [Week 05](Week%2005.md) →

> **By the end of this week:** two concept pages, written in your own words.
> [Eigendecomposition](Eigendecomposition.md) · [Spectral Theorem](Spectral%20Theorem.md)

**Work top to bottom.** Whenever a step says *→ page*, open that concept page and add to it before moving on.

## 1. Intuition (~2 hrs)
- [ ] Watch 3Blue1Brown, [Change of basis](https://www.3blue1brown.com/lessons/change-of-basis) and [Eigenvectors and eigenvalues](https://www.3blue1brown.com/lessons/eigenvalues)
- [ ] Read Interactive Linear Algebra, [Eigenvalues and Eigenvectors](https://textbooks.math.gatech.edu/ila/eigenvectors.html) and [The Characteristic Polynomial](https://textbooks.math.gatech.edu/ila/characteristic-polynomial.html)
- [ ] Read [Diagonalization](https://textbooks.math.gatech.edu/ila/diagonalization.html) → draft [Eigendecomposition](Eigendecomposition.md)

## 2. First practice (~2 hrs)
- [ ] By hand: diagonalize a 2×2 symmetric matrix.
- [ ] By hand: find a matrix that can't be diagonalized. What goes wrong?
- [ ] [18.06 Problem Set 7](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/pages/assignments/) · [solutions](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/mit18_06s10_pset7_s10_soln/). Skip and mark anything you haven't met yet.

## 3. Lectures and textbook (~3.5 hrs)
- [ ] Strang 18.06, lectures 21 and 22 (eigenvalues, diagonalization) → page
- [ ] Strang 18.06, lecture 25 (symmetric matrices). This is the first source for the spectral theorem → draft [Spectral Theorem](Spectral%20Theorem.md). Look back at your 2×2 symmetric example from step 2: what was special about its eigenvectors?
- [ ] [18.06 Problem Set 8](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/pages/assignments/) · [solutions](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/mit18_06s10_pset8_s10_soln/), plus the Problem Set 7 questions you skipped
- [ ] MML ch. 4.1–4.4. Compare its definitions with yours. → page
- [ ] [MML](<https://mml-book.github.io/book/mml-book.pdf>) ch. 4 exercises on eigenvalues and diagonalization

## 4. Code (~1 hr)
- [ ] Compute the covariance matrix of your Week 3 embeddings and its eigenvalues. Plot them sorted. How many directions carry most of the variance? Save it in `Code/week04/`. → [Spectral Theorem](Spectral%20Theorem.md)

## 5. Lock it in (~2 hrs)
- [ ] **Explain it back** with the [explain-back prompt](Claude%20Lessons.md#explain-it-back). Fix what you couldn't answer.
- [ ] **Finish your pages.** Own definition, worked example, links, `status: done`.
- [ ] **Self-test:** [18.06 Exam 2](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/pages/exams/), timed, 1 hour.
- [ ] **Checkpoint.** Answer from your pages, then out loud without them:
  - What does an eigenvector of a covariance matrix represent?
  - Why are symmetric matrices the well-behaved case?
- [ ] **Review.** Fill in the [Weekly Review](Weekly%20Review.md) template here. Write every problem-set miss in it.
