<h3 align="left"><img src="assets/glint.png" width="48" height="48" alt="Логотип Glint" align="absmiddle" /> Glint</h3>

<p align="left">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4" alt="windows" />
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="license" />
</p>

<p align="left">
  <a href="README.md">English</a> · <b>Русский</b>
</p>

Распознавание и перевод текста с экрана прямо из системного трея Windows.

## Возможности

### Распознавание

- **Любой текст на экране**: картинки, видео, игры, удалённый рабочий стол, PDF с запретом копирования.
- **Распознавание** через Paddle OCR (офлайн и бесплатно; латиница и кириллица встроены, движок сам выбирает модель под текст, а греческий, арабский, корейский, китайский и японский — отдельный необязательный пакет), либо vision-модель от Gemini, Mistral, Groq или Polza AI.

### Перевод

- **Перевод в один клик** через ИИ-модель, Google Translate (без ключа), DeepL или Microsoft Translator.

## Как пользоваться

1. Нажми **Ctrl+Alt+S** и выдели текст.
2. Распознанный текст появится в карточке и скопируется в буфер обмена.
3. **Translate** показывает перевод, **Open** открывает ссылку из текста.

Paddle OCR при первом включении скачивает файлы моделей (около 20 МБ для встроенных латиницы и кириллицы и ещё ~44 МБ за необязательный пакет остальных языков)

## API-ключи

Один ключ провайдера работает и для распознавания, и для перевода. Вставь его на странице **API Keys** в настройках.

| Провайдер                        | Где взять ключ                                                                  |
| -------------------------------- | ------------------------------------------------------------------------------- |
| Google Gemini                    | [aistudio.google.com/apikey](https://aistudio.google.com/apikey)                |
| Mistral AI                       | [console.mistral.ai/api-keys](https://console.mistral.ai/api-keys)              |
| Groq                             | [console.groq.com/keys](https://console.groq.com/keys)                          |
| Polza AI                         | [polza.ai/dashboard/api-keys](https://polza.ai/dashboard/api-keys)              |
| Google Translate (необязательно) | [Google Cloud console](https://console.cloud.google.com), Cloud Translation API |
| DeepL                            | [deepl.com/your-account/keys](https://www.deepl.com/your-account/keys)          |
| Microsoft Translator             | [портал Azure](https://portal.azure.com), ресурс Translator                     |

## Сборка

Нужны stable Rust с тулчейном MSVC и Windows SDK.

```bash
cargo build --release
```

Установщик собирает [workflow Build](.github/workflows/build.yml) с помощью WiX.

При разработке этого программного обеспечения использовались ИИ-инструменты.

## Скриншот

<p align="left">
  <img src="docs/settings.png" width="720" alt="Настройки Glint" />
</p>

## Лицензия

[MIT](LICENSE). Иконки: [Lucide](https://lucide.dev) (лицензия ISC).
