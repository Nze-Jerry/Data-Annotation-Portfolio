# Computer Vision Data Annotation — Road Object Practice

**CVAT | 2D bounding boxes | Annotation QA**

A small, fully synthetic exercise for learning consistent road-object annotation. It contains 12 programmatically drawn scenes and 42 reference boxes across three classes. These are generated fixtures, not real autonomous vehicle camera data or evidence of manually completed work.

![Example synthetic practice frame](dataset/images/road_01.png)

## Objective
Practice identifying vehicles, pedestrians and traffic signs, then inspect label correctness and bounding-box placement. The simplified scenes are intentionally easy to inspect; they are not representative of real-world perception complexity.

## Files
- [Synthetic images](dataset/images/) — 640 × 360 PNG practice frames.
- [CVAT image annotation XML](dataset/annotations.xml) — generated reference boxes in CVAT 1.1 image format.
- [Bounding-box CSV](dataset/bounding_boxes.csv) — pixel coordinates for independent review.
- [Annotation guide and QA](docs/annotation-guide.md) — label definitions, import workflow and review criteria.

## Practice workflow
Create an image task in CVAT, define the three classes, upload the PNG files, annotate independently, then compare against the generated reference. The XML is intended for CVAT image annotation import; import has not been tested in a live CVAT installation.

## Data provenance
All images and boxes were generated for this portfolio. No employer footage, road maps, vehicle identifiers, people, licence plates or internal operational records are included. No claims of model accuracy or professional annotation volume are made.

## Next milestone
Add your own independently completed CVAT exercise with permission to publish and a documented QA review. Keep the generated references separate from your personal work.

**Jerry Patrick | Data Analyst & Autonomous Vehicle Operations Specialist**
[GitHub portfolio](https://github.com/Nze-Jerry)
