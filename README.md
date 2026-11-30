<h3 align="left"><img src="assets/glint.png" width="48" height="48" alt="Glint logo" align="absmiddle" /> Glint</h3>

<p align="left">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4" alt="windows" />
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="license" />
</p>

<p align="left">
  <b>English</b> · <a href="README.ru.md">Русский</a>
</p>

Screen OCR and translation from the Windows system tray.

## Features

### Recognition

- **Any text on screen**: images, videos, games, remote desktops, PDFs that block copying.
- **Recognition** with Paddle OCR (offline and free; Latin and Cyrillic come built in and the engine picks the model that reads the crop, with one optional pack for Greek, Arabic, Korean, Chinese and Japanese), or a vision model from Gemini, Mistral, Groq or Polza AI.

### Translation

- **One-click translation** with an AI model, Google Translate (no key needed), DeepL or Microsoft Translator.

## Using it

1. Press **Ctrl+Alt+S** and drag over the text.
2. The recognized text appears in a card and is copied to the clipboard.
3. **Translate** shows the translation, **Open** opens a link found in the text.

Paddle OCR downloads its model files (about 20 MB for the built-in Latin and Cyrillic, plus an optional ~44 MB pack of the other languages) on first use

## API keys

One key per provider serves both recognition and translation. Paste it on the **API Keys** page of the settings.

| Provider                    | Where to get a key                                                              |
| --------------------------- | ------------------------------------------------------------------------------- |
| Google Gemini               | [aistudio.google.com/apikey](https://aistudio.google.com/apikey)                |
| Mistral AI                  | [console.mistral.ai/api-keys](https://console.mistral.ai/api-keys)              |
| Groq                        | [console.groq.com/keys](https://console.groq.com/keys)                          |
| Polza AI                    | [polza.ai/dashboard/api-keys](https://polza.ai/dashboard/api-keys)              |
| Google Translate (optional) | [Google Cloud console](https://console.cloud.google.com), Cloud Translation API |
| DeepL                       | [deepl.com/your-account/keys](https://www.deepl.com/your-account/keys)          |
| Microsoft Translator        | [Azure portal](https://portal.azure.com), a Translator resource                 |

## Building

Requires stable Rust with the MSVC toolchain and the Windows SDK.

```bash
cargo build --release
```

The installer is built by the [Build workflow](.github/workflows/build.yml) with WiX.

AI tools were used in the development of this software.

## Screenshot

<p align="left">
  <img src="docs/settings.png" width="720" alt="Glint settings" />
</p>

## License

[MIT](LICENSE). Icons: [Lucide](https://lucide.dev) (ISC license).
