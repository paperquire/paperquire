<h1 align="center">
  <img src="https://avatars.githubusercontent.com/u/294675652?v=4" width="80" alt="PaperQuire logo" />
  <br/>
  PaperQuire
</h1>

<p align="center">
  <strong>Markdown to beautiful, on-brand PDFs. Offline, local-first.</strong>
</p>

<p align="center">
  <a href="https://paperquire.com">Website</a> &nbsp;&bull;&nbsp;
  <a href="https://paperquire.com/docs/">Docs</a> &nbsp;&bull;&nbsp;
  <a href="https://paperquire.com/changelog.html">Changelog</a> &nbsp;&bull;&nbsp;
  <a href="https://github.com/paperquire/releases/releases/latest">Download</a>
</p>

---

Write in Markdown, export polished documents. PaperQuire is a desktop app that turns your `.md` files into print-ready PDFs, DOCX, and HTML with professional templates and consistent branding.

### Features

- **Live Preview** &mdash; See your document exactly as it will export
- **Professional Templates** &mdash; Executive reports, technical designs, project plans, and more
- **PDF / DOCX / HTML Export** &mdash; One document, every format
- **CLI** &mdash; `paperquire render`, `paperquire batch`, and full terminal workflow
- **AI Assist** &mdash; Bring your own API key for formatting, summarization, and diagram generation
- **Plugins** &mdash; Obsidian callouts, emoji shortcodes, auto-links, and more
- **100% Offline** &mdash; No cloud, no account, no data ever uploaded

### Download

Available for **macOS**, **Windows**, and **Linux**.

| Platform | Download |
|---|---|
| macOS (Apple Silicon) | [PaperQuire-0.2.0-arm64.dmg](https://github.com/paperquire/releases/releases/latest) |
| Windows (x64) | [PaperQuire.Setup.0.2.0.exe](https://github.com/paperquire/releases/releases/latest) |
| Linux | [AppImage](https://github.com/paperquire/releases/releases/latest) / [.deb](https://github.com/paperquire/releases/releases/latest) |

**Homebrew (macOS):**

```bash
brew tap paperquire/paperquire
brew install --cask paperquire
```

### CLI Quick Start

```bash
paperquire report.md                              # render to PDF
paperquire report.md -o dist/report.pdf -t corporate   # custom output + template
paperquire batch ./docs -o ./out                   # batch render a directory
paperquire templates list                          # list available templates
```

See the full [CLI Reference](https://paperquire.com/docs/cli.html).

### Community Templates

Browse and share document templates in the [templates repo](https://github.com/paperquire/templates). Submit your own via pull request.

### Links

- [paperquire.com](https://paperquire.com)
- [Documentation](https://paperquire.com/docs/)
- [Community Templates](https://github.com/paperquire/templates)
- [Pricing](https://paperquire.com/pricing.html)
- [Blog](https://paperquire.com/blog/)
