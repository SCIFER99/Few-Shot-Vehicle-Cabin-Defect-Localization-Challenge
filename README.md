# Few-Shot-Vehicle-Cabin-Defect-Localization-Challenge
This challenge is all about detecting (Object Detection) damages in Vehicle seats from interior images. 

# Overview
In modern vehicle manufacturing and inspection pipelines, identifying interior damage quickly and accurately is important for quality control. Manual inspection can be time-consuming and inconsistent, motivating the development of automated computer vision systems that can detect damage directly from images.

In this challenge, participants must build a model that detects damage regions on vehicle seats from interior images captured by a fixed camera. Each image may either contain a damaged region or no damage at all. When damage exists, the goal is to predict the location of the defect using a bounding box. The dataset contains interior cabin images with annotations describing the position of seat damage.

The challenge is intentionally designed as a few-shot learning problem, where only a small number of labeled examples are available for training. Models must generalize well to unseen images in the test set and correctly distinguish between damaged and clean seats.
