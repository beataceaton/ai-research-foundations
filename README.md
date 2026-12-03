# AI Research Foundations

**Goal:** be able to read, implement and extend representation research like the Platonic Representation Hypothesis.
**Pace:** about 10 hrs/week for 10 weeks (8 study + 2 problem sets). Each week is self-contained, so if a week runs long, let it.

## How to use this vault
You can read the notes on GitHub or download the repository and open the folder as a vault in Obsidian.

1. Open the week. Work through **Study → Concepts → Exercises → Code → Problem set**.
2. For each concept note, write the **In my words** section yourself. The seed definition is a crutch; delete it once you've replaced it.
3. Don't move on until you can answer the **Checkpoint** questions out loud without notes.
4. Close the week with the [Weekly Review](Weekly%20Review.md) template, then draft that week's post in `Posts/` with the [Substack Post](Substack%20Post.md) template.
5. When a week's **Lesson with Claude** section comes up, open [Claude Lessons](Claude%20Lessons.md) and paste that lesson's prompt into a new chat.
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

See [Resources](Resources.md) for every book and lecture link, and [Claude Lessons](Claude%20Lessons.md) for the five intuition lessons that run alongside the course.
