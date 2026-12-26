# Prototypes: two new themes

Working versions of *letter matter* in colour and in black and white. Open any file in a browser; nothing needs to be installed. They load their fonts from Google Fonts.

**The layouts, themes and voice are now in the piece itself, `../index.html`.** `letter-matter.html` only forwards to it. The piece has three options at the bottom of the page:

- **layout:** paragraph (the piece as it was), scattered or column
- **theme:** blue, colour, or black and white
- **voice:** off, microphone, or with camera

It uses the sentences and the writing behind `[?]` from the piece in every layout. The address remembers the choice, so you can link to one look: `index.html?layout=scattered&theme=colour`.

Press **q** to go through all nine looks: each layout in blue, colour, and black and white. (So a typed `q` no longer drops a letter; a capital `Q` still does.)

## Speaking to it

Choose **[microphone]** and talk. Your words come up in the field (or in a cloud), in the italics of a touched letter, and fall instead of the page's. The holes stay shut under them while they land. After about two seconds of quiet the page fills the rest with sentences from its own grammar; start talking again and it stops. Petals sometimes repeat something you said.

**[with camera]** is extra: your words fall where you are, and moving makes wind for the plants.

- It works in every layout and theme, and `q` takes it along. To link to it: `index.html?voice=microphone` or `?voice=camera`.
- It needs Chrome, Edge or Safari. Serve the folder (`python3 -m http.server 8000`) or use the published site: opened as a plain file, the browser may ask for the microphone again and again.
- The browser turns the speech into text, in the browser's own language. Chrome sends the sound to Google for this. The camera picture is only compared with the one before it, on the page, and is neither kept nor sent.
- In the paragraph layout, letters that landed on the page are remembered in this browser, as before. [begin again] clears them.

To change it, look for `VOICE` in `../index.html`: `QUIET` is how long the page waits, and each layout has a `say` that decides how a word falls.

Earlier versions, one look per file:

| File | What it is |
| --- | --- |
| `original-colour.html`, `original-black-and-white.html` | The paragraph layout in the new themes |
| `scattered-colour.html`, `scattered-black-and-white.html` | Sentences spread over the page, clouds, plants that end in long strokes of writing |
| `column-black-and-white.html` | One plain column of larger text that drains through holes |

The scattered and column files have garden sentences of their own (`GRAMMAR`) and a short text behind `[?]`.

## Changing it

In `../index.html`, the themes are at the top, then comes the paragraph layout, then the two new ones. The sentences are in `GRAMMAR`, once for the paragraph and once for the new layouts.
