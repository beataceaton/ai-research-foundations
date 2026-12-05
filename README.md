# AI Research Foundations

**Goal:** be able to read, implement and extend representation research like the Platonic Representation Hypothesis.
**Pace:** about 10 hrs/week for 10 weeks (8 study + 2 problem sets). Each week is self-contained, so if a week runs long, let it.

## How to use this vault
You can read the notes on GitHub or download the repository and open the folder as a vault in Obsidian.

**The point of each week is the concept pages.** Every week names a few concept notes at the top. You leave the week having rewritten each one in your own words, with your own example. Those pages are what you keep, and they're what this site is made of.

1. Open the week and work its checklist **top to bottom**. Every week has the same five parts:
   1. **Intuition:** a visual source first (3Blue1Brown, Interactive Linear Algebra, Seeing Theory, Chris Olah), drafting your pages as you go.
   2. **First practice:** exercises and a problem set straight away, before the heavy sources. Skip and mark anything you haven't met yet.
   3. **Lectures and textbook:** Strang, MML, MacKay and the papers. They're written for people who've seen the ideas once, which by now you have. Use them to sharpen your pages, then finish the problems you skipped.
   4. **Code.**
   5. **Lock it in:** explain your pages back to Claude, finish them, answer the checkpoint, write the review.
2. Whenever a step says **→ page**, open that concept page and add to it before moving on. The seed definition is a crutch; delete it once you've replaced it.
3. Don't move on until your pages can answer the **Checkpoint** questions, and then you can answer them out loud without notes.
4. Close the week with the [Weekly Review](Weekly%20Review.md) template (every problem-set miss goes in it), then draft that week's post in `Posts/` with the [Substack Post](Substack%20Post.md) template.
5. When a **Lesson with Claude** step comes up, open [Claude Lessons](Claude%20Lessons.md) and paste that lesson's prompt into a new chat.
6. Set a concept note's `status` to `in-progress` or `done` as you go. Graph view will show you how the ideas connect.

## Schedule
| Week | Topic | Track |
|---|---|---|
| [Week 01](Week%2001.md) | Vectors and linear maps | Linear algebra |
| [Week 02](Week%2002.md) | Subspaces, basis, rank | Linear algebra |
| [Week 03](Week%2003.md) | Inner products, orthogonality, projections | Linear algebra |
| [Week 04](Week%2004.md) | Eigenvalues and symmetric matrices | Linear algebra |
| [Week 05](Week%2005.md) | SVD and PCA | Linear algebra |
| [Week 06](Week%2006.md) | Kernels and comparing representations (CKA) | Bridge |
| [Week 07](Week%2007.md) | Probability refresher | Information theory |
| [Week 08](Week%2008.md) | Entropy, cross-entropy, KL | Information theory |
| [Week 09](Week%2009.md) | Mutual information and contrastive learning | Information theory |
| [Week 10](Week%2010.md) | Capstone: read and reproduce PRH | Research |

## Map
```mermaid
graph LR
  A[Vectors & maps] --> B[Subspaces & rank]
  B --> C[Inner products & projection]
  C --> D[Eigen]
  D --> E[SVD & PCA]
  C --> F[Gram matrices & CKA]
  E --> F
  G[Probability] --> H[Entropy, CE, KL]
  H --> I[Mutual information & InfoNCE]
  F --> J[PRH capstone]
  I --> J
```

**Optional side project:** [Computer Vision Project](Computer%20Vision%20Project.md), a photo-to-yacht-name tool built in seven small milestones alongside the weeks. Each milestone uses what that week just taught.

See [Resources](Resources.md) for every book and lecture link, and [Claude Lessons](Claude%20Lessons.md) for the five intuition lessons that run alongside the course.
