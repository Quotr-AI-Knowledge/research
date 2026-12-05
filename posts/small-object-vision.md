---
title: "Why VLMs Miss Small Objects, and When Zooming In Is Safe"
description: "A study of 12 vision-language models shows how planning overlapping views can improve small-object recall on construction drawings and floor-plan mosaics."
slug: small-object-vision
date: "2026-10-30"
authors:
  - Quotr Research
tags:
  - vision-language-models
  - small-object-recognition
  - construction-takeoff
---

# Why VLMs Miss Small Objects, and When Zooming In Is Safe

*By Quotr Research · October 30, 2026*

## In brief

A small symbol can be clearly visible on a construction drawing and still occupy too few visual tokens for a vision-language model (VLM) to recognize it. Research co-authored by Quotr CTO Junzhe Shi and Head of AI Yuan Gan studies how to split large images into overlapping views that preserve the detail the model needs.

On **34 construction-drawing test images**, theory-guided decomposition increased Gemini 3.8’s mean recall from **62% to 90%**. In a separate test on **60 floor-plan mosaics**, Qwen3-VL achieved **126% higher relative recall** than it did on whole-image input.

## Why small objects disappear

Two factors shape what a VLM can find. **Object scale**, written as *S*, measures how many visual tokens span an object’s side after image processing. **Content per call**, written as *L*, describes how much the model must search and report in a single call. High-resolution inputs, image tiling, and crop-and-zoom agents change those factors in different ways.

![A small construction symbol at whole-image scale, with its target box and visual-token grid.](../images/small-object-vision/whole-image-symbol.png)

*Paper, Figure 1(a). The target’s whole-image scale is S = 0.40.*

![A construction drawing split into 20 overlapping views. Blue lines mark view boundaries, red outlines one view, and orange points mark annotated targets.](../images/small-object-vision/overlapping-views.png)

*Paper, Figure 1(d). The planned views show the drawing at S = 1.5.*

## When is zooming in safe?

Under the paper’s tested monotonicity conditions, a recall-preserving design keeps each target at least as large in the model’s visual representation as it would be in the whole-image input. It also provides target-sized overlap between neighboring views. The paper connects that design to a minimum token cost and gives a rule with an explicit cost bound. The released planning tool calculates the views and token requirements before the first model call.

## What the benchmarks show

The study ran approximately **187,000 model requests** across **12 VLMs**, **3,398 evaluation images**, and approximately **199,000 annotated object instances**. The evaluation spans construction drawings, floor plans, natural images, and controlled synthetic scenes.

### Construction drawings

Recall measures the share of target objects found. Each row compares the same model on the same 34 construction-drawing test images, first with whole-image input and then with theory-guided decomposition.

![Bar chart comparing mean recall for five vision-language models on 34 construction drawings with and without theory-guided decomposition.](../images/small-object-vision/construction-drawing-recall.png)

| Model | Whole-image recall | Recall with decomposition |
| --- | ---: | ---: |
| GPT-6.1 | 97% | ≈100% |
| Claude Opus 5.5 | 83% | 92% |
| Gemini 4 | 85% | 98% |
| Gemini 3.8 | 62% | 90% |
| Qwen3-VL | 37% | 56% |

*Rounded mean recall on the same test images. Paper, Table 2.*

### Floor-plan mosaics

On 60 floor-plan mosaics, theory-guided decomposition increased recall by **126% for Qwen3-VL** and **73% for Gemini 3.8** relative to whole-image input for the same model. The relative gains use the paper’s unrounded results. See Section 6.

## What this means for construction takeoff

Finding and locating small objects is the visual foundation of takeoff. A fixture becomes a count. Connected endpoints and turning points become a measured route. An ordered boundary becomes an area. A footprint with a specified thickness or depth becomes a volume. A calibrated drawing scale, dimensions, and construction specifications connect that geometry to material quantities.

![Quotr electrical takeoff workspace with marked device locations beside quantities, labor hours, and itemized material and labor costs.](../images/small-object-vision/electrical-takeoff-workflow.png)

*Quotr electrical takeoff example. [Device locations on the drawing](../images/small-object-vision/electrical-device-markers.png) and [itemized quantity and cost detail](../images/small-object-vision/electrical-itemized-costs.png).*

| Takeoff measurement | From drawing information to quantities | Construction applications |
| --- | --- | --- |
| Count | Locate, classify, and count distinct objects. | Light fixtures, receptacles, switches, doors, and equipment. |
| Length | Connect endpoints and changes of direction into scaled paths. Include specified rises and drops. | Conduit, piping, wall runs, cable trays, and baseboards. |
| Area | Calculate closed boundaries and openings. Combine wall lengths with specified heights. | Flooring, drywall surfaces, ceilings, roofing, and finishes. |
| Volume | Combine measured footprints or cross-sections with specified thicknesses, depths, or lengths. | Concrete slabs, footings, topping, and trench excavation. |

### Examples across trades

The same geometry can support several parts of an estimate. A room boundary can inform flooring and floor preparation. Wall lengths, heights, and openings can inform drywall, insulation, and painting. Each trade applies its own material rules to the measured scope.

- **Electrical & low-voltage takeoff.** Fixture, receptacle, switch, and data-device locations establish counts by type. Route endpoints and turning points define conduit, cable-tray, and cable pathways. Circuit schedules, risers, conductor counts, and specified installation allowances connect those measurements to material quantities. *Quantity outputs.* Device counts, conduit and cable lengths, cable-tray runs, and installation assemblies. [Electrical takeoff](https://quotr.ai/software/trades/electrical/), [Low-voltage takeoff](https://quotr.ai/software/trades/low-voltage/).
- **Drywall, framing & ceiling takeoff.** Wall endpoints, heights, openings, and board layers define drywall coverage. Stud spacing and wall-type details add framing and insulation quantities. Reflected ceiling plans and specified grid layouts connect ceiling boundaries to tile, grid, perimeter trim, and hanger quantities. *Quantity outputs.* Board coverage, studs and track, insulation, ceiling tiles, and suspension components. [Drywall takeoff](https://quotr.ai/software/trades/drywall/), [Framing takeoff](https://quotr.ai/software/trades/framing/).
- **Flooring, tile & stone takeoff.** Room boundaries define floor areas and perimeters. Finish schedules assign tile, carpet, vinyl, hardwood, or stone to each space. Layout, cuts, product coverage, waste factors, and specified layer thicknesses translate measured surfaces into purchasing quantities. *Quantity outputs.* Flooring by finish, base and transitions, adhesive coverage, and underlayment quantities. [Flooring takeoff](https://quotr.ai/software/trades/flooring/), [Tile takeoff](https://quotr.ai/software/trades/tile/).
- **HVAC & sheet-metal takeoff.** Duct endpoints, branches, and turns define routes; size tags and elevations supply dimensions. Equipment and diffuser symbols establish counts. Straight-run geometry, fitting details, and insulation specifications connect those measurements to sheet-metal and insulation quantities. *Quantity outputs.* Duct lengths by size, fittings, diffusers, equipment counts, and insulation coverage. [HVAC takeoff](https://quotr.ai/software/trades/hvac/).
- **Plumbing & piping takeoff.** Fixture symbols establish counts. Pipe routes, riser diagrams, and elevations establish horizontal and vertical lengths. System tags, diameters, and connection details organize supply, waste, vent, and specialty piping into distinct material breakdowns. *Quantity outputs.* Fixture counts, pipe lengths by system and size, fittings, valves, and insulation quantities. [Plumbing takeoff](https://quotr.ai/software/trades/plumbing/).
- **Fire-protection takeoff.** Sprinkler-head symbols and equipment tags establish counts from the system drawings. Documented pipe routes, sizes, risers, and installation details organize mains, branch lines, valves, hangers, and related components into quantities for pricing. *Quantity outputs.* Sprinkler-head counts, pipe lengths, valve assemblies, and specified support components. [Fire-protection takeoff](https://quotr.ai/software/trades/fire-protection/).
- **Concrete, foundations & rebar takeoff.** Slab boundaries, footing dimensions, and specified depths define concrete volume. Formed faces establish formwork area. Bar schedules, spacing, cover, laps, and bend details connect reinforcement layouts to bar counts, lengths, and weight. *Quantity outputs.* Concrete volume, formwork area, reinforcement quantities, vapor barriers, and base layers. [Concrete takeoff](https://quotr.ai/software/trades/concrete/).
- **Roofing & waterproofing takeoff.** Roof boundaries, slopes, and elevation details define surface area. Ridges, valleys, parapets, drains, and penetrations add linear and count quantities. Specified roof assemblies, membrane laps, and insulation layers translate the geometry into material requirements. *Quantity outputs.* Roofing coverage, membrane and insulation quantities, flashing lengths, and drainage components. [Roofing takeoff](https://quotr.ai/software/trades/roofing/), [Waterproofing takeoff](https://quotr.ai/software/trades/waterproofing/).
- **Painting & coatings takeoff.** Wall lengths, heights, ceiling boundaries, and opening deductions define paintable areas. Finish schedules separate surfaces by coating system. Specified coat counts and manufacturer coverage rates translate those areas into primer and finish quantities. *Quantity outputs.* Paintable area by finish, primer and coating volumes, and trim lengths. [Painting takeoff](https://quotr.ai/software/trades/painting/).
- **Masonry, brick & block takeoff.** Wall elevations, heights, and openings define net masonry area. Unit dimensions and joint sizes translate coverage into brick or block counts. Specified bond beams, reinforced cells, grout, and lintel details add the materials behind the wall assembly. *Quantity outputs.* Brick and block counts, veneer coverage, grout quantities, reinforcement, and lintels. [Masonry takeoff](https://quotr.ai/software/trades/masonry/).
- **Structural-steel takeoff.** Column, beam, and brace locations establish the member list. Member marks connect lengths to section schedules and unit weights. Deck boundaries and documented connection details add decking, plates, anchors, and bolts to the estimating scope. *Quantity outputs.* Member counts and lengths, calculated steel weight, deck area, and connection components. [Structural-steel takeoff](https://quotr.ai/software/trades/structural-steel/).
- **Doors, windows & glazing takeoff.** Opening symbols and tags establish counts and connect each location to its schedule. Dimensions, frame types, glazing specifications, and hardware sets turn those openings into organized assemblies. Elevation layouts define storefront and curtain-wall areas and framing runs. *Quantity outputs.* Doors and frames by type, hardware sets, glazing areas, and storefront components. [Doors & hardware takeoff](https://quotr.ai/software/trades/doors-hardware/), [Glazing takeoff](https://quotr.ai/software/trades/glazing/).
- **Earthwork, sitework & utility takeoff.** Site boundaries and existing and proposed elevations define grading geometry. Formation levels and pavement build-ups establish excavation and fill requirements. Utility profiles, trench widths, and bedding details add pipe, excavation, bedding, and backfill quantities; material conversion factors inform haul quantities. *Quantity outputs.* Cut and fill volumes, paving areas, curb lengths, utility runs, and trench quantities. [Earthwork takeoff](https://quotr.ai/software/trades/earthwork/), [Sitework takeoff](https://quotr.ai/software/trades/sitework/).
- **Demolition & renovation takeoff.** Existing-condition plans and demolition notes identify what stays, moves, or is removed. Wall runs, surface boundaries, and device locations organize removal quantities. Material types, thicknesses, and disposal factors connect that scope to handling and waste estimates. *Quantity outputs.* Wall and floor removal areas, fixture counts, sawcut lengths, and disposal quantities. [Demolition takeoff](https://quotr.ai/software/trades/demolition/).

## Evaluation details

### Construction-drawing precision and F1

| Model | Precision, whole image → decomposition | F1, whole image → decomposition |
| --- | ---: | ---: |
| GPT-6.1 | 93% → 97% | 0.95 → 0.98 |
| Claude Opus 5.5 | 82% → 92% | 0.81 → 0.90 |
| Gemini 4 | 89% → 93% | 0.85 → 0.94 |
| Gemini 3.8 | 72% → 88% | 0.65 → 0.87 |
| Qwen3-VL | 75% → 93% | 0.37 → 0.56 |

*Metrics are per-image means. Precision uses paired images where both calls return at least one point. Paper, Table 2.*

### Models evaluated

| Model family | Models evaluated across the study |
| --- | --- |
| GPT | GPT-5.4, GPT-5.5, GPT-5.6 Sol, GPT-6.1 Sol |
| Claude | Claude Sonnet 4.6, Claude Sonnet 5.5, Claude Opus 5.5 |
| Gemini | Gemini 2.5 Flash, Gemini 3.8 Flash, Gemini 4 |
| Gemma | Gemma 4 31B |
| Qwen | Qwen3-VL-235B-A22B Instruct |

*Paper, Table 6. The results above use the paper’s shortened model names.*

The same approach can inform work on other detail-rich images, including documents, screens, maps, and natural scenes. The released code, experimental outputs, and planning tool give researchers a way to reproduce and extend the evaluation.

## References

- [Why VLMs Miss Small Objects, and When Zooming In Is Safe, arXiv:2610.09313](https://arxiv.org/abs/2610.09313)
- [Code, evaluation data, model outputs, and the image-decomposition planning tool](https://github.com/shijunzhe/vlm-small-objects)
- [From Seeing to Reporting](from-seeing-to-reporting.md)
- [Original Quotr Research article](https://quotr.ai/research/small-object-vision/)
