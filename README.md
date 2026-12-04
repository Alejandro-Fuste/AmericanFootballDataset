# AmericanFootballDataset

![AmericanFootballDataset — spatiotemporal video understanding for American football](assets/banner.svg)

**Dataset v1.0 · Research showcase · Computer vision & sports analytics**

AmericanFootballDataset is a structured collection of American football video clips and spatiotemporal annotations developed to support fine-grained player action recognition and play understanding. It connects player and ball tracking, football-specific positions, actor-level actions, and play outcomes in a machine-readable JSON format.

[Video Showcase](#video-showcase) · [Dataset Overview](#dataset-overview) · [Methodology](#annotation-methodology) · [Sample Annotation](#sample-annotation)

## Video Showcase

Explore four representative annotated football clips, covering run plays, pass plays, defense, and special teams. These visualizations illustrate dataset annotations, not autonomous end-to-end model predictions.

Animated GIF previews play directly in the README. Click any preview or **Watch on Vimeo** link to view the full video.

| Run — Counter | Pass — Hitch |
| :---: | :---: |
| [![Annotated Counter play](assets/Counter_1.gif)](https://vimeo.com/1252793321) | [![Annotated Hitch play](assets/Hitch_2.gif)](https://vimeo.com/1252793320?fl=tl&fe=ec) |
| Blocking coordination and ball-carrier actions | Receiver routes and passing actions |
| [▶ Watch on Vimeo](https://vimeo.com/1252793321) | [▶ Watch on Vimeo](https://vimeo.com/1252793320?fl=tl&fe=ec) |

| Defense — Sack | Special Teams — Punt Block |
| :---: | :---: |
| [![Annotated Sack play](assets/Sack_1.gif)](https://vimeo.com/1252793322?fl=tl&fe=ec) | [![Annotated Punt Block play](assets/PuntBlock_1.gif)](https://vimeo.com/1252793319?fl=tl&fe=ec) |
| Pass rush and quarterback interactions | Punt protection and block attempts |
| [▶ Watch on Vimeo](https://vimeo.com/1252793322?fl=tl&fe=ec) | [▶ Watch on Vimeo](https://vimeo.com/1252793319?fl=tl&fe=ec) |

## Dataset Overview

| Catalogued clips | Play labels | Action labels | Event/outcome labels |
| :---: | :---: | :---: | :---: |
| **4,080** | **32** | **72** | **9** |

| Play category | Number of labels |
| --- | ---: |
| Run | 12 |
| Pass | 13 |
| Defense | 1 |
| Special teams | 6 |

**Train:** 2,452 clips (60.10%) · **Test:** 1,628 clips (39.90%).

These figures describe the full catalogued dataset, not the public showcase.

## Supported Research Tasks

- Player and ball detection and multi-object tracking
- Player position recognition and team-side identification
- Fine-grained human action recognition
- Temporal and spatiotemporal action localization
- Play and outcome recognition
- Multi-actor interaction analysis and few-shot research (with separately defined evaluation protocols)

## Annotation Methodology

```mermaid
flowchart LR
 A[Football film] --> B[RT-DETR-X + BoT-SORT]
 B --> C[CVAT tracking]
 D[Manual roles and key actions] --> E[Rule-based annotation enrichment]
 C --> E
 E --> F[Structured JSON]
 F --> G[Annotated visualizations]
```

Football clips are manually selected and classified using a football-specific taxonomy. RT-DETR-X and BoT-SORT generate initial player and ball tracks, which are incorporated into CVAT annotations. Manual position assignments and sparse key-action labels are combined with football-specific temporal rules to generate actor-level action intervals and dense frame annotations.

## Sample Annotation

The following abbreviated example illustrates an actor-specific action interval from the documented annotation schema, `tapevision_annotation_enrichment_v1.1`.

```json
{
  "actor_track_id": "1",
  "position": "CB1",
  "team_side": "defense",
  "action": "Action_PreSnap",
  "start_frame": 0,
  "end_frame": 347,
  "source": "inferred_complete_timeline"
}
```

Actor IDs link action intervals to frame-level bounding boxes and trajectories. Coordinates are expressed in image pixels, and frame indices are zero-based with inclusive interval boundaries in the documented example.

## Limitations & Dataset Access

Tracking may contain identity switches, missed detections, or fragmented trajectories. Dense action labels are partly rule-generated rather than independently annotated frame by frame. Class frequencies are uneven, and dataset-wide annotation accuracy, inter-annotator agreement, and full video/JSON pairing have not been established in the documentation.

This repository is a research showcase, not a public release of the full dataset. Footage and annotation redistribution rights are separate; public video demonstrations are intended to be limited to YouTube-derived examples with appropriate reuse permission. No dataset license is asserted here.

## Contact

**Alejandro Fuste** — [GitHub profile](https://github.com/Alejandro-Fuste)

Research collaboration and professional inquiries are welcome.
