---
title: "Quotr’s Own AI Model Outperforms Frontier Models on Engineering Drawings"
description: "On 150 deliberately challenging engineering drawings, Quotr’s model with safe tiling achieved 0.958 F1 for symbol recognition, compared with 0.671 for GPT-6.1 on whole sheets."
slug: engineering-drawing-symbol-recognition
date: "2026-11-19"
authors:
  - Junzhe Shi
  - Yuan Gan
  - Hanyang Liu
  - Jaron Erba
tags:
  - vision-language-models
  - engineering-drawings
  - construction-takeoff
---

# Quotr’s Own AI Model Outperforms Frontier Models on Engineering Drawings

*By Junzhe Shi, Yuan Gan, Hanyang Liu, and Jaron Erba · November 19, 2026*

## In brief

Quotr trained a specialized vision-language model to recognize the lights, outlets, sensors, and other small symbols that determine construction quantities. On **150 deliberately difficult engineering drawings**, Quotr’s model with safe tiling achieved **0.958 F1**, compared with **0.671** for GPT-6.1 processing whole sheets. That is a **43% relative improvement** on this symbol-recognition benchmark.

## Why engineering drawings challenge AI

Engineering drawings pack small symbols into dense linework. When a whole sheet is compressed into a model’s visual input, the details that distinguish a fixture from a lookalike can become difficult to recognize. Missing a symbol can undercount a quantity. Marking a lookalike can overcount it.

In this benchmark, a symbol search asks the model to locate every instance of a reference symbol on a drawing. F1 balances finding the right symbols with avoiding incorrect marks.

## How we trained the model

- **Train for construction symbols.** Quotr adapted an open-weight Qwen model using LoRA on 6,101 drawing views to help it distinguish the requested symbol from similar marks.
- **Preserve the visual detail.** Safe tiling gives the model overlapping close-up views so small symbols stay visible across the sheet.
- **Control training and deployment.** The training and inference workflow runs on NVIDIA GPUs, giving Quotr control over model adaptation, serving, and versioning.

The tiling method builds on [our research into why vision-language models miss small objects](small-object-vision.md).

## What the benchmarks show

| Comparison | Quotr model with safe tiling | GPT-6.1 |
| --- | ---: | ---: |
| 150 deliberately difficult drawings, GPT-6.1 on whole sheets | 0.958 F1 | 0.671 F1 |
| Separate 30-drawing comparison, both models using safe tiling | 0.958 F1 | 0.924 F1 |

The 150-drawing benchmark compares two complete workflows. The separate 30-drawing comparison uses the same tiling method for both models. Quotr also reports that symbol-recognition accuracy can reach **99.13%** on typical engineering drawings. That figure is a separate accuracy claim from the F1 comparisons above.

## What this means for construction takeoff

Training its own model gives Quotr control over the capabilities it improves, the model versions it deploys, and how drawing recognition fits into takeoff. Organizations can deploy the model on infrastructure they control, keeping sensitive drawings within their environment. Better symbol recognition supports quantities that construction teams can review, price, and use.

## Research poster

Quotr submitted this work as a poster to NVIDIA GTC 2027. Quotr is a member of the NVIDIA Inception program.

[![Quotr research poster showing model training, safe tiling, symbol-recognition benchmarks, and the NVIDIA GPU workflow.](../images/engineering-drawing-symbol-recognition/quotr-gtc-research-poster.jpg)](../images/engineering-drawing-symbol-recognition/quotr-gtc-research-poster.jpg)

*Select the poster to open the full-resolution image.*

## References

- [Why VLMs Miss Small Objects, and When Zooming In Is Safe](small-object-vision.md)
- [NVIDIA Inception](https://www.nvidia.com/en-us/startups/)
