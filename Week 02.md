---
week: 2
status: not-started
---
# Week 02: Subspaces, Basis, Rank

← [Week 01](Week%2001.md) | [00 Start Here](README.md) | [Week 03](Week%2003.md) →

> **By the end of this week:** three concept pages, written in your own words.
> [Basis and Dimension](Basis%20and%20Dimension.md) · [Rank](Rank.md) · [Four Fundamental Subspaces](Four%20Fundamental%20Subspaces.md)

**Work top to bottom.** Whenever a step says *→ page*, open that concept page and add to it before moving on.

## 1. Intuition (~2 hrs)
- [ ] Watch 3Blue1Brown, [Inverse matrices, column space, and null space](https://www.3blue1brown.com/lessons/inverse-matrices). Rewatch [Linear combinations, span, and basis vectors](https://www.3blue1brown.com/lessons/span) if basis feels shaky.
- [ ] Read Interactive Linear Algebra, [Linear Independence](https://textbooks.math.gatech.edu/ila/linear-independence.html) and [Basis and Dimension](https://textbooks.math.gatech.edu/ila/dimension.html) → draft [Basis and Dimension](Basis%20and%20Dimension.md)
- [ ] Read [Subspaces](https://textbooks.math.gatech.edu/ila/subspaces.html) (column space and null space) → start [Four Fundamental Subspaces](Four%20Fundamental%20Subspaces.md) with the two you've met
- [ ] Read [The Rank Theorem](https://textbooks.math.gatech.edu/ila/rank-thm.html) → draft [Rank](Rank.md)

## 2. First practice (~2 hrs)
- [ ] By hand: find the null space of a 3×4 matrix by elimination.
- [ ] By hand: for a rank-2 4×3 matrix, give the dimension of all four subspaces. (You've met two of them; guess the other two and check after lecture 10.)
- [ ] [18.06 Problem Set 2](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/pages/assignments/) · [solutions](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/mit18_06s10_pset2_s10_soln/). Skip and mark anything you haven't met yet.

## 3. Lectures and textbook (~3.5 hrs)
- [ ] Strang 18.06, lectures 5 and 6 (spaces, column space and null space) → page
- [ ] [18.06 Problem Set 3](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/pages/assignments/) · [solutions](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/mit18_06s10_pset3_s10_soln/)
- [ ] Strang 18.06, lectures 9 and 10 (independence, basis, the four subspaces) → finish [Four Fundamental Subspaces](Four%20Fundamental%20Subspaces.md)
- [ ] [18.06 Problem Set 4](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/pages/assignments/) · [solutions](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/mit18_06s10_pset4_s10_soln/), plus the Problem Set 2 questions you skipped
- [ ] MML ch. 2.5–2.7. Compare its definitions with yours. → page
- [ ] [MML](<https://mml-book.github.io/book/mml-book.pdf>) ch. 2 remaining exercises

## 4. Code (~1 hr)
- [ ] Use `np.linalg.matrix_rank` on random matrices, then on X @ Xᵀ for a tall thin X. Explain the result. Save it in `Code/week02/`. → add it to [Rank](Rank.md)
- [ ] *Optional side project:* [Computer Vision Project, Milestone 0](Computer%20Vision%20Project.md#milestone-0): build the dataset. If you want the hands-on skills first, start fast.ai lessons 1–2 too.

## 5. Lock it in (~1.5 hrs)
- [ ] **Explain it back** with the [explain-back prompt](Claude%20Lessons.md#explain-it-back). Fix what you couldn't answer.
- [ ] **Finish your pages.** Own definition, worked example, links, `status: done`.
- [ ] **Checkpoint.** Answer from your pages, then out loud without them:
  - What does rank tell you about a layer's output?
  - What information does a matrix's null space destroy?
- [ ] **Review.** Fill in the [Weekly Review](Weekly%20Review.md) template here. Write every problem-set miss in it.
