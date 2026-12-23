---
name: slack-gif-creator
description: Create and validate animated GIFs for Slack messages and custom emoji.
license: Complete terms in LICENSE.txt
---

# Create Slack GIFs

Choose the intended use before rendering. Use the size limits in this toolkit.

| Use | Size limit | Target dimensions | Frames per second | Colors | Duration |
| --- | ---: | ---: | ---: | ---: | ---: |
| Message | 2 MB | 480 × 480 pixels | 15–20 | 128–256 | 2–5 seconds |
| Emoji | 64 KB | 128 × 128 pixels | 10–12 | 32–48 | 1–2 seconds |

## Build the animation

Use the installed skill directory as the working directory. Run the generator with `uv run --with-requirements requirements.txt`. For a script outside the skill directory, include this directory on the import path.

Plan the motion, timing and loop around the requested effect. Read only the relevant modules. Each template contains the parameters and examples for that motion.

- Movement: `templates/move.py`, `bounce.py`, `slide.py`, `shake.py`, `wiggle.py`.
- Transitions: `templates/fade.py`, `flip.py`, `morph.py`, `zoom.py`.
- Effects: `templates/spin.py`, `pulse.py`, `explode.py`, `kaleidoscope.py`.
- Composition: `core/frame_composer.py`, `easing.py`, `color_palettes.py`, `typography.py`, `visual_effects.py`.

Combine templates or draw custom frames. Keep text legible at the final dimensions. Use the builder to set the frame rate and palette.

## Validate the saved file

This example expects the generated frames and a new output path.

```python
from core.gif_builder import GIFBuilder
from core.validators import validate_gif

builder = GIFBuilder(width=128, height=128, fps=10)
builder.add_frames(frames)
info = builder.save(output_path, num_colors=40, optimize_for_emoji=True)
passed, results = validate_gif(output_path, is_emoji=True)
```

For a message, change the dimensions, frame rate and palette. Set both emoji flags to `False`. Check the size, dimensions, duration and frame count. Use `check_slack_size` and `validate_dimensions` in `core/validators.py` for individual checks.

If the file exceeds the limit, reduce the frame count and palette first. For emoji, try 10–12 frames, 32–40 colors and a solid background. For messages, reduce dimensions if necessary. Check timing after duplicate frame removal. Preview the loop and validate the final file again.
