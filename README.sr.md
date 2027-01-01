# PrintStress

[English](README.md) · [Русский](README.ru.md) · [Deutsch](README.de.md) · [Italiano](README.it.md) · **Srpski**

Hoće li odštampani deo izdržati? PrintStress procenjuje čvrstoću FDM delova po G-code-u, a ne po idealnom modelu: sa zidovima, ispunom i slojevima koje će štampač zaista naneti.

![PrintStress](docs/sr/screenshot.png)

> **Proračun je grub, za idealne uslove štampe.** Još nije upoređen sa stvarnim lomovima. Stvarni deo može biti slabiji. Ne koristite ga tamo gde je lom opasan za ljude.

## Šta ume

- Čita G-code iz programa Anycubic, Orca, Bambu, Prusa i Cura, kao i 3MF datoteke obrađene u slajseru
- Pokazuje pri kojoj težini će se deo slomiti, gde mu je slabo mesto i šta popušta: same linije, njihov spoj ili slojevi
- Računa sklopove: delove na zavrtnjima ili lepku, šipke, diskove i girje; opterećenje se prenosi sa dela na deo
- Poznaje PLA, PETG, ABS i ASA, uz vlagu, temperaturu mlaznice i radnu temperaturu
- Prihvata vaše plastike prema slomljenim uzorcima
- Čuva sklop u datoteku, a izveštaj u PDF

## Preuzimanje

**[Najnovija verzija](https://github.com/TiDaGo/PrintStress/releases/latest)**, besplatno.

- `PrintStress-Setup-<verzija>.exe`: instalacioni program, administratorska prava nisu potrebna
- `PrintStress-<verzija>.exe`: jedna datoteka, radi bez instalacije

Windows 10 ili 11, 64-bitni, sa komponentom Microsoft Edge WebView2 (Windows 11 je ima, u Windows 10 obično stiže sa ažuriranjima).

Program nije potpisan, pa Windows SmartScreen može da upozori: *More info → Run anyway*. Datoteku možete uporediti sa kontrolnim zbirovima iz `SHA256.txt` na stranici izdanja.

## Dokumentacija

- [Kako se koristi](docs/sr/guide.md)
- [Pitanja i odgovori](docs/sr/faq.md)
- [Šta je novo](docs/sr/changelog.md)
- [Privatnost](docs/sr/privacy.md)
- [Licenca](docs/sr/license.md)

## Pomozite projektu

- **Slomili ste odštampani deo?** [Pošaljite težinu](https://github.com/TiDaGo/PrintStress/issues/new?template=broken-part.yml): tako se proverava proračun.
- [Prijavite problem](https://github.com/TiDaGo/PrintStress/issues/new?template=problem.yml)
- [Podržite autora](https://boosty.to/krogosh/donate)
