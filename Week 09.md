---
week: 9
status: not-started
---
# Week 09: Mutual Information and Contrastive Learning

← [Week 08](Week%2008.md) | [00 Start Here](README.md) | [Week 10](Week%2010.md) →

> **By the end of this week:** three concept pages, written in your own words.
> [Mutual Information](Mutual%20Information.md) · [Data Processing Inequality](Data%20Processing%20Inequality.md) · [InfoNCE](InfoNCE.md)

**Work top to bottom.** Whenever a step says *→ page*, open that concept page and add to it before moving on.

## 1. Intuition (~2 hrs)
- [ ] Reread the end of Chris Olah, [Visual Information Theory](https://colah.github.io/posts/2015-09-Visual-Information/): "Entropy and Multiple Variables" and "Mutual Information" → draft [Mutual Information](Mutual%20Information.md)
- [ ] Read Lilian Weng, [Contrastive Representation Learning](https://lilianweng.github.io/posts/2021-05-31-contrastive/), from the start through the "InfoNCE" section (Contrastive Loss → NCE → InfoNCE) → draft [InfoNCE](InfoNCE.md)

## 2. First practice (~2 hrs)
- [ ] By hand: compute I(X;Y) for a small 2×2 joint distribution table.
- [ ] In words: explain why a deeper layer can't know more about the input than an earlier one. → draft [Data Processing Inequality](Data%20Processing%20Inequality.md)
- [ ] [MacKay](<http://www.inference.org.uk/itprnn/book.pdf>) ch. 8 exercises (joint entropy, conditional entropy, mutual information). Skip and mark anything you haven't met yet.

## 3. Textbook and papers (~3 hrs)
- [ ] MacKay ch. 8 (dependent random variables) → page. Then go back to the exercises you skipped.
- [ ] van den Oord et al., 2018, *Representation Learning with Contrastive Predictive Coding* (introduces InfoNCE) → [InfoNCE](InfoNCE.md)
- [ ] Radford et al., 2021, the CLIP paper (sections 1–2)
- [ ] [MacKay](<http://www.inference.org.uk/itprnn/book.pdf>) ch. 9 exercises (the first ten) (noisy channels)

## 4. Code (~1 hr)
- [ ] Implement the InfoNCE loss in numpy for a batch of paired vectors. Watch it drop as you make the pairs more aligned. Save it in `Code/week09/`. → [InfoNCE](InfoNCE.md)
- [ ] *Optional side project:* [Computer Vision Project, Milestone 5](Computer%20Vision%20Project.md#milestone-5): fine-tune on yachts with your InfoNCE loss

## 5. Lock it in (~1.5 hrs)
- [ ] **Explain it back** with the [explain-back prompt](Claude%20Lessons.md#explain-it-back). Fix what you couldn't answer.
- [ ] **Finish your pages.** Own definition, worked example, links, `status: done`.
- [ ] **Checkpoint.** Answer from your pages, then out loud without them:
  - How does CLIP's loss relate to mutual information?
  - What does the data processing inequality imply for representations?
- [ ] **Review.** Fill in the [Weekly Review](Weekly%20Review.md) template here. Write every problem-set miss in it.
