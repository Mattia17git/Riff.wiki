# Translations

Riff and its README are available in 12 languages:

| Language | App file | README |
|:--|:--|:--|
| English | `en.lproj` | [README.md](https://github.com/Mattia17git/Riff/blob/main/README.md) |
| Italiano | `it.lproj` | [README.it.md](https://github.com/Mattia17git/Riff/blob/main/docs/i18n/README.it.md) |
| Español | `es.lproj` | [README.es.md](https://github.com/Mattia17git/Riff/blob/main/docs/i18n/README.es.md) |
| Français | `fr.lproj` | [README.fr.md](https://github.com/Mattia17git/Riff/blob/main/docs/i18n/README.fr.md) |
| Deutsch | `de.lproj` | [README.de.md](https://github.com/Mattia17git/Riff/blob/main/docs/i18n/README.de.md) |
| Português | `pt.lproj` | [README.pt.md](https://github.com/Mattia17git/Riff/blob/main/docs/i18n/README.pt.md) |
| Русский | `ru.lproj` | [README.ru.md](https://github.com/Mattia17git/Riff/blob/main/docs/i18n/README.ru.md) |
| 简体中文 | `zh-Hans.lproj` | [README.zh-CN.md](https://github.com/Mattia17git/Riff/blob/main/docs/i18n/README.zh-CN.md) |
| 日本語 | `ja.lproj` | [README.ja.md](https://github.com/Mattia17git/Riff/blob/main/docs/i18n/README.ja.md) |
| 한국어 | `ko.lproj` | [README.ko.md](https://github.com/Mattia17git/Riff/blob/main/docs/i18n/README.ko.md) |
| हिन्दी | `hi.lproj` | [README.hi.md](https://github.com/Mattia17git/Riff/blob/main/docs/i18n/README.hi.md) |
| العربية | `ar.lproj` | [README.ar.md](https://github.com/Mattia17git/Riff/blob/main/docs/i18n/README.ar.md) |

Arabic switches the whole app to right-to-left.

## Changing the language

On the welcome screen, or in **Settings → Language**. The change is immediate and doesn't follow the iPhone's language.

## Fixing a translation

The texts are in `Riff/Resources/Localization/<language>.lproj/Localizable.strings`, one line per text. The Android app reads the same files, so a fix applies to both:

```
"tuner.inTune" = "In tune";
```

Change the text on the right, keep the key on the left and any `%@` or `%d` placeholders.

## Adding a language

1. Copy `en.lproj` to a new folder named after the language code, like `pl.lproj`.
2. Translate every value.
3. Add the language to the `AppLanguage` enum in `Riff/Core/Localization/Localizer.swift` with its name and flag.
4. Add the code to `CFBundleLocalizations` in `Riff/Resources/Info.plist`.
5. Open a pull request.

When you add a new text to the app, add its key to all 12 files. Missing keys fall back to English.
