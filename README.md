# Ridgefall

**[▶ Play: https://davidsandyofficial.com/app/wingsuit/](https://davidsandyofficial.com/app/wingsuit/)**

[![License: MIT](https://img.shields.io/github/license/davidsandyofficial/ridgefall)](LICENSE) [![Live demo](https://img.shields.io/badge/demo-play%20live-brightgreen)](https://davidsandyofficial.com/app/wingsuit/) [![Site](https://img.shields.io/badge/site-davidsandyofficial.com-1f6feb)](https://davidsandyofficial.com/)

Part of [davidsandyofficial.com](https://davidsandyofficial.com/) · [more free browser games](https://davidsandyofficial.com/app/)

Ridgefall is a 3D wingsuit flight game. Dive down a 2.8 km alpine course and clear 7 of 10 rings. Colored ring centers give you power-ups such as Shield, Boost and Double points, and you can pick Practice, Sport or Expert.

The game is a single `index.html` file with its own WebGL renderer and generated geometry.

## Controls

- `←` `→` bank, `↑` lift, `↓` dive
- `Q` `E` roll, `Space` backflip, `F` front flip
- `C` camera, `R` retry, `Esc` pause
- Touch controls appear on phones and tablets.

## Run it locally

```bash
git clone https://github.com/davidsandyofficial/ridgefall.git
cd ridgefall
python3 -m http.server 8000
```

Then open http://localhost:8000/.

## Attribution & Embedding

If you host, fork, or embed this game, please keep the visible attribution link to the original live page on my site. When you embed it in an iframe, add this credit below the iframe:

```html
<p><a href="https://davidsandyofficial.com/app/wingsuit/">Ridgefall</a> by David Sandy, originally published on <a href="https://davidsandyofficial.com/">davidsandyofficial.com</a>.</p>
```

## License

MIT. See [LICENSE](LICENSE).
