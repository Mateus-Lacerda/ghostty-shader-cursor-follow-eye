# ghostty-shader-cursor-follow-eye

A Ghostty terminal shader that renders a small eye on the right side of the screen that follows your cursor vertically, blinks periodically, and smoothly animates when the cursor moves.

## Preview

The eye sits centered vertically on the right side of the terminal. The iris tracks the cursor's vertical position with a smooth easing animation. Every few seconds it blinks.


https://github.com/user-attachments/assets/e07b3bf9-9e58-44b9-bae9-a14a3f768996


## Installation

```bash
git clone https://github.com/Mateus-Lacerda/ghostty-shader-cursor-follow-eye.git
cd ghostty-shader-cursor-follow-eye
mkdir -p ~/.config/ghostty/shaders
cp cursor-follow-eye.glsl ~/.config/ghostty/shaders/
```

Then add the following line to your Ghostty config (`~/.config/ghostty/config`):

```
custom-shader = ~/.config/ghostty/shaders/cursor-follow-eye.glsl
```

Restart Ghostty and the eye will appear.

## Configuration

All settings are at the top of the shader file as `#define` constants:

| Constant | Default | Description |
|---|---|---|
| `EYE_SCALE_FACTOR` | `1.0` | The scaling factor for the whole eye |
| `EYE_CENTER` | `vec2(0.93, 0.5)` | Position of the eye (x, y) in UV coordinates |
| `EYE_WIDTH` | `0.05` | Horizontal half-width of the eye shape |
| `EYE_HEIGHT` | `0.03` | Vertical half-height of the eye shape |
| `IRIS_RADIUS` | `0.018` | Radius of the iris |
| `PUPIL_RADIUS` | `0.009` | Radius of the pupil |
| `IRIS_TRAVEL` | `0.6` | How far the iris moves inside the eye (0 = static, 1 = full range) |
| `MOVE_DURATION` | `0.4` | Seconds for the eye to reach the cursor position |
| `BLINK_INTERVAL` | `4.0` | Seconds between blinks |
| `BLINK_DURATION` | `0.12` | Duration of each blink in seconds |
| `IRIS_COLOR` | blue | Color of the iris |
| `PUPIL_COLOR` | dark | Color of the pupil |
| `SCLERA_COLOR` | white | Color of the sclera (whites of the eye) |
| `OUTLINE_COLOR` | dark | Color of the eyelid outline |


## License

MIT
