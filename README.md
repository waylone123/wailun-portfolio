# WaiLun · Waterdrop

**[View live portfolio](https://profile-of.soowailun0709.workers.dev/)** · [简体中文](README.zh-CN.md) · [GitHub profile](https://github.com/waylone123)

I’m Soo Wai Lun. I built this portfolio around a single water drop. Scroll and watch it turn into a sun, frame a research notebook, then open a window onto a small planet.

## Try it

Open `index.html` in a browser with JavaScript and WebGL enabled. No build step or package installation is needed. If you prefer a local server, run `python -m http.server 8000 --bind 127.0.0.1` in the project folder and open [localhost](http://127.0.0.1:8000/).

- Drag or tap the planet on the home screen. Use the navigation bar to jump between scenes, or swipe vertically on a phone.
- Visit [Paper Den](https://github.com/waylone123/paper-den) for the research tool. The portfolio shows a filter interaction demo.
- Choose **Play Stardust** to run the [game](https://github.com/waylone123/star-dust) inside the page.
- In **Little Planet**, drag to rotate the globe and tap the ground to walk. Find six water drops, then try changing the time of day.
- In **Lab**, merge or split drops, then switch to particles. Use **中** or **EN** to change languages.

## How it works

The nine sections share a WebGL scene. Shaders bend the background and lettering around the drop. JavaScript springs control its motion and Canvas 2D draws text and splash effects. The font and game are embedded in the HTML. Little Planet stores collection progress in the browser.

## Reuse

Read [the project terms](LICENSE.md) before reusing the code or artwork. The bundled font and Three.js have [separate licenses](THIRD-PARTY-NOTICES.txt).
