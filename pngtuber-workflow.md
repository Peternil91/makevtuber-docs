# 4-State PNGTuber Workflow

For streamers who want reactive 2D avatars without full Live2D rigging, a 4-state PNGTuber pack covers the essential speaking and blinking transitions inside OBS or reactive streaming apps.

## The 2×2 State Matrix

| State | Mouth | Eyes | Trigger |
| --- | --- | --- | --- |
| Idle | Closed | Open | Silence |
| Blink | Closed | Closed | Periodic timer |
| Talking | Open | Open | Mic active |
| Talking Blink | Open | Closed | Mic active + blink |

## Preparation Tips

- Start from a single front-facing character portrait on a clean white background so cutout edges stay crisp.
- Avoid multi-view reference sheets or group photos; pre-checks should reject ambiguous inputs before export.
- Export all four PNG states at identical canvas dimensions with transparent backgrounds so frames do not jitter on switch.

You can build and export a 4-state transparent ZIP pack directly in the browser on [MakeVTuber PNGTuber Maker](https://makevtuber.com/pngtuber) (homepage: [MakeVTuber](https://makevtuber.com/)).
