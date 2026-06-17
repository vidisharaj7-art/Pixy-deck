# Pixy — Pitch Deck

Interactive HTML pitch deck for **Pixy Sarees**.
Built as a single-file deck (`pixy-deck.html`) with embedded CSS, SVG illustrations, and JavaScript interactivity. All imagery sits alongside the file in this folder and is referenced via relative paths.

## How to open

Open `pixy-deck.html` in any modern browser (Chrome, Safari, Firefox). No build step, no server.

```bash
open pixy-deck.html
```

## Navigation

| Action | Trigger |
|---|---|
| Next slide | `→` · `↓` · `Space` · scroll · click next-arrow |
| Previous slide | `←` · `↑` · `Page Up` · click prev-arrow |
| Jump to slide | Click any dot in the bottom navigation |
| First / last slide | `Home` / `End` |
| Restart | "Begin again" button on the brand finale |

## Deck order

1. **Memory montage** — *"Close your eyes for a second…"* Four floating chat-bubble callouts over four memory images (mother, grandmother + Draupadi, teacher, Sridevi).
2. **It Evolved. It Endured.** — how the saree adapted but kept its essence.
3. **Why Choose Pixy? / Because Craft Was Being Forgotten** — interactive India map with 8 craft regions auto-cycling.
4. **More Choice. Better Value. Direct Craft.** — auto-rotating saree slideshow (10 photos, 1.5s each) + three numbered USPs.
5. **It's Not Just How You Look. It's How You Feel.** — confidence, identity, expression.
6. **Global. Cultural. Connected.** — five customer segments.
7. **Pixy is already travelling.** — global destinations (California, Melbourne, New York, China, Costa Rica).
8. **Pixy gives…** — advisors and industry minds backing the brand.
9. **Brand finale** — *Not Just Worn. Remembered.*
10. **Follow our socials** — Instagram QR + handle + worldwide shipping.

## Brand system

- **Palette**: deep magenta `#C0295C`, deep forest green `#1E5C3A`, gold `#D4A017`, terracotta `#C8632A`, cream `#F5F0E8`, dark forest text `#1A3A2A`.
- **Type**: Playfair Display (titles only) · DM Sans (everything else).
- **Logo**: `Pixy_Logo_kit-02.png` — appears top-left of every slide via mix-blend-mode for cross-background visibility.

## Files

| File | Use |
|---|---|
| `pixy-deck.html` | The deck. Single file, self-contained. |
| `Pixy_Logo_kit-02.png` | Brand wordmark. |
| `map.png` | India outline with pre-drawn pin dots (slide 3). |
| `slide 1- top right.png`, `slide 1- bottom left.png` | Memory montage frames. |
| `Sridevi.webp`, `draupadi.jpg` | Memory frames 2 and 4. |
| `slide 2.png`, `slide 5.png`, `slide 6.png`, `slide 7.png` | Per-slide hero photos. |
| `image 1/2/3.png` + `WhatsApp Image *.jpeg` | Slideshow rotation (10 sarees, slide 4). |
| `slide 9- scanner.png`, `slide 9 socials.jpeg` | Instagram QR + profile screenshot (final slide). |

## License

All deck content, copy, and imagery are property of Pixy Sarees. The HTML/CSS scaffolding is shared with Pixy for their use.
