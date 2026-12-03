---
week: 8
status: not-started
---
# Week 08: Entropy, Cross-Entropy, KL

← [Week 07](Week%2007.md) | [00 Start Here](README.md) | [Week 09](Week%2009.md) →

## Study (~5 hrs)
- [ ] Chris Olah, *Visual Information Theory* (colah.github.io)
- [ ] MacKay, *Information Theory, Inference, and Learning Algorithms* (free PDF), ch. 2
- [ ] Optional: Cover & Thomas, *Elements of Information Theory*, ch. 2

## Concepts to write up (~1 hr)
- [ ] [Entropy](Entropy.md)
- [ ] [Cross-Entropy](Cross-Entropy.md)
- [ ] [KL Divergence](KL%20Divergence.md)

## Exercises (~1 hr)
- [ ] Compute the entropy of a fair die, a loaded die, and a coin.
- [ ] Show that cross-entropy = entropy + KL. Why is KL never negative?

## Code (~1 hr)
- [ ] Get next-token logits from GPT-2 (Hugging Face) for one sentence, softmax them, compute the entropy at each position and the cross-entropy loss. Confirm it matches the model's reported loss.
  Save it in `Code/week08/`.

## Problem set: grind (~2 hrs)
Work on paper first, then check the solutions. Write every miss in the Weekly Review.
- [ ] [MacKay](<http://www.inference.org.uk/itprnn/book.pdf>) ch. 2 exercises. Many have worked solutions at the end of the chapter
- [ ] [MacKay](<http://www.inference.org.uk/itprnn/book.pdf>) ch. 4 exercises (the first ten) (source coding, entropy as compression)

## Checkpoint: answer without notes before moving on
- [ ] Why does minimizing cross-entropy make a model match the data distribution?
- [ ] Why isn't KL symmetric, and when does that matter?

## Review
Use the **Weekly Review** template here when the week is done.
