# Obsidian Glass Reels — Design

Vertical (1080x1920) style for motivation / habit talking-head Reels filmed in real places (gym, street). Built from a Vietnamese motivation Reel and its shotcraft motion pass, 11/12/2026.

**Canvas exception:** unlike styles 01 and 02 (1920x1080), every card here is **1080x1920**. Use these cards only in vertical projects.

## Look
Deep obsidian frosted-glass cards over real footage. Aggressive uppercase Montserrat headlines, expressive italic Fraunces phrases for the emotional word, Space Mono tags with wide tracking. 1px cream hairline borders and a top specular edge lift cards off the footage without covering faces or the burned-in subtitles.

## Palette (tokens.css)
| Token | Hex | Role |
|---|---|---|
| `--bg` | `#0B0E14` | takeover base |
| `--fg` | `#F4F0E8` | primary text (warm cream) |
| `--muted` | `#B8B3AA` | secondary text |
| `--accent` | `#F2B544` | amber: the choice, the answer, marker underline |
| `--warn` | `#F43F5E` | red: warnings, struck ideas, riso plate A |
| `--cool` | `#38BDF8` | sky: formulas, riso plate B |
| `--ok` | `#34D399` | emerald: recovery, adjustment |

## Motion signature (from the shotcraft recipe cards)
| Recipe | Used in | Rule |
|---|---|---|
| blur-slide | text reveals | y 0.38em + blur ~10% of font size + opacity share **one** progress and one `power4.out`; word groups 4f apart, 22f each |
| marker-underline-title | `t2.label.marker`, `t2.definition.strike` | tapered rough stroke, left to right in 10f, left-low right-high; draw 4–8f after the text has settled |
| riso-print-hits | `t1.thesis.riso-hit` | 8f ease-in slam; split into red + sky plates on the hit frame; damped shake; **hard** snap into register + 4f pulse. At most 1–2 per video |
| lead-word-zoom-assemble | `t1.quote.lead-zoom` | lead word 2.3x, slow push to 2.44x, shrink in 12f; following groups are pushed in (0.5em, 2f fade) |
| chip single-select | `t2.list.chip-select` | 1-frame grey press flash, 5f linear fill, sine bounce 0.04 over 9f; the unchosen chip drops to 20% but never moves |
| vertical-word-roll | `t2.label.word-roll` | reel eased 0.7·outQuint + 0.3·outBack over 16f; neighbours blur/fade by distance; accent only when settled; the answer stays hidden until the roll starts |

## Word groups
Slots that animate per word take groups separated by `|`, e.g. `Lựa chọn|phù hợp`. Group Vietnamese by meaning (2–3 syllables), never one syllable per span. Without `|` the whole slot is one group.

## Timing cues
Each card in `style.json` lists `cues`: seconds after the card starts where its key action fires (marker draw, slam hit, roll). Place the card so the cue lands on the spoken word from the transcript.

## What NOT to do
- No overlays over the face band (y 390–850) or the subtitle band (y 1360–1540). Tier2 cards sit from `--top-y` (148px).
- No `repeat: -1`, no `Math.random()`, no network fetches inside timelines.
- Do not use the riso hit more than twice in one video, and never on a card that already has a marker.
- Banned fonts: Inter, Roboto, Playfair Display, Syne.

## Credits
Motion recipes adapted from video-shotcraft (Apache-2.0, © 2026 Wei Yihao), re-implemented in GSAP. Vietnamese summary: `docs/shotcraft-the-cong-thuc-shot.md`.
