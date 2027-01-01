# PrintStress

[English](README.md) · [Русский](README.ru.md) · [Deutsch](README.de.md) · **Italiano** · [Srpski](README.sr.md)

Il pezzo stampato reggerà? PrintStress stima la resistenza delle stampe FDM dal G-code e non da un modello ideale: con le pareti, il riempimento e gli strati che la stampante depositerà davvero.

![PrintStress](docs/it/screenshot.png)

> **Il calcolo è approssimativo, per condizioni di stampa ideali.** Non è ancora stato confrontato con rotture reali. Il pezzo reale può essere più debole. Non usarlo dove una rottura è pericolosa per le persone.

## Cosa sa fare

- Legge il G-code di Anycubic, Orca, Bambu, Prusa e Cura e i file 3MF già elaborati dallo slicer
- Mostra a quale peso il pezzo si romperà, il suo punto debole e che cosa cede: le linee, la loro adesione o gli strati
- Calcola assiemi: pezzi uniti con viti o colla, barre, dischi e kettlebell; il carico passa da un pezzo all'altro
- Conosce PLA, PETG, ABS e ASA, con umidità, temperatura dell'ugello e temperatura di esercizio
- Accetta le tue plastiche, ricavate da provini rotti
- Salva l'assieme in un file e la relazione in PDF

## Download

**[Ultima versione](https://github.com/TiDaGo/PrintStress/releases/latest)**, gratuita.

- `PrintStress-Setup-<versione>.exe`: programma di installazione, non servono diritti di amministratore
- `PrintStress-<versione>.exe`: un solo file, funziona senza installazione

Windows 10 o 11 a 64 bit con Microsoft Edge WebView2 (già presente in Windows 11, di solito arriva con gli aggiornamenti in Windows 10).

Il programma non è firmato, perciò Windows SmartScreen può mostrare un avviso: «Ulteriori informazioni → Esegui comunque». Puoi confrontare il file con i checksum in `SHA256.txt` nella pagina della versione.

## Documentazione

- [Come si usa](docs/it/guide.md)
- [Domande e risposte](docs/it/faq.md)
- [Novità](docs/it/changelog.md)
- [Privacy](docs/it/privacy.md)
- [Licenza](docs/it/license.md)

## Aiuta il progetto

- **Hai rotto un pezzo stampato?** [Invia il peso](https://github.com/TiDaGo/PrintStress/issues/new?template=broken-part.yml): è così che si verifica il calcolo.
- [Segnala un problema](https://github.com/TiDaGo/PrintStress/issues/new?template=problem.yml)
- [Sostieni l'autore](https://boosty.to/krogosh/donate)
