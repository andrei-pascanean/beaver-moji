# beaver-moji — App Spec

## Concept
A mobile-friendly web app with an emoji-only keyboard. Tapping an emoji displays it on screen and a voice reads its name aloud.

---

## Layout (portrait only)

```
┌─────────────────────┐
│                     │
│   display area      │  top 2/3
│                     │
├─────────────────────┤
│   emoji picker      │  bottom 1/3
└─────────────────────┘
```

---

## Background
- Full-screen wash of a single slowly shifting color
- Cycles through all rainbow hues (red → orange → yellow → green → blue → indigo → violet → back to red)
- Transition is imperceptibly slow — user should not notice the color changing
- No jumps, always smooth and gradual

---

## Display area (top 2/3)

- Emojis accumulate left-to-right
- Max **5 emojis per row**, max **3 rows** (15 emojis total on screen at once)
- When all 15 slots are filled, the oldest emoji is removed when a new one is added (FIFO)
- Emojis appear **instantly** (no entrance animation)
- After **10 seconds of no input**, all emojis **fade out simultaneously** with a gradual fade animation

---

## Emoji picker (bottom 1/3)

- Library: [`emoji-picker-element`](https://github.com/nolanlawson/emoji-picker-element)
- Features: category tabs + search bar (built into the library)
- Background: semi-transparent so the gradient shows through
- On tap: emoji is added to the display area and voice reads its name

---

## Voice

- API: Web Speech API (`SpeechSynthesisUtterance`)
- Voice: **Samantha** (`en-US`, `com.apple.voice.compact.en-US.Samantha`)
- Falls back to any available `en-US` female voice if Samantha is not found
- Rapid tapping: utterances are **queued** and read one by one (not interrupted or skipped)
- The voice reads the emoji's Unicode name (e.g. "grinning face", "red heart")

---

## Tech stack

- Vanilla HTML / CSS / JS (no framework)
- `emoji-picker-element` via CDN or npm
- Web Speech API (built into browser, no external dependency)
- No build step required to get started

---

## Out of scope (for now)
- PWA / home screen installation
- Landscape orientation support
- Clear / backspace button
- Sound effects or haptic feedback
