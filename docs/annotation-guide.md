# Annotation guide and QA

## Class rules
- `vehicle`: entire visible vehicle, including wheels.
- `pedestrian`: full visible human-shaped fixture, including limbs.
- `traffic_sign`: whole sign assembly including pole (specific to this toy dataset; production guidelines may differ).

Use one axis-aligned box per object. Coordinates are pixel boundaries, with minimum inclusive and maximum exclusive in the CSV. No occlusion or truncation is deliberately included. The generated boxes are fixture bounds, not necessarily minimum tight boxes around every painted pixel.

## CVAT workflow
1. Create an image annotation task, add the three exact labels, and upload all PNG files.
2. Annotate the objects without consulting the reference first. Export your work separately.
3. Optionally upload the provided XML in CVAT for images 1.1 format into a separate task for comparison. Confirm that filenames and labels match. Do not overwrite your independent annotations.
4. Compare object counts and labels, inspect box positions visually, and record any corrections.

## Quality checks
- Each frame has exactly one pedestrian and one traffic sign, plus one or two vehicles.
- All reference boxes are inside the image boundaries, with positive width and height.
- Check missed objects, duplicate boxes, wrong labels and excessive background.
- Intersection over union (IoU) can compare matching boxes: intersection area divided by union area. A threshold such as 0.5 may be useful for practice, but it is not a universal production acceptance criterion.

No real CVAT import or human labeling performance assessment has been conducted for this starter.
