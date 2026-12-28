# Page Manager

A plugin for [ProCraft](https://github.com/bearcraft-studios/procraft): the pages of a stack
numbered as they are made, and a side panel that shows a stack's pages.

- **Number new pages** — a new artwork saved into a stack is named `001`, `002`, ... one past the
  highest number the stack's pages have, instead of Untitled. A page you had named, a page out in
  the gallery on its own, and every save after the first keep their names. Nothing is ever renamed
  again.
- **Page panel** — Actions › Canvas tab › *Page panel*. The panel opens at the right of the screen
  and shows a stack as a gallery of thumbnails: tap to pick one, tap again to see it on its own,
  and move it up and down with the buttons under the grid. The panel's order is the plugin's own —
  moving a page changes the panel, and nothing else: no file is renamed, and the gallery's own
  order is left where it is. Drag the panel's left edge to make it wider or narrower — it is always
  as tall as it can be — and the slider to size the thumbnails; both are kept.

Pages taken away, and ones moved into or out of a stack by hand, are followed the next time the
gallery is read.

## Building

```sh
rustup target add wasm32-unknown-unknown
python tools/pack_plugin_v2.py page-manager --out dist
```

## Notes and limits

- A page is numbered at its **first save** — an artwork the gallery doesn't have yet has no name
  of its own to change before then. (Saving as you paint, the number lands seconds after the
  first stroke.)
- The panel's thumbnails come from each page's package, written into the plugin's own folder and
  unpacked there; the first look at a stack takes a moment, after that the pictures are kept.
- One plugin panel shows at a time: opening the page panel closes another plugin's open panel, as
  any plugin's does.
