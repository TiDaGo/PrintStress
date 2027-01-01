# Privacy

[Alla pagina principale](../../README.it.md)

Data: 1 gennaio 2027

PrintStress calcola sul tuo computer. Non raccoglie dati personali, non richiede un account, non mostra pubblicità e non tiene statistiche.

**I tuoi file.** Il programma accede solo ai file che apri o scegli di salvare. Il loro contenuto resta sul tuo computer; l'autore non lo riceve.

**Internet.** Dopo l'avvio e ogni 6 ore il programma chiede a GitHub il numero dell'ultima versione. Non invia nulla su di te o sui tuoi file, ma GitHub, come ogni sito, vede il tuo indirizzo IP: [informativa sulla privacy di GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement). Si può disattivare nelle impostazioni. La versione di Microsoft Store non fa questa richiesta. Una volta al giorno il programma carica anche l'elenco comune delle plastiche, un file da GitHub; si può disattivare separatamente. Se manca WebView2, il programma di installazione lo scarica da Microsoft, ma solo con il tuo consenso. I collegamenti nel programma si aprono nel browser solo quando fai clic.

**Segnalazioni.** «Segnala un problema» e «Un pezzo si è rotto» aprono un modulo su GitHub con la versione del programma e, per i problemi, quella di Windows. Finché non lo invii, non parte nulla. Ciò che invii è pubblico.

**Condividere un risultato.** Il pulsante **Condividi il risultato** crea un archivio sul tuo computer e apre un modulo su GitHub; l'archivio lo alleghi e lo invii tu. Contiene il peso di rottura, la previsione, la plastica, la tua descrizione e le foto e, se lo permetti, il G-code e l'assieme. Dal G-code il programma toglie nomi di file e cartelle, note e indirizzi della stampante, dalle foto il luogo e i dati della fotocamera. La forma del pezzo resta visibile. Nell'elenco comune entrano solo resistenze e condizioni, senza nomi.

**Che cosa viene salvato.** Nella cartella `%LocalAppData%\PrintStress` (per la versione di Microsoft Store, nella cartella dati dell'app) ci sono le tue plastiche con i risultati delle prove, le impostazioni, il registro degli errori, l'elenco delle plastiche caricato e i file di servizio della finestra. Un file `.printstress` contiene il G-code originale e le plastiche usate: tienine conto quando lo invii ad altri.

**Errori del programma.** Dopo un errore il programma scrive un rapporto in `errors.log` nella stessa cartella: l'ora, le versioni del programma e di Windows e il punto del codice in cui si è verificato l'errore. Non contiene nomi né contenuti dei tuoi file. Le voci vecchie vengono eliminate quando il file raggiunge 256 KB. Il programma non invia il rapporto: puoi copiarlo e allegarlo alla segnalazione.

**Come eliminare i dati.** Elimina quella cartella. Il programma di installazione lo chiede durante la rimozione; la versione di Microsoft Store elimina i propri dati da sola.

**Componenti Microsoft.** La finestra è mostrata da Microsoft Edge WebView2, parte di Windows. Il programma ne disattiva i rapporti sugli arresti anomali e il controllo degli indirizzi. Il resto della diagnostica segue le impostazioni di Windows: [informativa sulla privacy di Microsoft](https://privacy.microsoft.com/privacystatement).

**Modifiche.** Se il programma inizierà a trattare i dati in modo diverso, questa pagina cambierà prima dell'uscita di quella versione.

**Contatti.** [GitHub Issues](https://github.com/TiDaGo/PrintStress/issues)
