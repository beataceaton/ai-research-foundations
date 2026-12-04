---
type: system
---
# Claude Lessons

← [00 Start Here](README.md)

Five lessons that run alongside the course. The course builds the machinery; these build the geometric intuition underneath it, using navigation and chart projections as the bridge: **comparing two models is a reprojection problem.**

## How it works
1. Each lesson appears as a step in a week's checklist, at the point where it's due.
2. When you hit it, copy the prompt below into a new Claude chat. Each prompt stands on its own, so the chat doesn't need any history.
3. Every lesson ends with one check question and one small exercise. Write your answer into the linked concept note's **In my words** section.
4. Tick the lesson off here. Fold anything that surprised you into that week's Weekly Review and Substack draft.

Lessons are tied to progress, not dates. If a week runs long, the lesson waits.

## Schedule
| # | Lesson | When | Concept note |
|---|---|---|---|
| 1 | Similarity is an angle | Start of [Week 03](Week%2003.md) | [Cosine Similarity](Cosine%20Similarity.md) |
| 2 | High dimensions are strange | End of [Week 03](Week%2003.md), after the code | [High-Dimensional Geometry](High-Dimensional%20Geometry.md) |
| 3 | Reprojecting one survey onto another | End of [Week 05](Week%2005.md), after SVD | [Orthogonal Procrustes](Orthogonal%20Procrustes.md) |
| 4 | What counts as "the same" | Start of [Week 06](Week%2006.md), before the CKA paper | [Invariance](Invariance.md) |
| 5 | Capstone debrief | End of [Week 10](Week%2010.md), after your results | [Platonic Representation Hypothesis](Platonic%20Representation%20Hypothesis.md) |

## Progress
- [ ] Lesson 1
- [ ] Lesson 2
- [ ] Lesson 3
- [ ] Lesson 4
- [ ] Lesson 5

---

## Explain it back
Every week ends with this. Paste it into a new chat with your concept pages' **In my words** sections.
```
I'm learning this material for the first time. Below are my own definitions of a few concepts. Don't rewrite them. Ask me one question at a time that tests whether I really understand each one, starting easy. If I get something wrong, give me a small concrete example and let me try again. At the end, tell me the one thing in each definition I should fix.

[paste your "In my words" sections]
```

## Prompts

### Lesson 1: Similarity is an angle
```
Claude Lesson 1 of 5. I'm teaching myself the math for AI representation research (goal: the Platonic Representation Hypothesis), from an Obsidian vault called "AI Research" in my Documents folder. I've finished Weeks 1–2 (vectors, linear maps, subspaces, rank) and I'm starting Week 3 (inner products, projections).

Teach me why "how similar are these two things" is a question about angles, not distances. I'm a professional mariner and a former GIS tech, so start from navigation, bearings, and chart projections before any formulas, then connect to the dot product and cosine similarity.

Teach Socratically: ask me questions, make me predict before you tell me, and correct me flatly when I'm wrong. Keep each turn short. End with one check question I must answer in my own words, and one small numpy exercise.

If you can reach my vault, read "Claude Lessons.md" and "Concepts/Cosine Similarity.md" first.
```

### Lesson 2: High dimensions are strange
```
Claude Lesson 2 of 5. I'm teaching myself the math for AI representation research (goal: the Platonic Representation Hypothesis), from an Obsidian vault called "AI Research" in my Documents folder. I've just finished Week 3: inner products, cosine similarity, projections, and a cosine-similarity heatmap of sentence embeddings.

Teach me how high-dimensional space differs from 2D and 3D: why random vectors are nearly orthogonal, why distances concentrate, what hubness is, and what all this means for cosine similarity and nearest-neighbor methods on embeddings. Make me predict the results before showing them.

Teach Socratically, keep turns short, and correct me flatly. End with one check question in my own words, and walk me through the experiment in "Concepts/High-Dimensional Geometry.md": angle histograms for d = 3, 30, 300, 3000.

If you can reach my vault, read "Claude Lessons.md" and "Concepts/High-Dimensional Geometry.md" first.
```

### Lesson 3: Reprojecting one survey onto another
```
Claude Lesson 3 of 5. I'm teaching myself the math for AI representation research (goal: the Platonic Representation Hypothesis), from an Obsidian vault called "AI Research" in my Documents folder. I've just finished Week 5: SVD and PCA.

Teach me the orthogonal Procrustes problem: finding the best rotation to map one set of embeddings onto another. Frame it the way a GIS tech would think about reprojecting one survey onto another and reading the residual. Then derive why the SVD of XᵀY gives the answer. I want to understand the derivation, not just the formula.

Teach Socratically, keep turns short, and correct me flatly. End with one check question in my own words, and the exercise in "Concepts/Orthogonal Procrustes.md": recover a known rotation from noisy data.

If you can reach my vault, read "Claude Lessons.md" and "Concepts/Orthogonal Procrustes.md" first.
```

### Lesson 4: What counts as "the same"
```
Claude Lesson 4 of 5. I'm teaching myself the math for AI representation research (goal: the Platonic Representation Hypothesis), from an Obsidian vault called "AI Research" in my Documents folder. I've finished linear algebra through SVD, PCA, and orthogonal Procrustes, and I'm about to read the CKA paper (Kornblith et al., 2019) in Week 6.

Teach me invariance as the organizing idea behind every representation-similarity measure: the set of transformations a metric ignores defines what it calls "the same representation," just as a chart projection chooses what to preserve. Before I read the paper, make me predict which transformations CKA should and shouldn't be invariant to, and why.

Teach Socratically, keep turns short, and correct me flatly. End with one check question in my own words, and have me fill in the prediction table in "Concepts/Invariance.md" before testing it in numpy.

If you can reach my vault, read "Claude Lessons.md" and "Concepts/Invariance.md" first.
```

### Lesson 5: Capstone debrief
```
Claude Lesson 5 of 5. I've just finished a 10-week self-study course from my Obsidian vault "AI Research" (Documents folder), ending with a reproduction of the Platonic Representation Hypothesis: mutual-kNN and CKA alignment between a vision model and language models of different sizes, on about 500 image–caption pairs.

Debrief me like a skeptical advisor. Have me state exactly what PRH claims is converging. Then go through my result: what each metric's invariances let it see and miss, whether hubness or dimensionality could be inflating my mutual-kNN scores, and what a Procrustes residual would add. Push on my three objections to the hypothesis. End by helping me pick one small, original follow-up experiment I could actually run.

Be direct and correct me flatly. If you can reach my vault, read "Claude Lessons.md", "Week 10.md", "Platonic Representation Hypothesis.md", and my files in "Code/week10/" first.
```
