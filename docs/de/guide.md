# Bedienung von PrintStress

[Zur Hauptseite](../../README.de.md)

Um zu sehen, wie alles funktioniert, klicken Sie auf **Beispiele**: Das Programm öffnet ein fertiges Teil, belastet es und rechnet.

## Eigenes Teil

1. Slicen Sie das Modell und speichern Sie den G-Code (oder eine geslicte 3MF-Datei).
2. Klicken Sie auf **Teil hinzufügen** und wählen Sie die Datei.
3. Wählen Sie Kunststoff, Feuchte und Düsentemperatur. Ohne Angabe wird die Temperatur aus dem G-Code genommen.
4. Klicken Sie auf **Basis festlegen** und dann auf die Fläche, auf der das Teil steht oder mit der es befestigt ist. Auch schräge Flächen sind möglich.
5. Fügen Sie eine Last hinzu: **Stange**, **Hantelscheibe**, **Kugelhantel** oder nur **Kraft**. Klicken Sie auf die Stelle und geben Sie das Gewicht ein.
6. Klicken Sie auf **Berechnen**.

## Das Ergebnis lesen

- **Das Gewicht, bei dem das Teil bricht**, ist immer ein Bereich: Kunststoffe und Drucke unterscheiden sich.
- **Der Sicherheitsfaktor** zeigt, wie viel mal fester das Teil ist als die eingegebene Last. Nehmen Sie mindestens 3.
- **Die Bruchart** sagt, was zu ändern ist. Schichten lösen sich: Drehen Sie das Teil beim Drucken. Linien reißen: mehr Wände oder ein anderer Kunststoff.
- **Knickt aus**: das Gewicht, bei dem ein hohes oder dünnes Teil unter Druck seitlich ausknickt. Geschieht das vor dem Bruch, richtet sich das Gesamtergebnis nach diesem Gewicht.
- Die Farben auf dem Teil zeigen den Sicherheitsfaktor; Rot bricht zuerst.

**genauer, aber langsamer** macht das Netz feiner.

## Mehrere Teile

1. Fügen Sie das zweite Teil hinzu.
2. Klicken Sie auf **Deckung** und dann auf zwei Flächen, die aneinander liegen. Passende Löcher finden von selbst zueinander.
3. Wählen Sie in den Eigenschaften der Verbindung Schrauben oder Kleber.

**Konzentrisch**, **Parallelität**, **Abstand** und **Winkel** legen die Lage genauer fest. Ist eine Verknüpfung nicht möglich, nennt das Programm den Grund. Eine Stange kann auf zwei Teilen gleichzeitig liegen. Löcher in schrägen Flächen werden nicht gefunden, solche Teile lassen sich daher nur kleben.

## Eigener Kunststoff

Die Festigkeit im Programm stammt aus Datenblättern, Ihr Kunststoff kann abweichen. Zerbrechen Sie eine Probe, klicken Sie unter der Berechnung auf **So ein Teil zerbrochen? Ergebnis eintragen** und geben Sie das Gewicht ein. Wie der Versuch sicher gelingt, zeigt die Schaltfläche **Anleitung** im Programm mit Bildern.

**Spule** in den Eigenschaften eines Teils nennt Marke, Produktlinie und Farbe. Ein Teil davon stammt aus dem Slicer: Vergleichen Sie es mit der Spule.

Nach dem Eintragen erstellt **Ergebnis teilen** ein Archiv mit Bericht und Fotos und öffnet ein Formular auf GitHub. Geprüfte Ergebnisse kommen in die gemeinsame Liste, sobald mindestens drei Proben von zwei Personen vorliegen. Solche Kunststoffe stehen in der Liste unter **Von Nutzern gemessen**.

## Dateien und Tasten

- **Strg+S** speichert die Baugruppe samt G-Code in einer `.printstress`-Datei.
- **Bericht** speichert das Ergebnis als PDF.
- **Strg+Z** und **Strg+Y** machen rückgängig und stellen wieder her, **Entf** löscht die Auswahl, **Esc** bricht die Auswahl ab.

## Was nicht berücksichtigt wird

Dauerlast, Ermüdung, Stöße, Sonnenlicht und Druckfehler. Schrauben, Kleber und die Gewichte selbst werden nicht auf Festigkeit geprüft.

Bei hohen Teilen unter Druck bleiben das Beulen dünner Wände und die Höhe des Gewichts selbst unberücksichtigt. Verbundene Teile werden einzeln auf Knicken geprüft, daher knickt eine Säule oder ein Turm aus mehreren Teilen bei einem kleineren Gewicht aus als angezeigt.
