# Visual Error Analysis

## Finding schema

For every meaningful issue, record:
- ID;
- element/region;
- observed state;
- expected state;
- evidence;
- classification: objective / subjective / technical / unknown;
- severity: critical / major / minor;
- authorized change;
- protected boundary;
- regression risk.

## Describe the mismatch, not just dissatisfaction

Weak: "The layout feels off."

Strong: "The right-side character overlaps the title's final word. The approved baseline leaves visible negative space between the character silhouette and the text. Restore that separation without changing the character's pose or the title's wording."

## Separate observation from cause

Observed: button is 18 px lower in the screenshot.
Possible causes: parent padding, anchor, font metrics, scaling, safe area, or layout reflow.
Do not assert a cause without source/runtime evidence.

## Severity

- Critical: breaks core intent, required content, legibility, or technical validity.
- Major: damages hierarchy, composition, style consistency, or explicit user requirements.
- Minor: polish that does not undermine the design.

## Subjective vs objective

Objective: missing text, wrong aspect ratio, incorrect asset dimensions, unwanted overlap.
Subjective: "more elegant", "less generic", "stronger impact".
For subjective requests, translate the user's words into options or observable visual characteristics, but do not claim a single interpretation is objectively correct.
