---
subject: bridge
week: 6
status: not-started
---
# Invariance

> **Seed definition:** A similarity measure is invariant to a transformation if applying that transformation to one representation leaves the score unchanged. The set of transformations a measure ignores defines what it counts as "the same representation."

## In my words
<!-- Rewrite the definition yourself once you've studied it. Delete the seed when you can. -->

## Why it matters for AI research
Every comparison method is a choice about what to preserve and what to ignore, the same choice a chart projection makes. Linear [CKA](CKA.md) ignores rotations and uniform scaling but not arbitrary invertible linear maps. [Mutual Nearest Neighbors](Mutual%20Nearest%20Neighbors.md) ignores anything that keeps neighbor rankings intact. If you know a metric's invariances, you can judge a new metric yourself instead of trusting the paper.

## Worked example / code
<!-- Make a table: rows = raw distance, cosine similarity, linear CKA, mutual-kNN, Procrustes residual. Columns = rotation, uniform scaling, per-dimension scaling, translation, arbitrary invertible linear map. Predict each cell, then test it in numpy. Save it in Code/week06/. -->

## Related
- [CKA](CKA.md)
- [Gram Matrix](Gram%20Matrix.md)
- [Orthogonal Procrustes](Orthogonal%20Procrustes.md)
- [Platonic Representation Hypothesis](Platonic%20Representation%20Hypothesis.md)
- [Claude Lessons](Claude%20Lessons.md), Lesson 4
- Week: [Week 06](Week%2006.md)
