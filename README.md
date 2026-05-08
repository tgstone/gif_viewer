<!-- Improved compatibility of back to top link: See: https://github.com/othneildrew/Best-README-Template/pull/73 -->
<a id="readme-top"></a>

<!-- PROJECT SHIELDS -->
[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]

<!-- PROJECT LOGO -->
<br />
<div align="center">
  <h3 align="center">Scientific GIF Viewer</h3>

  <p align="center">
    A single-file browser app for viewing animated GIF sequences designed for satellite imagery time series. 
    <br />
    <a href="https://github.com/tgstone/gif_viewer"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <a href="https://github.com/tgstone/gif_viewer/issues/new?labels=bug&template=bug-report---.md">Report Bug</a>
    &middot;
    <a href="https://github.com/tgstone/gif_viewer/issues/new?labels=enhancement&template=feature-request---.md">Request Feature</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->
## About The Project

The Satellite GIF Viewer is a lightweight, zero-dependency browser tool for exploring animated GIF time sequences — particularly satellite imagery. It decodes GIFs frame-by-frame with full disposal-type support, giving accurate playback of complex multi-frame sequences that standard `<img>` tags handle poorly.

Key capabilities:
* Frame-accurate playback with configurable speed (0.25× – 4×)
* Scrubber for jumping to any frame by index
* Mouse-wheel zoom (10% – 2000%) centered on cursor, with click-and-drag pan
* Toggle between smooth (bilinear) and sharp (pixelated) canvas rendering
* Drag-and-drop GIF loading — no server required

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Built With

* [![HTML5][HTML5-badge]][HTML5-url]
* [![JavaScript][JavaScript-badge]][JavaScript-url]
* [![gifuct-js][gifuct-badge]][gifuct-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- GETTING STARTED -->
## Getting Started

No build step or package manager needed. The entire app is a single HTML file plus one bundled JS dependency.

### Prerequisites

A modern web browser with support for:
- Canvas 2D API
- `requestAnimationFrame`
- `ResizeObserver`
- Pointer Events

Supported browsers: Chrome, Firefox, Safari, Edge (current versions).

### Installation

#### gifuct-js

Ensure that gifuct-js is installed. To install the package




1. Clone the repository
   ```sh
   git clone https://github.com/tgstone/gif_viewer.git
   ```
2. Install 'gifuct-js' on your computer
```
npm install gifuct-js
```
3. Ensure `gifuct-js.bundle.js` is in the same directory as `index.html` 
4. Open `index.html` directly in your browser — no server required.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- USAGE -->
## Usage

**Load a GIF** — click "Open GIF" in the header or drag and drop any `.gif` file onto the window.

**Playback controls**

| Control | Action |
|---------|--------|
| Play/Pause button | Toggle playback |
| `Space` | Play / pause |
| `←` / `→` arrow keys | Step back / forward one frame |
| Scrubber | Drag to jump to any frame |
| Speed selector | Set playback speed: 0.25×, 0.5×, 1×, 2×, 4× |

**Zoom & pan**

| Control | Action |
|---------|--------|
| Mouse wheel | Zoom in/out centered on cursor |
| `+` / `=` | Zoom in (centered on viewport) |
| `-` / `_` | Zoom out (centered on viewport) |
| `0` | Reset zoom and pan to fit |
| Click & drag | Pan the image |

**Rendering toggle** — the Smooth/Sharp button switches between bilinear interpolation (smooth) and nearest-neighbor (sharp/pixelated) rendering. Use Sharp to inspect individual pixels in high-zoom satellite imagery.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ROADMAP -->
## Roadmap

- [x] Frame-accurate GIF playback with disposal-type support
- [x] Scrubber and speed controls
- [x] Zoom and pan
- [x] Smooth/sharp rendering toggle
- [x] Drag-and-drop loading
- [ ] Export individual frames as PNG
- [ ] Annotate frames (labels, timestamps)
- [ ] Side-by-side comparison of two GIFs

See the [open issues](https://github.com/tgstone/gif_viewer/issues) for a full list of proposed features and known issues.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTRIBUTING -->
## Contributing

Contributions are welcome. If you have a suggestion or bug fix, please fork the repo and open a pull request, or open an issue with the tag `enhancement` or `bug`.

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- LICENSE -->
## License

Distributed under the MIT License. See `LICENSE` for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTACT -->
## Contact

T. Stone — thstone@ucsd.edu

Project Link: [https://github.com/tgstone/gif_viewer](https://github.com/tgstone/gif_viewer)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- ACKNOWLEDGMENTS -->
## Acknowledgments

* [gifuct-js](https://github.com/matt-way/gifuct-js) — GIF parser and frame decompressor
* [Best-README-Template](https://github.com/othneildrew/Best-README-Template) — README structure
* [Img Shields](https://shields.io) — badge generation

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->
[contributors-shield]: https://img.shields.io/github/contributors/tgstone/gif_viewer.svg?style=for-the-badge
[contributors-url]: https://github.com/tgstone/gif_viewer/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/tgstone/gif_viewer.svg?style=for-the-badge
[forks-url]: https://github.com/tgstone/gif_viewer/network/members
[stars-shield]: https://img.shields.io/github/stars/tgstone/gif_viewer.svg?style=for-the-badge
[stars-url]: https://github.com/tgstone/gif_viewer/stargazers
[issues-shield]: https://img.shields.io/github/issues/tgstone/gif_viewer.svg?style=for-the-badge
[issues-url]: https://github.com/tgstone/gif_viewer/issues
[HTML5-badge]: https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white
[HTML5-url]: https://developer.mozilla.org/en-US/docs/Web/HTML
[JavaScript-badge]: https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black
[JavaScript-url]: https://developer.mozilla.org/en-US/docs/Web/JavaScript
[gifuct-badge]: https://img.shields.io/badge/gifuct--js-333333?style=for-the-badge
[gifuct-url]: https://github.com/matt-way/gifuct-js
