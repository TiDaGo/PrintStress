# PrintStress

**English** · [Русский](README.ru.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · [Srpski](README.sr.md)

Will a printed part hold? PrintStress estimates the strength of FDM prints from their G-code, not from an ideal model: with the walls, the infill and the layers your printer will really lay down.

![PrintStress](docs/en/screenshot.png)

> **The calculation is rough, for ideal print conditions.** It has not yet been compared with real breakage. A real part may be weaker. Do not use it where a failure is dangerous to people.

## What it does

- Reads G-code from Anycubic, Orca, Bambu, Prusa and Cura, and sliced 3MF files
- Shows the weight at which the part will break, its weak point, and what gives way: the lines, the bond between them, or the layers
- Calculates assemblies: parts on screws or glue, bars, plates and kettlebells; the load passes from part to part
- Knows PLA, PETG, ABS and ASA, with moisture, nozzle temperature and working temperature
- Takes your own plastics from samples you have broken
- Saves the assembly to a file and the report to PDF

## Download

**[Latest version](https://github.com/TiDaGo/PrintStress/releases/latest)**, free of charge.

- `PrintStress-Setup-<version>.exe`: installer, no administrator rights needed
- `PrintStress-<version>.exe`: one file, runs without installation

Windows 10 or 11, 64-bit, with Microsoft Edge WebView2 (Windows 11 has it, Windows 10 usually gets it with updates).

The program is not signed, so Windows SmartScreen may warn you: *More info → Run anyway*. You can compare the file with the checksums in `SHA256.txt` of the release.

## Documentation

- [How to use it](docs/en/guide.md)
- [Questions and answers](docs/en/faq.md)
- [What's new](docs/en/changelog.md)
- [Privacy](docs/en/privacy.md)
- [License](docs/en/license.md)

## Help the project

- **Broke a printed part?** [Send the weight](https://github.com/TiDaGo/PrintStress/issues/new?template=broken-part.yml): this is how the calculation gets checked.
- [Report a problem](https://github.com/TiDaGo/PrintStress/issues/new?template=problem.yml)
- [Support the author](https://boosty.to/krogosh/donate)
