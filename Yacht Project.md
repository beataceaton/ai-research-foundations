---
type: project
status: not-started
---
# Side Project: Yacht Recogniser

← [00 Start Here](README.md)

**Goal:** a tool that takes a photo of a yacht and returns its name and details (builder, length, year, flag).

**This track is optional.** It runs alongside the course, about 2 hours per milestone. Each milestone shows up as an optional step in the week where you've just learned what it uses. If a week is already full, skip it and come back later; the milestones wait.

## How it works
Naming a specific yacht isn't a classification problem ("this is a ketch"). It's a **lookup**:
1. A pretrained vision model turns every photo into an embedding vector.
2. You keep a gallery: embeddings of photos of yachts you know, each tagged with its name.
3. A new photo is embedded the same way and matched to its nearest neighbours in the gallery, by cosine similarity.
4. The best match's name is used to look up its details in a table.

Face recognition and landmark search work the same way. The course gives you the math for each step; this track gives you the practice.

## Practical skills (alongside, any time)
The course is theory first. For the hands-on side, work through the first lessons of fast.ai, *Practical Deep Learning for Coders* (free): https://course.fast.ai/. Lessons 1–2 are enough to start Milestone 1; lesson 3 helps with the rest.

Tools you'll use: [open_clip](https://github.com/mlfoundations/open_clip) (CLIP models), [DINOv2](https://huggingface.co/docs/transformers/model_doc/dinov2) (a vision model trained without labels), [FAISS](https://github.com/facebookresearch/faiss) (fast nearest-neighbour search), [EasyOCR](https://github.com/JaidedAI/EasyOCR) (reading text in photos).

Save all code in `Code/yacht/`.

## Milestone 0
**Build the dataset** (any time before Week 3)
- [ ] Pick 30–50 yachts you can photograph or have photographed yourself. Aim for 4–6 photos each, from different angles, distances and light.
- [ ] One folder per yacht: `Code/yacht/data/<yacht-name>/`.
- [ ] Make `yachts.csv` with one row per yacht: name, builder, length, year, flag, and anything else you want the tool to return.
- [ ] Set aside one photo per yacht as the **test set**. Never use these to build the gallery.

Use photos you took, or ones you have permission to use. Photos from broker listings, yacht databases and photographers' sites are usually copyrighted.

## Milestone 1
**First matcher** (after [Week 03](Week%2003.md), uses [Cosine Similarity](Cosine%20Similarity.md))
- [ ] Embed every gallery photo with a pretrained CLIP model from open_clip.
- [ ] For each test photo, find the nearest gallery photos by cosine similarity and print the top 3 yacht names.
- [ ] Measure it: **top-1 accuracy** (right yacht first) and **top-5 accuracy** (right yacht in the top 5). Write both down; this is your baseline.
- [ ] Look at the misses. Is it confusing yachts of the same type? Same colour? Same marina background?

## Milestone 2
**Look inside the embeddings** (after [Week 05](Week%2005.md), uses [PCA](PCA.md))
- [ ] Run PCA on the gallery embeddings and plot them in 2D, coloured by yacht.
- [ ] Do photos of the same yacht cluster? Do sailboats and motor yachts separate? What else seems to drive the layout?
- [ ] Try centring the embeddings (subtract the mean) before matching. Does accuracy change?

## Milestone 3
**Compare models** (after [Week 06](Week%2006.md), uses [CKA](CKA.md))
- [ ] Embed the same photos with DINOv2. Measure top-1 and top-5 against your CLIP baseline.
- [ ] Compute your CKA between the two models' embeddings. Do they organise the yachts the same way?
- [ ] Move the gallery into a FAISS index. You won't need it at 50 yachts, but you will at 5,000.

## Milestone 4
**Confidence and reading the name** (after [Week 08](Week%2008.md), uses [Entropy](Entropy.md) and [Cross-Entropy](Cross-Entropy.md))
- [ ] Turn the top similarities into probabilities with a softmax. Pick a temperature that makes the probabilities honest on your test set.
- [ ] Add an **unknown yacht** answer: if the best match is too uncertain (low top probability, high entropy), say so instead of guessing. Test it with photos of yachts that aren't in the gallery.
- [ ] Run EasyOCR on each photo. When a name on the hull or stern is readable and matches a row in `yachts.csv`, trust it over the image match.

## Milestone 5
**Fine-tune on yachts** (after [Week 09](Week%2009.md), uses [InfoNCE](InfoNCE.md))
- [ ] Make positive pairs (two photos of the same yacht) and use the rest of the batch as negatives.
- [ ] Fine-tune the image model's last layers with your InfoNCE loss from Week 9. Keep the test set out of training.
- [ ] Compare top-1 and top-5 with Milestones 1 and 3. Did it help, or did it overfit to 50 yachts?

## Milestone 6
**Make it usable** (after [Week 10](Week%2010.md))
- [ ] A simple app (Gradio or Streamlit): upload a photo, see the top 3 matches with their details from `yachts.csv` and a confidence.
- [ ] Write it up as a Substack post: what worked, what didn't, your accuracy at each milestone.
- [ ] Stretch: if a photo has GPS and a timestamp, check which vessels AIS showed near that spot at that time, and use that to narrow the candidates before image matching.
