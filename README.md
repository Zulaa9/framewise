<p align="center">
  <img src="extension/screenshots/logo.png" alt="Framewise logo" width="120">
</p>

<h1 align="center">Framewise</h1>

Framewise is a Manifest V3 browser extension for controlling any HTML5 `<video>` with frame-level precision: frame-by-frame stepping, playback speed, volume beyond 100%, screenshots and clips, and fully custom keyboard shortcuts.

**[framewise.zula.dev](https://framewise.zula.dev)** · [Chrome Web Store](https://chromewebstore.google.com/detail/framewise/mkpljcojmhhmkpamcdecnmjbndbabfae) · [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/framewise/ppfmagbmfpeldadpbhbknlffhfnnhgee) · [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/framewise/)

| Popup on YouTube | Shortcuts (Options) | Volume amplification (Options) |
| --- | --- | --- |
| ![Framewise popup over a YouTube video](extension/screenshots/popup.jpg) | ![Keyboard shortcuts page in Options](extension/screenshots/options-shortcuts.jpg) | ![Volume amplification controls in Options](extension/screenshots/options-volume.jpg) |

## Repository layout

| Folder | What it is | Docs |
| --- | --- | --- |
| [`extension/`](extension/README.md) | The browser extension (the package published to the stores), its tests and packaging script | [extension/README.md](extension/README.md) |
| [`web/`](web/README.md) | The product site at framewise.zula.dev (Astro + Tailwind, deployed by Cloudflare Pages from `web/`) | [web/README.md](web/README.md) |

Both keep their full history: the site used to live in `Zulaa9/framewise-web`, now archived.

### Common commands

```bash
# Extension: tests and store package (dist/framewise-<version>.zip)
cd extension/tests && npm install && npm test && npm run pack

# Website: local server and production build
cd web && npm install && npm run dev
cd web && npm run build
```

## License

MIT — see [LICENSE](LICENSE).
