---
title: "AI Material Price Forecasting: A Clearer View of the Costs Ahead"
description: "Quotr’s ASCE-published study describes a dataset spanning 22 CSI divisions and reports 1.60% median forecast error for the evaluated Division 06 categories."
slug: material-price-forecasting
date: "2026-11-04"
authors:
  - Quotr AI
tags:
  - price-forecasting
  - construction-costs
  - procurement
---

# AI Material Price Forecasting: A Clearer View of the Costs Ahead

*By Quotr AI · November 4, 2026*

## In brief

What will your materials cost when it is time to buy? Quotr’s published research brings construction cost histories and market signals together to forecast detailed material-category price indexes.

The underlying dataset spans **22 CSI divisions**, **455 material sections**, and **11,185 material-bearing cost items**. For the tested categories in **Division 06, Wood, Plastics, and Composites**, a fine-tuned LSTM achieved **1.60% median MAPE** (mean absolute percentage error). The study was co-authored with UC Berkeley Distinguished Professor Iris D. Tommelein and published in ASCE’s *Journal of Construction Engineering and Management*.

## Why material-specific forecasts matter

Concrete, lumber, metals, and plastics follow different price trajectories. A detailed estimate can use material-specific forecasts to identify which categories need a closer look when a bid, budget, or purchase depends on future prices.

![Historical producer-price-index trends for concrete, plastics and rubber, lumber, general commodities, and metal from 2007 to 2025.](../images/material-price-forecasting/historical-producer-price-trends.webp)

*Historical market context, 2007–2025. Published Figure 4, p. 6.*

## How the study forecasts prices

The study organizes forecasts at the six-digit CSI section level. It combines material-price history with producer-price series and macroeconomic indicators. Its underlying data spans categories from concrete and metals to electrical, HVAC, plumbing, and finishes. The paper’s Data Description on pp. 4–5 gives the full dataset scope.

![Heatmap of correlations between quarterly log price changes across 22 CSI construction divisions.](../images/material-price-forecasting/division-price-correlations.webp)

*Each row and column is a CSI construction division. Colors show correlations between historical quarter-over-quarter log price changes. Published Figure 7, p. 8.*

![Mean absolute SHAP feature contributions for the forecast for CSI Section 060523.](../images/material-price-forecasting/csi-060523-feature-contributions.webp)

*Feature contributions for one forecast example, CSI Section 060523. Published Figure 15, p. 19.*

## What the evaluation found

For an individual material section, MAPE is the average absolute forecast error as a percentage of the observed price-index value. Table 2 reports a **median MAPE of 1.60%**, **mean MAPE of 2.36%**, and **median R² of 0.96** for the fine-tuned LSTM across the evaluated Division 06 categories.

| Forecasting approach | Specification | Median MAPE |
| --- | --- | ---: |
| LSTM | Fine-tuned | 1.60% |
| Vanilla Transformer | Fine-tuned | 6.29% |
| ARIMA | Fine-tuned | 6.50% |
| Chronos-Bolt | Fine-tuned with a regressor | 22.81% |
| VECM | Fine-tuned | 25.48% |

*Evaluation of CSI Division 06, Wood, Plastics, and Composites. Published Table 2, p. 13. The dataset’s wider coverage provides market context for this evaluation.*

![Category-level RMSE and R² results across Division 06, with mean and median reference lines.](../images/material-price-forecasting/division-06-model-performance.webp)

*Performance across the evaluated Division 06 categories. Published Figure 12, p. 16.*

### Four published forecast examples

The published examples report MAPE from 1.32% to 2.33%. The forecasts cover successive evaluation periods from Q1 2023 to Q2 2025. The model makes a prediction, receives the next observation, and updates before the next forecast.

| Published panel | CSI section | LSTM MAPE | R² |
| --- | --- | ---: | ---: |
| Figure 11(a) | 060523 | 2.33% | 0.93 |
| Figure 11(b) | 061623 | 1.88% | 0.93 |
| Figure 11(c) | 062213 | 1.32% | 0.99 |
| Figure 11(d) | 064316 | 1.41% | 0.93 |

![Four published example errors for CSI sections 060523, 061623, 062213, and 064316.](../images/material-price-forecasting/four-example-forecast-errors.webp)

*Summary chart redrawn from the four MAPE values printed in Figure 11, p. 15.*

![Observed price index and forecasts for CSI Section 060523, with the forecast boundary marked.](../images/material-price-forecasting/forecast-csi-060523.webp)

*Figure 11(a). LSTM MAPE 2.33%, R² 0.93.*

![Observed price index and forecasts for CSI Section 061623, with the forecast boundary marked.](../images/material-price-forecasting/forecast-csi-061623.webp)

*Figure 11(b). LSTM MAPE 1.88%, R² 0.93.*

![Observed price index and forecasts for CSI Section 062213, with the forecast boundary marked.](../images/material-price-forecasting/forecast-csi-062213.webp)

*Figure 11(c). LSTM MAPE 1.32%, R² 0.99.*

![Observed price index and forecasts for CSI Section 064316, with the forecast boundary marked.](../images/material-price-forecasting/forecast-csi-064316.webp)

*Figure 11(d). LSTM MAPE 1.41%, R² 0.93.*

*The four panels retain the original curves, axes, legends, and forecast boundaries. [Open the complete published Figure 11](../images/material-price-forecasting/published-figure-11.png).*

## What this means for bidding, budgeting, and procurement

- **Bidding.** Bring material-price expectations into unit-cost reviews and escalation allowances. Focus on packages exposed to price changes before the planned purchase.
- **Budgeting.** Use material-cost scenarios to review hard-cost assumptions, project timing, and development pro formas before a budget commitment.
- **Procurement.** Use forecasts alongside supplier quotes, lead times, and the construction schedule to prioritize repricing, supplier discussions, and price-lock decisions.

Quotr’s research direction connects the quantities in an estimate with the market conditions relevant to those materials. That gives project teams a way to consider what to buy, how much, and when. The paper discusses these uses in *Practical Applications*, p. 1.

## About the study

The paper identifies the work as part of Quotr AI’s internal R&D. The co-authors include UC Berkeley’s Iris Denise Tommelein and Quotr’s Hanyang Liu, Junzhe Shi, Boge Lyu, and Karthik Yeluripati. Tommelein’s research spans construction production systems, materials and supply-chain management, Lean Construction, and AI. She is a member of the National Academy of Construction and received ASCE’s 2024 Construction Management Award. Her contributions to this study include conceptualization, investigation, supervision, visualization, and manuscript review.

![Title and complete author list from the first page of the published ASCE paper.](../images/material-price-forecasting/paper-title-and-authors.png)

*Title and author excerpt from the published paper, p. 1.*

## References

- Boge Lyu, Qianye Yin, Iris Denise Tommelein, Hanyang Liu, Karnamohit Ranka, Karthik Yeluripati, and Junzhe Shi. *Granular Framework for Construction Material Price Forecasting: Econometric and Machine-Learning Approaches*. *Journal of Construction Engineering and Management*, 153(1), 04026242 (2027). Published online November 2, 2026. [DOI 10.1061/JCEMD4.COENG-18794](https://doi.org/10.1061/JCEMD4.COENG-18794).
- [Iris D. Tommelein’s UC Berkeley profile](https://ce.berkeley.edu/people/faculty/tommelein)
- [Original Quotr Research article](https://quotr.ai/research/material-price-forecasting/)

Figures and the title excerpt are reproduced or adapted from Lyu et al. under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The four Figure 11 panels were cropped from the original, and the forecast-error chart was redrawn from the printed values.
