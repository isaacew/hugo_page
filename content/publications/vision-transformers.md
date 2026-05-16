---
title: "Vision Transformers with Adaptive Token Pruning"
date: 2023-08-20
draft: false

# Publication metadata
authors:
  - "Emily Watson"
  - "Isaac Weintraub"
  - "Michael Zhang"
year: 2023
journal: "International Conference on Computer Vision"
volume: "38"
issue: "1"
pages: "2345-2356"
doi: "10.1109/ICCV.2023.234567"

# Content
abstract: |
  Vision Transformers (ViT) achieve state-of-the-art results on image classification but suffer
  from high computational costs. We introduce an adaptive token pruning mechanism that dynamically
  removes redundant tokens during inference. Our method uses a learned gating mechanism to determine
  which tokens are essential for prediction. On ImageNet-21K and COCO, our approach reduces FLOPs
  by 35% with minimal accuracy degradation, substantially improving efficiency.

# Media
image: "/images/publications/vision-transformers.jpg"
pdf: "/pdfs/vision-transformers.pdf"

# Citation
bibtex: |
  @inproceedings{watson2023vision,
    title={Vision Transformers with Adaptive Token Pruning},
    author={Watson, Emily and Weintraub, Isaac and Zhang, Michael},
    booktitle={International Conference on Computer Vision},
    volume={38},
    number={1},
    pages={2345--2356},
    year={2023},
    doi={10.1109/ICCV.2023.234567}
  }

# Categorization
keywords:
  - "vision transformers"
  - "token pruning"
  - "computational efficiency"
  - "image classification"
categories:
  - "Computer Vision"
  - "Deep Learning"
tags:
  - "transformers"
  - "efficiency"

# Links
links:
  - name: "PDF"
    url: "/pdfs/vision-transformers.pdf"
    icon: "fa-file-pdf"
  - name: "DOI"
    url: "https://doi.org/10.1109/ICCV.2023.234567"
    icon: "fa-link"
  - name: "Code"
    url: "https://github.com/example/vision-transformers"
    icon: "fa-code"
---

## Introduction

Vision Transformers are powerful but computationally expensive for real-world deployment.

## Adaptive Token Pruning

We propose a learnable gating mechanism to identify and remove redundant visual tokens.

## Experimental Results

Our method achieves 35% reduction in FLOPs on ImageNet-21K with 0.5% accuracy drop.

## Conclusion

Adaptive token pruning enables efficient Vision Transformers for resource-constrained devices.
