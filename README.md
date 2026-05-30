# MiniSAM

MiniSAM is a small educational project inspired by Meta's Segment Anything Model.

It is a from-scratch, simplified implementation of a click-prompted image segmentation engine.

The model trains on synthetic shape images and learns to segment the object selected by a user click.

## Core Idea

Each training sample contains:

* an RGB image with simple geometric shapes
* a click location inside one target shape
* a binary mask for the clicked object

The click is converted into an additional input channel, so the model receives both the image and the prompt.

## Mathematical Tools

MiniSAM introduces a few core ideas:

* binary masks
* click prompts as heatmaps
* pixel-wise classification
* convolutional neural networks
* encoder-decoder models such as U-Net
* segmentation losses such as Binary Cross Entropy and Dice Loss
* evaluation metrics such as Intersection over Union

Detailed notes and derivations are developed separately in the project notes.
