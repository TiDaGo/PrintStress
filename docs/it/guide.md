# Come si usa PrintStress

[Alla pagina principale](../../README.it.md)

Per vedere come funziona tutto, premi **Esempi**: il programma apre un pezzo pronto, applica un carico e calcola.

## Il tuo pezzo

1. Elabora il modello nello slicer e salva il G-code (o un 3MF già elaborato).
2. Premi **Aggiungi pezzo** e scegli il file.
3. Scegli la plastica, la sua umidità e la temperatura dell'ugello. Se non indichi la temperatura, viene presa dal G-code.
4. Premi **Imposta base** e fai clic sulla faccia su cui il pezzo poggia o con cui è fissato. Vanno bene anche le facce inclinate.
5. Aggiungi un carico: **Barra**, **Disco**, **Kettlebell** o solo **Forza**. Fai clic sul punto e inserisci il peso.
6. Premi **Calcola**.

## Come leggere il risultato

- **Il peso a cui il pezzo si rompe** è sempre un intervallo: plastiche e stampe sono diverse tra loro.
- **Il coefficiente di sicurezza** mostra quante volte il pezzo è più resistente del carico impostato. Prendi almeno 3.
- **Il tipo di rottura** suggerisce che cosa cambiare. Gli strati si separano: ruota il pezzo in stampa. Le linee si strappano: aggiungi pareti o usa un'altra plastica.
- **Si piega di lato**: il peso al quale un pezzo alto o sottile sotto compressione perde stabilità. Se accade prima della rottura, il risultato complessivo è dato da questo peso.
- I colori sul pezzo mostrano il coefficiente di sicurezza; il rosso si rompe per primo.

**più preciso ma più lento** rende la griglia più fine.

## Più pezzi

1. Aggiungi il secondo pezzo.
2. Premi **Coincidenza** e fai clic su due facce a contatto. I fori compatibili si allineano da soli.
3. Nelle proprietà del giunto scegli viti o colla.

**Concentrico**, **Parallelismo**, **Distanza** e **Angolo** definiscono meglio la posizione. Se un vincolo non è possibile, il programma spiega perché. Una barra può poggiare su due pezzi insieme. I fori nelle facce inclinate non vengono trovati, perciò questi pezzi si uniscono solo con la colla.

## La tua plastica

La resistenza nel programma viene dalle schede tecniche; la tua può essere diversa. Rompi un provino, premi **Hai rotto un pezzo così? Registra il risultato** sotto il calcolo e inserisci il peso. Il pulsante **Guida** nel programma mostra con immagini come fare la prova in sicurezza.

**Bobina** nelle proprietà del pezzo indica marca, linea e colore. Una parte viene dallo slicer: confrontala con la bobina.

Dopo la registrazione, **Condividi il risultato** crea un archivio con relazione e foto e apre un modulo su GitHub. I risultati verificati entrano nell'elenco comune quando ci sono almeno tre provini di due persone. Queste plastiche si trovano nell'elenco sotto **Misurate dagli utenti**.

## File e tasti

- **Ctrl+S** salva l'assieme in un file `.printstress` insieme al G-code.
- **Relazione** salva il risultato in PDF.
- **Ctrl+Z** e **Ctrl+Y** annullano e ripristinano, **Canc** elimina la selezione, **Esc** annulla la scelta.

## Che cosa non viene considerato

Carichi di lunga durata, fatica, urti, luce solare e difetti di stampa. Viti, colla e i pesi stessi non vengono verificati.

Per i pezzi alti sotto compressione non si considerano l'ingobbamento delle pareti sottili e l'altezza del peso stesso. I pezzi uniti vengono verificati uno per uno, perciò una colonna o una torre composta si piegherà di lato con un peso minore di quello indicato.
