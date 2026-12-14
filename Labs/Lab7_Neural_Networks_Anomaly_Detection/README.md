# Lab 7: Finding Defective Products with Neural Networks

A short, plain-language overview of this project. No technical background is needed.

## The idea

Factories need to spot broken or flawed products before they ship. Doing this by eye is slow and tiring, so this project teaches computers to do it from photos.

We use a public collection of product photos called VisA, made by Amazon. Each photo shows an item, such as a candle, a bag of capsules, or a circuit board, and is labeled as either normal or defective. We focus on three of those products.

## What we tried

We tested three ideas, each building on the last.

1. **Learn from scratch.** We build a small image-recognition program, a convolutional neural network, and train it only on our photos. It starts knowing nothing and learns what a defect looks like by studying many examples.

2. **Borrow a head start.** We use a model called DINOv2 that has already learned to understand pictures from a huge image collection. It turns each photo into a set of numbers describing it, and a simple classifier then uses those numbers to decide whether the item is defective. The question is whether that head start beats learning from scratch.

3. **Face the unknown.** In a real factory, a new kind of defect can appear that the model has never seen. For the circuit boards, we hide one type of defect during training and then check whether the models can still flag it.

## How we judge the results

We don't just ask whether the model is right. In a factory, a false alarm wastes time, and a missed defect ships a bad product. So we look at three things:

- **Log-loss:** how trustworthy the model's confidence is.
- **AUC:** how well it ranks defective items above normal ones.
- **Recall at 1% false alarms:** if we allow only one false alarm for every hundred good items, what share of the defective items do we catch? This is the most factory-like measure.

Because there are only a few dozen defective photos for each product, we also show how much each result could change by chance.

## Where things stand

The notebook is finished and its code has been tested on small practice data. We have not yet run it on the real photos, which needs a graphics card (GPU), so there are no results to report yet. Once it runs, we will write up what we find in plain words.

## What's in this folder

- `Lab7_Neural_Networks_Anomaly_Detection.ipynb`: the notebook with all the code.
- `requirements.txt`: the software it needs.
- `README.md`: this overview.
