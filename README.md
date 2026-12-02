# letter matter

[susie sy li](https://susiesyli.com), 2026

An inscription comes loose. Its letters fall through holes, collect in a heap, and take root...

![letter matter, running: rain from the field catches in a tree, the paragraph drains through its holes, and a handful from the heap is planted](media/letter-matter.webp)

| The piece | The writing (open it with `[?]`) |
| --- | --- |
| ![The paragraph draining into a heap, with typed trees beside it](media/piece.jpg) | ![The writing view, laid over the piece](media/writing.jpg) |

## How to handle it

- Press the field at the top to make it rain.
- Click the text to open a hole. Drag across it to tear it.
- Press and hold just below a hole to plug it.
- Scoop up the heap. Release it over the text to pour it back, or near the bottom to plant it.
- Click a tree to shake a petal loose.
- Sweep the cursor quickly to blow the heap. Type to drop in letters of your own.

Left alone, the page keeps the cycle going. Sound is off by default. Best experienced on a desktop with a mouse.

## Run it

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

Then visit <http://localhost:8000/>. Add `#read` to the address to open the writing directly. The page loads its fonts from Google Fonts.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The piece. `[?]` opens the writing about it. |
| `hourglass.html` | A quieter variant without the field and petals, generated from `index.html`. |
| `docs.html` | Working notes on the prototypes below. |
| `field.html`, `running-away.html`, `forsythia.html`, `loves-me.html` | Earlier studies of text as material. |
| `archive/` | An earlier sketch. |
| `media/` | The images in this README. |

The trees follow Mary Ellen Solt's *Forsythia* (1966): strands of letters thinning into dots and dashes.
