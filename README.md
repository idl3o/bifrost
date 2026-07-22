<p align="center">
  <img src="banner.svg" alt="Bifröst over the Aegean — an animated banner: an aurora over the Aegean, a Norse longship, a Doric temple, ravens and a meander-ringed moon" width="100%">
</p>

# Bifröst over the Aegean

*An ambient animation where the Norse North meets the Greek Peloponnese.*

> The banner above is a self-animating SVG (CSS + SMIL, no JavaScript). For the full interactive canvas version, see the **[live site](https://idl3o.github.io/bifrost/)**.

A self-contained HTML canvas piece — one file, no dependencies, no build step. Open `index.html` in any browser, or view it live via GitHub Pages.

**Live:** https://idl3o.github.io/bifrost/

## The scene

A single looping night-seascape that weaves two mythic worlds together:

**Norse**
- A drifting **aurora** — Bifröst, the rainbow bridge — in teal, green and violet curtains
- A **longship** on the near shore: dragon-prow spirals, a runed sail, a row of shields, gently bobbing
- **Huginn & Muninn**, two ravens, crossing the sky
- **Twisted-cord** knotwork down the left and right borders

**Peloponnese**
- A **Doric temple** on the far headland — fluted columns, architrave, pediment
- The **wine-dark Aegean** below, with a moon-glint reflection and wave shimmer
- **Greek-key (meander)** borders top and bottom, and a rotating meander ring around the moon
- A marble-and-gold palette against night indigo, titled in both runes and Greek

## Run it

Just open the file — there is nothing to install.

```bash
git clone https://github.com/idl3o/bifrost.git
cd bifrost
# open index.html in a browser, or serve the folder:
python -m http.server
```

## Details

- Pure `<canvas>` + a single `requestAnimationFrame` loop; everything is drawn procedurally.
- Responsive to any size, and honours `prefers-reduced-motion` by settling on a single composed frame.
- Deliberately single-theme: it is a night piece.

---

Built by [S. Lavi](https://github.com/idl3o) · [@modsias](https://x.com/modsias) — released under the [MIT Licence](LICENSE).
