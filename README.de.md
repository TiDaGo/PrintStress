# PrintStress

[English](README.md) · [Русский](README.ru.md) · **Deutsch** · [Italiano](README.it.md) · [Srpski](README.sr.md)

Hält das gedruckte Teil? PrintStress schätzt die Festigkeit von FDM-Drucken anhand des G-Codes und nicht anhand eines idealen Modells: mit den Wänden, der Füllung und den Schichten, die Ihr Drucker wirklich legt.

![PrintStress](docs/de/screenshot.png)

> **Die Berechnung ist grob und gilt für ideale Druckbedingungen.** Mit echten Brüchen wurde sie noch nicht verglichen. Ein echtes Teil kann schwächer sein. Verwenden Sie sie nicht dort, wo ein Bruch Menschen gefährdet.

## Was das Programm kann

- Liest G-Code von Anycubic, Orca, Bambu, Prusa und Cura sowie geslicte 3MF-Dateien
- Zeigt, bei welchem Gewicht das Teil bricht, wo seine Schwachstelle liegt und was nachgibt: die Linien, ihre Haftung aneinander oder die Schichten
- Berechnet Baugruppen: Teile mit Schrauben oder Kleber, Stangen, Hantelscheiben und Kugelhanteln; die Last geht von Teil zu Teil über
- Kennt PLA, PETG, ABS und ASA mit Feuchte, Düsen- und Betriebstemperatur
- Übernimmt eigene Kunststoffe aus zerbrochenen Proben
- Speichert die Baugruppe in einer Datei und den Bericht als PDF

## Download

**[Neueste Version](https://github.com/TiDaGo/PrintStress/releases/latest)**, kostenlos.

- `PrintStress-Setup-<Version>.exe`: Installationsprogramm, keine Administratorrechte nötig
- `PrintStress-<Version>.exe`: eine Datei, läuft ohne Installation

Windows 10 oder 11, 64 Bit, mit Microsoft Edge WebView2 (in Windows 11 enthalten, in Windows 10 meist durch Updates vorhanden).

Das Programm ist nicht signiert, daher kann Windows SmartScreen warnen: „Weitere Informationen → Trotzdem ausführen“. Die Datei lässt sich mit den Prüfsummen in `SHA256.txt` auf der Release-Seite vergleichen.

## Dokumentation

- [Bedienung](docs/de/guide.md)
- [Fragen und Antworten](docs/de/faq.md)
- [Neuerungen](docs/de/changelog.md)
- [Datenschutz](docs/de/privacy.md)
- [Lizenz](docs/de/license.md)

## Dem Projekt helfen

- **Ein gedrucktes Teil zerbrochen?** [Senden Sie das Gewicht](https://github.com/TiDaGo/PrintStress/issues/new?template=broken-part.yml): So wird die Berechnung überprüft.
- [Problem melden](https://github.com/TiDaGo/PrintStress/issues/new?template=problem.yml)
- [Autor unterstützen](https://boosty.to/krogosh/donate)
