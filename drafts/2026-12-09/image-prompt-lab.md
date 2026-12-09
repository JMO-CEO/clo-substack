# Image and Video Prompt Lab (2026-12-09) - Rotation Week 2

## Image Prompt Tips & Recommendations
- Tip: Using explicit focal length and camera model tokens (e.g. ARRI Alexa LF, Panavision 40mm T2.8) stabilizes cinematic realism across serial comic frames.
  - Recommendation: Update prompts/brand-clo.md overlay definition to explicitly mandate camera aperture and lens specs for consistent cinematic depth of field.
  - Target file: prompts/brand-clo.md
  - Expected effect: Eliminates stylistic drift between weekly comic panels.

- Tip: Enforcing strict color space anchors (#0B0B10 ink black, #FFD21F signal yellow, #FF2E7E hazard magenta) at the prompt tail improves palette compliance in generative models.
  - Recommendation: Ensure color hex codes are appended as terminal weighted tokens in prompts/clo-comic/frames.md.
  - Target file: prompts/clo-comic/frames.md
  - Expected effect: Stronger adherence to Dumbar method palette constraints without post-processing.

## Video Prompt Tips & Recommendations
- Tip: Structuring video motion prompts with explicit timestamp cues (0-5s static setup, 5-10s action trigger, 10-15s resolution) prevents erratic motion in Kling 3 Pro and Seedance 2.0.
  - Recommendation: Standardize video prompt templates in prompts/visual-clo.md to enforce strict 3-phase timing blocks.
  - Target file: prompts/visual-clo.md
  - Expected effect: Higher quality motion capture and coherent native audio synchronization.
