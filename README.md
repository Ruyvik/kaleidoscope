# Kaleidoscope

Interactive HTML5 Canvas kaleidoscope — draw symmetric patterns with your mouse or finger, watch the hue drift through the spectrum, and export your creation as a PNG.

No build step, no dependencies. A single self-contained `index.html`.

## Run it

Just open `index.html` in any modern browser:

```bash
# macOS / Linux
open index.html

# Windows
start index.html
```

Or serve it locally if you prefer:

```bash
python -m http.server 8000
# then visit http://localhost:8000
```

## Controls

| Control      | What it does                                                          |
| ------------ | --------------------------------------------------------------------- |
| **Mouse / touch** | Hold and drag to draw                                            |
| **Режим**    | `Кисть` — line strokes · `Заливка` — soft radial blobs                |
| **Симметрия**| Number of mirrored slices (4 / 6 / 8 / 12 / 16)                       |
| **Кисть**    | Brush thickness (1–40 px)                                             |
| **Цвет/сек** | How fast the hue cycles while you draw (0–200 °/s)                    |
| **Прозр.**   | Stroke opacity (10–100 %)                                             |
| **Отражение**| Adds a flipped mirror copy of each slice                              |
| **Очистить** | Clear the canvas                                                      |
| **Сохранить PNG** | Download the current canvas as a timestamped PNG file            |

### Keyboard shortcuts

- **Space** — clear the canvas
- **S** — save as PNG

## How it works

Each pointer move is reflected into _N_ rotated copies around the canvas centre, with an optional flipped pair for an extra mirror axis. The current hue drifts over time so strokes naturally trace a smooth gradient.

The canvas resizes to the full viewport and respects `devicePixelRatio` so output stays crisp on high-DPI screens.

## License

MIT
