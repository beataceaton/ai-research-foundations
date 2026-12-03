---
subject: linear-algebra
week: 3
status: not-started
---
# High-Dimensional Geometry

> **Seed definition:** In many dimensions, random vectors are almost always nearly orthogonal, and the distances between random points bunch up around a single value. Intuition built in 2D and 3D misleads you here.

## In my words
<!-- Rewrite the definition yourself once you've studied it. Delete the seed when you can. -->

## Why it matters for AI research
Embeddings live in hundreds or thousands of dimensions. This is why [Cosine Similarity](Cosine%20Similarity.md) carries signal at all: unrelated things sit near 90°, so any real alignment stands out. It's also why nearest-neighbor methods are fragile. Some points become "hubs" that turn up in almost everyone's neighbor list, which can inflate [Mutual Nearest Neighbors](Mutual%20Nearest%20Neighbors.md) alignment scores in PRH-style experiments.

## Worked example / code
<!-- Sample 1,000 pairs of random Gaussian vectors in d = 3, 30, 300, 3000. Plot a histogram of the angles between them for each d. Then plot the ratio (max distance − min distance) / min distance from one query point to 1,000 random points, as d grows. Save it in Code/week03/. -->

## Related
- [Inner Product](Inner%20Product.md)
- [Cosine Similarity](Cosine%20Similarity.md)
- [Mutual Nearest Neighbors](Mutual%20Nearest%20Neighbors.md)
- [Claude Lessons](Claude%20Lessons.md), Lesson 2
- Week: [Week 03](Week%2003.md)
