# wee trip simulation

> **AI Disclosure:** This project and its code were created with AI assistance (Gemini).

**[Access the website](https://codedwithai.github.io/Wee-Trip-Simulation/)**

A "Wee" trip simulator set in an interactive 360° forest environment built with **Three.js**, the **Web Audio API**, and GLSL post-processing shaders, scaling sensory effects across 7 levels (**Wee Level 1** through **Wee Level 7**).

## Features

- **360° Viewer:** Inverted sphere with an equirectangular forest texture (`forest.jpg`), drag-to-look rotation, and scroll zooming.
- **Wee Level Scale (1–7):** Persisted in `localStorage` (`ghostingNivel`), tuning the overall intensity of the "Wee" trip simulation.
- **Echo Ghosting:** Secondary canvas frame history with decay and additive compositing.
- **Dolly Pulse:** Sinusoidal FOV oscillation to simulate camera breathing and depth shifts.
- **Recoil & Flicker:** Subtle counter-impulses and short micro-jitters while dragging.
- **Swirl Shader:** Logarithmic spiral distortion around the edges while preserving the scene's base brightness.
- **Procedural Audio (Web Audio API):** Synthesized wind, leaves, water, and bird calls with low-pass filtering, reverb, delay/echo, and level-based audio locks.
- **Auto Localization:** Detects the browser language (`pt`, `en`, `ja`, `zh`, `es`, `fr`, `de`, `ko`) with a manual selector saved to `ghostingLanguage`.

## Project Structure

```text
.
├── index.html      # Complete app (CSS, Three.js, shaders, audio, and i18n)
├── forest.jpg      # 360° equirectangular forest texture (not included by default)
└── README.md
```

---

## License

📜⚖️ **MIT License** — Feel free to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of this code!

Yes, a Brazilian vibe-coded this 🇧🇷
