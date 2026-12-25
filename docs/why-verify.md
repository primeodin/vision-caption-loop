# Why verify before you trust a caption

A caption is a **claim** about what is in the frame. Models (and people) love fluent claims.

## Work through the `brake_pads` example

Run `python -m vision_caption_loop --mock`. The verifier looks for each required tag as a whole word, ignoring case.

**Draft**

> A shop photo shows a brake, pad, shop part in a typical garage setup.

**Refined**

> Close-up of brake, pad, rotor: rusty rotor, with worn brake pad visible. Draft was incomplete; refined to name the parts.

| Token | In draft? | In refined? |
| --- | --- | --- |
| `brake` | Yes | Yes |
| `pad` | Yes | Yes |
| `rotor` | No | Yes |

The draft scores 2/3 (`0.67`). The refined caption mentions `rotor` twice, but each required tag counts once, so the score is 3/3 (`1.00`).

The mock keeps scene cues out of the vague draft because copying “rusty rotor” into it would supply the missing token and skip the refinement step.

## The loop

1. **Caption** — say what you see.
2. **Verify** — score against must-tags (parts that must be named).
3. **Refine** — only when something is missing; don’t rewrite for style alone.

Shop rule: name the part before the story. “Spongy pedal” is a symptom. “Worn pad on a rusty rotor” is a caption a tech can act on.
