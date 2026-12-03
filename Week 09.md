---
week: 9
status: not-started
---
# Week 09: Mutual Information and Contrastive Learning

← [Week 08](Week%2008.md) | [00 Start Here](README.md) | [Week 10](Week%2010.md) →

## Study (~5 hrs)
- [ ] MacKay ch. 8 (dependent random variables)
- [ ] van den Oord et al., 2018, *Representation Learning with Contrastive Predictive Coding* (introduces InfoNCE)
- [ ] Radford et al., 2021, the CLIP paper (sections 1–2)

## Concepts to write up (~1 hr)
- [ ] [Mutual Information](Mutual%20Information.md)
- [ ] [Data Processing Inequality](Data%20Processing%20Inequality.md)
- [ ] [InfoNCE](InfoNCE.md)

## Exercises (~1 hr)
- [ ] Compute I(X;Y) for a small 2×2 joint distribution table.
- [ ] Explain in words why a deeper layer can't know more about the input than an earlier one.

## Code (~1 hr)
- [ ] Implement the InfoNCE loss in numpy for a batch of paired vectors. Watch it drop as you make the pairs more aligned.
  Save it in `Code/week09/`.

## Problem set: grind (~2 hrs)
Work on paper first, then check the solutions. Write every miss in the Weekly Review.
- [ ] [MacKay](<http://www.inference.org.uk/itprnn/book.pdf>) ch. 8 exercises (joint entropy, conditional entropy, mutual information)
- [ ] [MacKay](<http://www.inference.org.uk/itprnn/book.pdf>) ch. 9 exercises (the first ten) (noisy channels)

## Checkpoint: answer without notes before moving on
- [ ] How does CLIP's loss relate to mutual information?
- [ ] What does the data processing inequality imply for representations?

## Review
Use the **Weekly Review** template here when the week is done.
