# Visual Measurement

## Measure only when evidence supports it

Possible measurements:
- canvas dimensions and aspect ratio;
- element bounding boxes (x, y, width, height);
- normalized positions/sizes as percentages;
- margins, gaps, padding, alignment;
- relative scale and hierarchy;
- line height, font size, text block width;
- sprite frame dimensions and transparent padding;
- anchor/pivot positions;
- sampled color values, when a reliable source exists.

## Measurement labels

Every value must be identified as:
- **Measured:** derived from reliable image/file data.
- **Estimated:** visually inferred from a screenshot.
- **Specified:** explicitly supplied by the user or project spec.
- **Unknown:** unavailable.

Never present an estimate as an exact pixel value.

## Normalized values

For canvas width W and height H:
- x% = center-x / W × 100
- y% = center-y / H × 100
- width% = element-width / W × 100
- height% = element-height / H × 100

## Comparability

Before pixel comparison, confirm same:
- canvas size;
- crop/framing;
- scale;
- render state;
- relevant color profile.

If not confirmed, mark measurements UNCERTAIN and use qualitative comparison.

## Tolerance

Set tolerance only when the user or technical requirement supplies it, or when it is a clearly labeled proposed tolerance for approval. Do not invent precision.
