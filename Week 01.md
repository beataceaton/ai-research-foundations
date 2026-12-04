---
week: 1
status: not-started
---
# Week 01: Vectors and Linear Maps

← [00 Start Here](README.md) | [Week 02](Week%2002.md) →

> **By the end of this week:** three concept pages, written in your own words.
> [Vector Space](Vector%20Space.md) · [Linear Combination and Span](Linear%20Combination%20and%20Span.md) · [Linear Map](Linear%20Map.md)
>
> Everything below helps you write those pages. They're what you keep, and they're what this site is made of.

**Work top to bottom.** Each step builds on the one before it. Whenever a step says *→ page*, open that concept page and add to it before moving on. Rough is fine; you'll clean up at the end.

## 1. Intuition (~2 hrs)
- [x] Watch 3Blue1Brown, [Vectors](https://www.3blue1brown.com/lessons/vectors), [Linear combinations, span, and basis vectors](https://www.3blue1brown.com/lessons/span), [Linear transformations and matrices](https://www.3blue1brown.com/lessons/linear-transformations), [Matrix multiplication as composition](https://www.3blue1brown.com/lessons/matrix-multiplication)
- [ ] Read Interactive Linear Algebra, [Vectors](https://textbooks.math.gatech.edu/ila/vectors.html) → draft [Vector Space](Vector%20Space.md)
- [ ] Read [Vector Equations and Spans](https://textbooks.math.gatech.edu/ila/spans.html) → draft [Linear Combination and Span](Linear%20Combination%20and%20Span.md)
- [ ] Read [Matrix Transformations](https://textbooks.math.gatech.edu/ila/matrix-transformations.html) and [Linear Transformations](https://textbooks.math.gatech.edu/ila/linear-transformations.html) → draft [Linear Map](Linear%20Map.md)
- [ ] Read [Matrix Multiplication](https://textbooks.math.gatech.edu/ila/matrix-multiplication.html) → add "multiplying matrices = doing one map after another" to [Linear Map](Linear%20Map.md)

## 2. First practice (~2 hrs)
Do these now, before the lectures. Getting stuck here is useful: it tells you what to listen for.
- [ ] By hand: show that matrix multiplication is composition of linear maps, using two 2×2 examples.
- [ ] By hand: write a 3×3 matrix whose columns span only a plane. Why does it squash 3D space?
- [ ] [18.06 Problem Set 1](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/pages/assignments/) · [solutions](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/mit18_06s10_pset1_s10_soln/). Skip anything that uses a term you haven't met yet and mark it; you'll come back after the lectures. Write every miss in the Weekly Review.

## 3. Lectures and textbook (~3.5 hrs)
These are written for people who've seen the ideas once. You now have, so use them to sharpen your pages.
- [ ] Strang 18.06, lecture 1 (the geometry of linear equations) → add anything new to your pages
- [ ] Strang 18.06, lecture 3 (multiplication and inverse matrices)
- [ ] Go back to the Problem Set 1 questions you skipped.
- [ ] MML book, ch. 2.1–2.4. Skim for the formal definitions and compare them with yours. → page
- [ ] [MML](<https://mml-book.github.io/book/mml-book.pdf>) ch. 2 exercises, first half

## 4. Code (~1 hr)
- [ ] In numpy, apply a rotation matrix and a shear matrix to the unit square's corners and plot before/after. Save it in `Code/week01/`. Add the plot to [Linear Map](Linear%20Map.md) as its worked example.

## 5. Lock it in (~1.5 hrs)
- [ ] **Explain it back.** Paste your three pages into a new Claude chat with the [explain-back prompt](Claude%20Lessons.md#explain-it-back). Fix what you couldn't answer.
- [ ] **Finish your pages.** Replace each seed definition with your own, make sure each has a worked example and links to the pages it touches, and set `status: done`.
- [ ] **Checkpoint.** Answer from your pages, then out loud without them:
  - What does it mean for a map to be linear?
  - Why do the columns of a matrix tell you where the basis vectors land?
- [ ] **Review.** Fill in the [Weekly Review](Weekly%20Review.md) template here.

