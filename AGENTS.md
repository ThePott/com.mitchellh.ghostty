# AGENTS.md - Ghostty Configuration Repository

This is a **Ghostty terminal emulator configuration directory**, not a traditional software project.
Ghostty is a modern GPU-accelerated terminal emulator by Mitchell Hashimoto.

## Repository Overview

```
com.mitchellh.ghostty/
├── config                   # Main Ghostty configuration file
└── shaders/                 # Custom GLSL cursor animation shaders
    ├── cursor_warp.glsl     # Neovide-like cursor trail (active)
    ├── cursor_sweep.glsl    # Animated shrinking trail
    ├── cursor_tail.glsl     # Comet-like trail (Kitty-style)
    ├── sonic_boom_cursor.glsl
    ├── ripple_cursor.glsl
    ├── rectangle_boom_cursor.glsl
    └── ripple_rectangle_cursor.glsl
```

## Build/Test Commands

There is no build system - this is a configuration directory. Ghostty loads files at runtime.

### Validate Configuration
```bash
# Show current config with docs
ghostty +show-config --default --docs

# List available fonts
ghostty +list-fonts
```

### Reload Configuration
- **macOS**: `Cmd + Shift + ,`
- **Linux**: `Ctrl + Shift + ,`

Or use the menu: Ghostty > Reload Configuration

### Testing Shaders
1. Edit shader file or config
2. Reload configuration (hotkey above)
3. Move cursor around terminal to observe animation
4. For pulse/boom effects, switch vim modes (block ↔ line cursor)

## Config File Guidelines

Location: `config` (no extension)

### Syntax Rules
- Key-value pairs separated by `=`
- Spacing around `=` is optional
- Comments start with `#` (cannot be inline)
- Empty value resets to default: `key =`

### Example Config
```
font-size = 17
font-family = GoMono Nerd Font
custom-shader = shaders/cursor_warp.glsl
macos-option-as-alt = true
adjust-cell-height = 8
```

### Multiple Shaders
```
custom-shader = shaders/cursor_warp.glsl
custom-shader = shaders/ripple_cursor.glsl
```

### Important Settings for Shaders
```
# Required for pulse effects with line cursor (prevents freeze on unfocus)
custom-shader-animation = always
```

## GLSL Shader Guidelines

### File Structure
All shaders follow this structure:
1. **Configuration constants** at the top
2. **Easing functions** (comment/uncomment to select)
3. **Helper functions** (SDF, normalization, antialiasing)
4. **mainImage()** - main entry point

### Configuration Constants (top of file)
```glsl
// Example from cursor_warp.glsl
vec4 TRAIL_COLOR = iCurrentCursorColor;  // Use cursor color or custom vec4
const float DURATION = 0.2;               // Animation time in seconds
const float TRAIL_SIZE = 0.8;             // 0.0-1.0, smear amount
const float THRESHOLD_MIN_DISTANCE = 1.5; // Min distance to trigger
const float BLUR = 1.0;                   // Antialiasing blur in pixels
const float TRAIL_THICKNESS = 1.0;        // 1.0 = full cursor height
```

### Available Ghostty Uniforms
```glsl
iResolution          // vec2: viewport resolution
iTime                // float: current time
iTimeCursorChange    // float: time of last cursor change
iCurrentCursor       // vec4: (x, y, width, height)
iPreviousCursor      // vec4: previous cursor state
iCurrentCursorColor  // vec4: current cursor color
iChannel0            // sampler2D: screen texture
```

### Easing Functions
Choose by uncommenting one `ease()` function:
- `Linear` - constant speed
- `EaseOutQuad/Cubic/Quart/Quint` - polynomial deceleration
- `EaseOutSine` - sinusoidal
- `EaseOutExpo` - exponential
- `EaseOutCirc` - circular (currently active)
- `EaseOutBack` - overshoot
- `EaseOutElastic` - spring bounce
- `Parametric Spring` - customizable spring physics

### Coordinate System
```glsl
// Normalize to (-1, 1) coordinate system
vec2 normalize(vec2 value, float isPosition) {
    return (value * 2.0 - (iResolution.xy * isPosition)) / iResolution.y;
}
```

### SDF (Signed Distance Field) Pattern
Shaders use SDF for shape rendering:
```glsl
float getSdfRectangle(in vec2 p, in vec2 center, in vec2 halfSize) {
    vec2 d = abs(p - center) - halfSize;
    return length(max(d, 0.0)) + min(max(d.x, d.y), 0.0);
}
```

### Antialiasing
```glsl
float antialising(float distance, float blurAmount) {
    return 1.0 - smoothstep(0.0, normalize(vec2(blurAmount), 0.0).x, distance);
}
```

### Branching Note
Use `if/else` (uniform branching) over branchless math:
- All fragments take the same branch path = no divergence
- Branchless forces calculation every frame even when unnecessary

## Shader Types

### Trail Shaders
Animate cursor movement between positions:
- `cursor_warp.glsl` - Most customizable, Neovide-like
- `cursor_sweep.glsl` - Shrinking trail animation
- `cursor_tail.glsl` - Comet tail effect

### Pulse/Boom Shaders
Trigger on cursor mode changes (e.g., vim normal → insert):
- `sonic_boom_cursor.glsl` - Expanding filled circle
- `ripple_cursor.glsl` - Circular ring ripple
- `rectangle_boom_cursor.glsl` - Rectangular boom
- `ripple_rectangle_cursor.glsl` - Rectangular ripple

## Common Customizations

### Adjust Trail Speed
```glsl
const float DURATION = 0.15;  // Faster
const float DURATION = 0.3;   // Slower
```

### Custom Trail Color
```glsl
vec4 TRAIL_COLOR = vec4(0.2, 0.6, 1.0, 0.5);  // RGBA, blue with 50% opacity
```

### Enable Fade Gradient
```glsl
const float FADE_ENABLED = 1.0;
const float FADE_EXPONENT = 5.0;
```

## Documentation Resources

- Ghostty Docs: https://ghostty.org/docs/config
- Shader Source: https://github.com/sahaj-b/ghostty-cursor-shaders
- Inigo Quilez SDF: https://iquilezles.org/articles/distfunctions2d/
