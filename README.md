# Neural Nexus

> **Intelligence, in orbit.** A little map for a very big idea.

Neural Nexus is a polished, responsive field guide for curious people exploring artificial intelligence. Follow an idea from its foundations through generative AI and neural networks to the open questions at the frontier. Then give a tiny neural network examples and watch its connections light up.

![Neural Nexus cover](public/assets/neural-nexus-cover.svg)

## Explore

- **Four learning pathways** — Foundations, Generative AI, Neural Networks, and The Frontier.
- **Interactive neural lab** — choose shapes and teach a miniature network through visual feedback.
- **Expandable field notes** — short, friendly introductions to weights, language model tokens, and responsible AI questions.
- **Responsive interface** — desktop and mobile layouts, with a one-click light appearance.
- **Zero runtime dependencies** — built with Node.js, native browser JavaScript, HTML, and CSS.

## Run locally

Install [Node.js 18 or newer](https://nodejs.org/), unzip the project, and open a terminal in its folder:

```bash
npm start
```

Open **http://localhost:4173**. To use another port:

```powershell
$env:PORT=3000; npm start
```

```bash
PORT=3000 npm start
```

## Project structure

```text
neural-nexus/
├── index.html              # App structure and content
├── styles.css              # Responsive visual system
├── app.js                  # Interactions and learning notes
├── server.js               # Small Node static-file server
├── package.json            # Start command and Node requirement
└── public/assets/
    ├── neural-nexus-cover.svg
    ├── preview-desktop.svg
    ├── preview-mobile.svg
    ├── demo-storyboard.svg
    └── favicon.svg
```

## Demo video

Open [`public/assets/demo-storyboard.svg`](public/assets/demo-storyboard.svg) for a shareable, animated demo storyboard, or use it as the recording plan for a screen capture of the live app. The storyboard is self-contained SVG and can be previewed in a browser.

## Repository media

- [Desktop interface preview](public/assets/preview-desktop.svg)
- [Mobile interface preview](public/assets/preview-mobile.svg)
- [Animated demo storyboard](public/assets/demo-storyboard.svg)

The interface loads Google Fonts when online and falls back to system fonts when offline. All artwork is original vector illustration.

## License

MIT. See [LICENSE](LICENSE).
