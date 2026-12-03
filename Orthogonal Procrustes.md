---
subject: linear-algebra
week: 5
status: not-started
---
# Orthogonal Procrustes

> **Seed definition:** Given two matched sets of points X and Y (row i of each is the same item), find the rotation R that best maps X onto Y, i.e. minimize ‖XR − Y‖ over orthogonal R. Solution: take the SVD XᵀY = UΣVᵀ; then R = UVᵀ.

## In my words
<!-- Rewrite the definition yourself once you've studied it. Delete the seed when you can. -->

## Why it matters for AI research
This is the direct way to line up two embedding spaces: reproject one survey onto the other and measure the residual. [CKA](CKA.md) tells you whether two representations have the same shape. Procrustes tells you which rotation aligns them and how much a rotation can't explain. It's the baseline that embedding-translation work like Jha et al. (2025) has to beat.

## Worked example / code
<!-- Make random X (500×64). Build a random orthogonal R_true (QR of a Gaussian matrix). Set Y = X R_true + noise. Recover R with the SVD formula and check it against R_true. Then report the residual as noise increases. Save it in Code/week05/. -->

## Related
- [Singular Value Decomposition](Singular%20Value%20Decomposition.md)
- [Orthogonal Projection](Orthogonal%20Projection.md)
- [CKA](CKA.md)
- [Invariance](Invariance.md)
- [Claude Lessons](Claude%20Lessons.md), Lesson 3
- Week: [Week 05](Week%2005.md)
