---
week: 8
status: not-started
---
# Week 08: Entropy, Cross-Entropy, KL

← [Week 07](Week%2007.md) | [00 Start Here](README.md) | [Week 09](Week%2009.md) →

> **By the end of this week:** three concept pages, written in your own words.
> [Entropy](Entropy.md) · [Cross-Entropy](Cross-Entropy.md) · [KL Divergence](KL%20Divergence.md)

**Work top to bottom.** Whenever a step says *→ page*, open that concept page and add to it before moving on.

## 1. Intuition (~2 hrs)
- [ ] Read Chris Olah, [Visual Information Theory](https://colah.github.io/posts/2015-09-Visual-Information/), up to and including "Calculating Entropy" → draft [Entropy](Entropy.md)
- [ ] Read the "Cross-Entropy" section (KL divergence is introduced inside it) → draft [Cross-Entropy](Cross-Entropy.md) and [KL Divergence](KL%20Divergence.md)

## 2. First practice (~2 hrs)
- [ ] By hand: compute the entropy of a fair die, a loaded die, and a coin.
- [ ] By hand: show that cross-entropy = entropy + KL. Why is KL never negative?
- [ ] [MacKay](<http://www.inference.org.uk/itprnn/book.pdf>) ch. 2 exercises. Many have worked solutions at the end of the chapter. Skip and mark anything you haven't met yet.

## 3. Textbook (~3 hrs)
- [ ] MacKay, *Information Theory, Inference, and Learning Algorithms*, ch. 2 → page. Then go back to the exercises you skipped.
- [ ] [MacKay](<http://www.inference.org.uk/itprnn/book.pdf>) ch. 4 exercises (the first ten) (source coding, entropy as compression)
- [ ] Optional: Cover & Thomas, *Elements of Information Theory*, ch. 2

## 4. Code (~1.5 hrs)
- [ ] Get next-token logits from GPT-2 (Hugging Face) for one sentence, softmax them, compute the entropy at each position and the cross-entropy loss. Confirm it matches the model's reported loss. Save it in `Code/week08/`. → [Cross-Entropy](Cross-Entropy.md)
- [ ] *Optional side project:* [Computer Vision Project, Milestone 4](Computer%20Vision%20Project.md#milestone-4): confidence, an "unknown yacht" answer, and reading the name

## 5. Lock it in (~1.5 hrs)
- [ ] **Explain it back** with the [explain-back prompt](Claude%20Lessons.md#explain-it-back). Fix what you couldn't answer.
- [ ] **Finish your pages.** Own definition, worked example, links, `status: done`.
- [ ] **Checkpoint.** Answer from your pages, then out loud without them:
  - Why does minimizing cross-entropy make a model match the data distribution?
  - Why isn't KL symmetric, and when does that matter?
- [ ] **Review.** Fill in the [Weekly Review](Weekly%20Review.md) template here. Write every problem-set miss in it.
