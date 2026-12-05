---
title: "From Seeing to Reporting: A Theory of Reliable Visual Set Generation in Vision-Language Models"
description: "On a controlled counting benchmark, Quotr’s reporting protocol reduced per-type counting error by up to 98.8% without extra model calls."
slug: from-seeing-to-reporting
date: "2026-11-02"
authors:
  - Quotr Research
tags:
  - vision-language-models
  - visual-counting
  - construction-takeoff
---

# From Seeing to Reporting: A Theory of Reliable Visual Set Generation in Vision-Language Models

*By Quotr Research · November 2, 2026*

## In brief

GPT-6.1 correctly listed 173 objects in a dense scene, then gave counts in the same response that added up to 188. Counting the records the model had already produced gave the correct total. The reporting step introduced an error even though the response contained the right information.

[From Seeing to Reporting (FSR)](https://arxiv.org/abs/2610.25503), co-authored by Quotr CTO Junzhe Shi and Head of AI Yuan Gan, studies how to preserve useful visual information as model responses become records, counts, and final answers. On 50 dense synthetic scenes, its one-call protocol reduced per-type counting error by **98.8% for Claude Sonnet 5.5** and **85.2% for GPT-6.1**. In a separate GUI-grounding benchmark, its multi-model workflow yielded **26.3% fewer missed targets** than three GPT-6.1 zooms with voting, at comparable evaluation cost.

## How the reporting protocol works

FSR treats the route from model response to final answer as a sequence of operations that can be analyzed, tested, and improved.

1. **Recover useful records.** Decode model responses into objects with task-defined classes and locations. Apply declared class mappings and coordinate conventions so software can process the records consistently.
2. **Construct the collection the task needs.** Associate observations and examine how confirmation, record selection, and coordinate averaging change the result.
3. **Compute answers from the selected records.** Calculate counts from the object list or select a click from a candidate set using a defined procedure.
4. **Use additional evidence deliberately.** Track whether a correct candidate was acquired, whether it survived construction, and whether it was selected. That identifies where extra views, models, or comparisons can contribute.

The study spans counting, object detection, document layout, screen parsing, and GUI grounding. It covers **67,364 model calls**, six vision-language models across four families, **1,746 evaluation images**, and **54,475 annotated targets**. The reporting chain and executable procedures appear in Sections 3–5 of the paper. The evaluation scope appears in Sections 1 and 6 and Table 6.

## Counting results on dense synthetic scenes

FSR requests an object list, decodes it into records, maps the task’s declared class aliases, and computes the count. Each row compares the same model on the same 50 dense synthetic scenes. Both methods use one call per image and the same model weights.

![Bar chart comparing count-first and FSR per-type counting errors for GPT-6.1 and Claude Sonnet 5.5 on 50 dense synthetic scenes.](../images/from-seeing-to-reporting/counting-error-reduction.png)

| Model | Count-first baseline error | FSR reporting and decoding error | Relative error reduction |
| --- | ---: | ---: | ---: |
| GPT-6.1 | 10.84 | 1.60 | 85.2% |
| Claude Sonnet 5.5 | 35.02 | 0.42 | 98.8% |

*Mean per-type count error on the controlled benchmark. Lower is better. [Paper, Table 8](https://arxiv.org/pdf/2610.25503#page=23).*

![A GPT-6.1 response lists 173 objects correctly but states counts that sum to 188. Counting the listed records returns 173.](../images/from-seeing-to-reporting/one-response-two-counts.png)

*One actual response from the dense synthetic counting experiment. Paper, Figure 3.*

## Fewer missed targets in GUI grounding

For a screenshot and an instruction, FSR combines candidate click points from GPT-6.1, Claude Sonnet 5.5, and Gemini 3.8 Flash. It scores candidates and compares alternatives when they form different clusters. On 600 ScreenSpot-Pro tasks, FSR selected 544 correct targets, a **90.67% success rate**.

![Bar chart of click miss rates across four workflows. FSR misses 9.33% of targets, compared with 12.67% for three GPT-6.1 zooms with voting.](../images/from-seeing-to-reporting/gui-grounding-miss-rate.png)

| Workflow | Misses out of 600 | Click miss rate | Evaluation cost per item |
| --- | ---: | ---: | ---: |
| GPT-6.1, one two-stage zoom, default setting | 82 | 13.67% | $0.0085 |
| Claude Sonnet 5.5, one two-stage zoom, default setting | 80 | 13.33% | $0.0066 |
| Gemini 3.8 Flash, one two-stage zoom, lowest setting | 88 | 14.67% | $0.0054 |
| GPT-6.1, three zooms with cluster voting | 76 | 12.67% | $0.0255 |
| GPT, Claude, and Gemini with cluster voting | 74 | 12.33% | $0.0205 |
| FSR, three models with scoring and comparison | 56 | 9.33% | $0.0273 |

*Costs are the study’s evaluation prices. [Paper, Table 13](https://arxiv.org/pdf/2610.25503#page=31).*

Compared with three GPT-6.1 zooms with voting, the change from 76 to 56 misses is a 26.3% relative reduction. Compared with voting over the same three models’ candidate points, adding candidate scoring and comparison cut misses from 74 to 56, a 24.3% relative reduction.

## What this means for construction estimating

A mechanical plan contains devices, routes, labels, and dimensions. An estimator needs equipment counts, measured quantities, labor requirements, and prices. FSR gives Quotr a research foundation for reconciling observations before they become quantity summaries and cost lines. The figures above measure synthetic counting and GUI grounding. The HVAC workspace below illustrates the product workflow.

![Quotr HVAC estimating workspace showing a marked mechanical drawing beside quantities, units, material and labor costs, and approval controls.](../images/from-seeing-to-reporting/hvac-review-workflow.png)

*Quotr’s HVAC workspace brings drawing annotations, quantities, material and labor estimates, and user approval into one view.*

| Selected line item | Quantity | Material estimate | Labor estimate | Total |
| --- | ---: | ---: | ---: | ---: |
| Air devices, grilles and diffusers | 68 EACH | $6,460.00 | $3,853.33 | $10,313.33 |
| Galvanized sheet-metal duct fittings and branches | 25 EACH | $3,500.00 | $2,125.00 | $5,625.00 |
| Galvanized sheet-metal duct runs and vertical risers | 187 LF | $7,854.00 | $39,737.50 | $47,591.50 |

The estimator can review equipment counts and measured lengths in their own units, with material and labor costs shown separately. The Approve and Reject controls give the user an explicit decision after reviewing the proposed scope. The same reporting approach can preserve a duct run’s system and size, a drywall area’s wall assembly, or a flooring quantity’s room and finish as observations become line items.

### Examples across trades

A record can keep an item’s identity, location, unit, and calculation inputs together. Those records can support quantity review, estimating, bid breakdowns, and purchasing requirements.

- **HVAC & sheet metal.** Keep equipment tags, air-device types, duct dimensions, measured routes, and insulation requirements connected to the relevant scope. Report equipment and fittings as counts, duct runs as lengths, and calculated surfaces in the appropriate units.
- **Electrical & low voltage.** Separate fixtures, receptacles, switches, data outlets, and equipment by type. Build totals from the item records while preserving standard, GFI, weatherproof, and other specification-driven distinctions.
- **Plumbing & piping.** Keep fixture identity, pipe system, material, diameter, and measured length together. Organize quantities by system and size, retaining the units and drawing references that explain the scope.
- **Fire protection.** Associate sprinkler heads, valves, and equipment with their types and zones. Connect measured piping to the specified sizes and organize the report by system.
- **Drywall & framing.** Attach wall type, length, height, openings, faces, and board layers to the wall record. Apply the corresponding construction rules to generate separate board, framing, insulation, and finish quantities.
- **Ceilings & insulation.** Organize ceiling areas and perimeter conditions by room and ceiling system. Keep insulation thickness, material type, and coverage connected to the relevant surface or assembly.
- **Flooring, tile & stone.** Preserve room boundaries and finish assignments as measured areas become coverage and purchasing quantities. Keep perimeter, base, transitions, waste, and packaging conversions explicit.
- **Concrete, foundations & rebar.** Connect element identity with dimensions, thicknesses, and reinforcement details. Calculate and report concrete volume, formwork area, and reinforcement quantities through their respective rules.
- **Roofing & waterproofing.** Keep roof surfaces, edges, flashings, penetrations, and drains as distinct scope records. Translate areas and lengths into material requirements using the specified system.
- **Painting & coatings.** Organize surfaces by room, substrate, and finish system. Retain opening deductions, coat counts, and coverage rates when measured areas become material quantities.
- **Masonry, brick & block.** Preserve wall and elevation dimensions, openings, and material types. Connect measured scope to unit sizes and construction details before grouping the material requirements.
- **Structural steel, doors & glazing.** For steel, connect member marks with section properties and lengths. For openings, connect door or window marks with dimensions, frames, glazing, and hardware schedules. Keep each component’s quantity and unit distinct.
- **Earthwork, sitework & utilities.** Carry zones, alignments, elevations, and section details into the quantity records. Keep excavation volumes, paving areas, curb lengths, and utility quantities organized by location and scope.
- **Demolition & renovation.** Keep retain, remove, and relocate status attached to the element. Organize quantities by material and area while maintaining the distinction between demolition and replacement scope.

## Evaluation details

| Model family | Models evaluated |
| --- | --- |
| GPT | GPT-5.6, GPT-6.1 |
| Claude | Claude Sonnet 5.5, Claude Opus 5.5 |
| Gemini | Gemini 3.8 Flash |
| Qwen | Qwen3-VL-235B Instruct |

The main experiments use GPT-6.1, Claude Sonnet 5.5, and Gemini 3.8 Flash. Additional models appear in the pilot, controlled-scene, and readout experiments. See Section 6 and Appendix C.

The released protocols and stored responses let researchers inspect the steps between candidate generation and the delivered answer.

## References

- [From Seeing to Reporting, arXiv:2610.25503](https://arxiv.org/abs/2610.25503)
- [Code, data, and reporting protocols](https://github.com/shijunzhe/vlm-set-reporting)
- [Why VLMs Miss Small Objects, and When Zooming In Is Safe](small-object-vision.md)
- [Original Quotr Research article](https://quotr.ai/research/from-seeing-to-reporting/)
