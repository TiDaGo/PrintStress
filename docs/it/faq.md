# Domande e risposte

[Alla pagina principale](../../README.it.md)

**Quanto è preciso?**
Non si sa ancora: il calcolo è stato verificato con formule e con un altro programma, ma non con pezzi reali rotti. Per questo la risposta è un intervallo. [Invia i tuoi risultati](https://github.com/TiDaGo/PrintStress/issues/new?template=broken-part.yml) e aiuta a scoprirlo.

**Posso affidargli un pezzo che sostiene persone?**
No. Né un appiglio per arrampicata, né una sedia, né un seggiolino, né un freno, né altro la cui rottura possa ferire qualcuno.

**Perché Windows mostra un avviso al primo avvio?**
Il programma non ha una firma a pagamento. Premi «Ulteriori informazioni → Esegui comunque». Per essere sicuro che il file sia autentico, scaricalo solo da [questa pagina](https://github.com/TiDaGo/PrintStress/releases/latest) e confronta il checksum: `Get-FileHash PrintStress-Setup-1.0.0.exe` in PowerShell deve dare lo stesso valore di `SHA256.txt`.

**Il programma dice che manca WebView2.**
Il programma di installazione propone di scaricarlo da Microsoft. Se usi il programma senza installazione, installalo dal [sito Microsoft](https://developer.microsoft.com/microsoft-edge/webview2) e riavvia il programma.

**Perché il G-code e non l'STL?**
La resistenza dipende da pareti, riempimento e direzione degli strati. In un file STL non c'è nulla di tutto questo.

**Il mio slicer non è nell'elenco.**
Prova: la maggior parte dei file G-code si apre. Se le linee vengono riconosciute male, [segnalalo](https://github.com/TiDaGo/PrintStress/issues/new?template=problem.yml) e allega il file.

**Come funzionano gli aggiornamenti?**
Il programma avvisa di una nuova versione e apre la pagina di download. L'installazione la fai tu; le tue plastiche e le impostazioni restano. La verifica si può disattivare nelle **Impostazioni**.

**Dove sono i miei dati?**
Nella cartella `%LocalAppData%\PrintStress`. Vedi [Privacy](privacy.md).

**È a pagamento?**
No. Se il programma ti è stato utile, puoi [sostenere l'autore](https://boosty.to/krogosh/donate).
