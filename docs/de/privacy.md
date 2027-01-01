# Datenschutz

[Zur Hauptseite](../../README.de.md)

Datum: 1. Januar 2027

PrintStress rechnet auf Ihrem Computer. Das Programm sammelt keine personenbezogenen Daten, braucht kein Konto, zeigt keine Werbung und führt keine Statistik.

**Ihre Dateien.** Das Programm greift nur auf Dateien zu, die Sie öffnen oder zum Speichern auswählen. Ihr Inhalt bleibt auf Ihrem Computer; der Autor erhält ihn nicht.

**Internet.** Nach dem Start und alle 6 Stunden fragt das Programm bei GitHub die Nummer der neuesten Version ab. Es sendet nichts über Sie oder Ihre Dateien, aber GitHub sieht wie jede Website Ihre IP-Adresse: [Datenschutzerklärung von GitHub](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement). Das lässt sich in den Einstellungen abschalten. Die Version aus dem Microsoft Store stellt diese Anfrage nicht. Einmal am Tag lädt das Programm außerdem die gemeinsame Kunststoffliste, eine Datei von GitHub; das lässt sich getrennt abschalten. Fehlt WebView2, lädt das Installationsprogramm es von Microsoft herunter, aber nur mit Ihrer Zustimmung. Links im Programm öffnen sich im Browser nur, wenn Sie darauf klicken.

**Meldungen.** „Problem melden“ und „Teil gebrochen“ öffnen ein Formular auf GitHub mit der Programmversion und bei Problemen auch der Windows-Version. Bevor Sie es absenden, wird nichts übertragen. Was Sie absenden, ist öffentlich.

**Ergebnis teilen.** Diese Schaltfläche erstellt ein Archiv auf Ihrem Computer und öffnet ein Formular auf GitHub; das Archiv fügen Sie selbst bei und senden es selbst ab. Es enthält das Bruchgewicht, die Vorhersage, den Kunststoff, Ihre Beschreibung und Fotos und, wenn Sie es erlauben, den G-Code und die Baugruppe. Aus dem G-Code entfernt das Programm Datei- und Ordnernamen, Notizen und Druckeradressen, aus den Fotos Aufnahmeort und Kameradaten. Die Form des Teils bleibt sichtbar. In die gemeinsame Liste kommen nur Festigkeiten und Bedingungen, keine Namen.

**Was gespeichert wird.** Im Ordner `%LocalAppData%\PrintStress` (bei der Version aus dem Microsoft Store im App-Datenordner) liegen Ihre Kunststoffe mit Versuchsergebnissen, die Einstellungen, das Fehlerprotokoll, die geladene Kunststoffliste und Hilfsdateien des Fensters. Eine `.printstress`-Datei enthält den ursprünglichen G-Code und die verwendeten Kunststoffe: Denken Sie daran, wenn Sie sie weitergeben.

**Fehler im Programm.** Nach einem Fehler schreibt das Programm einen Bericht in die Datei `errors.log` im selben Ordner: Zeit, Versionen des Programms und von Windows sowie die Stelle im Code, an der der Fehler auftrat. Namen und Inhalte Ihrer Dateien stehen nicht darin. Alte Einträge werden entfernt, wenn die Datei 256 KB erreicht. Das Programm sendet den Bericht nicht: Sie können ihn kopieren und Ihrer Meldung beifügen.

**Löschen.** Löschen Sie diesen Ordner. Das Installationsprogramm fragt beim Entfernen danach; die Version aus dem Microsoft Store entfernt ihre Daten selbst.

**Komponenten von Microsoft.** Das Fenster wird von Microsoft Edge WebView2 angezeigt, einem Teil von Windows. Dessen Absturzberichte und Adressprüfungen schaltet das Programm ab. Für andere Diagnosedaten gelten die Windows-Einstellungen: [Datenschutzerklärung von Microsoft](https://privacy.microsoft.com/privacystatement).

**Änderungen.** Sollte das Programm anders mit Daten umgehen, wird diese Seite vor Erscheinen der betreffenden Version geändert.

**Kontakt.** [GitHub Issues](https://github.com/TiDaGo/PrintStress/issues)
