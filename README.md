# cat-light-revelation

## Overview

`cat-light-revelation` is a scalar function that evaluates the lighting effectiveness on a cat subject in a photograph. Given a single image of a cat, it returns a score between 0 and 1 reflecting how well the lighting reveals the animal to the viewer. The guiding standard is **functional revelation** — whether the light does enough work that a viewer can perceive the cat's body, face, and fur without effort or strain.

This function is not a judge of photographic artistry. It does not reward dramatic studio setups or penalize casual snapshots. A cat sitting in a normally lit living room scores just as well as a cat in a professional studio, so long as the cat is clearly visible. The threshold is sufficiency: does the light let you see the cat?

## Input

The function accepts a single required field:

| Field | Type | Description |
|-------|------|-------------|
| `image` | `image` | A photograph containing a cat subject. |

The image should contain at least one cat. The function evaluates how well the lighting in the photograph serves the cat as a subject — whether the light makes the animal visible and legible to a viewer.

## Output

A scalar score in the range **[0, 1]**:

- **Scores near 1.0** indicate that the lighting effectively reveals the cat. The cat's body, face, and fur are clearly visible. Examples: a cat in soft afternoon light, a cat evenly lit under indoor lighting, a cat in diffused natural light where form, features, and texture are all easily perceived.

- **Scores near 0.5** indicate that the lighting partially reveals the cat. Some aspects of the cat are visible, but others are compromised — perhaps the body is discernible but the face is in shadow, or the features are legible but the fur texture is lost to overexposure.

- **Scores near 0.0** indicate that the lighting fails to reveal the cat. The cat is obscured — buried in darkness, blown out into a white void, reduced to a silhouette by backlighting, or fragmented into unreadable shapes by harsh shadows.

## What It Evaluates

The function evaluates three distinct qualities of how light interacts with the cat subject. Together, these three qualities constitute what it means for a cat to be visually revealed in a photograph.

### 1. Visibility of Form

Does the lighting reveal the cat's body as a recognizable shape in space? The viewer should be able to perceive the cat's silhouette, volume, and posture — the curve of the back, the position of the limbs, the tilt of the head — without effort or guesswork.

**Scores well** when gradations of light and shadow across the cat's body make its three-dimensional form immediately apparent, regardless of whether the lighting is professional or simply adequate.

**Scores poorly** when lighting collapses the cat into flatness: extreme backlighting reducing it to a dark cutout, underexposure burying the body so it merges with the background, or overexposure washing a light-colored cat into a featureless white shape.

### 2. Legibility of Features

Does the lighting reveal the cat's face — its eyes, ears, nose, and whiskers — clearly enough that a viewer can perceive the cat's identity and expression? The face is where a viewer's attention naturally goes first.

**Scores well** when enough light falls on the face, from any direction or source, to make the features discernible. Even slightly uneven lighting scores well as long as the face remains readable.

**Scores poorly** when harsh side-lighting fragments the face into disconnected patches, when backlighting leaves the face in deep shadow, or when intense glare reflected in the eyes obscures their color and shape.

### 3. Texture Perception

Does the lighting reveal the surface detail of the cat's fur — the material, tactile quality that makes the cat look and feel real? The viewer should be able to perceive the character of the coat: individual hairs, the direction of growth, the differences between softer and coarser areas.

**Scores well** when the light catches the surface of the fur and renders its texture visible, giving the viewer an almost tactile sense of the animal.

**Scores poorly** when overexposure bleaches fur into smooth, textureless white, when underexposure crushes it into uniform darkness, or when extreme color casts distort the coat's natural appearance.

## Use Cases

- **Pet photography platforms** — Automatically flag poorly lit uploads and guide users to retake the photo before publishing.
- **Animal shelter listings** — Ensure adoption photos clearly show what a cat looks like, so prospective adopters can actually see the animal.
- **Veterinary telemedicine** — Verify that submitted photos are usable for remote clinical assessment, where a veterinarian needs to see skin conditions, eye issues, or physical features.
- **Photo curation and filtering** — Score and rank cat photos by lighting clarity for content feeds, contests, or editorial selection.
- **Quality assurance pipelines** — Integrate as a pre-processing step in any workflow where a cat photograph must be clearly lit to be useful.

## Philosophy

The philosophy of `cat-light-revelation` is sufficiency, not perfection. Most photographs of cats are taken casually — in homes, by people who love the animal and want to capture a moment. The light in these photographs is rarely optimized, but it is often sufficient. A cat dozing in a patch of afternoon sun, a cat perched on a kitchen counter under overhead lighting, a cat sitting on a bed near a lamp — in all of these common scenarios, the light typically does its job. This function recognizes that ordinary, adequate light is good light, because it reveals the cat, and that is all that was ever asked of it.