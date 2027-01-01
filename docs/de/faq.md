# Fragen und Antworten

[Zur Hauptseite](../../README.de.md)

**Wie genau ist die Berechnung?**
Das ist noch nicht bekannt: Sie wurde mit Formeln und einem anderen Programm verglichen, aber nicht mit echten zerbrochenen Teilen. Deshalb ist die Antwort ein Bereich. [Senden Sie Ihre Ergebnisse](https://github.com/TiDaGo/PrintStress/issues/new?template=broken-part.yml) und helfen Sie, es herauszufinden.

**Kann ich ihr ein Teil anvertrauen, das Menschen trägt?**
Nein. Keinen Klettergriff, keinen Stuhl, keinen Kindersitz, keine Bremse und nichts anderes, dessen Bruch jemanden verletzen kann.

**Warum warnt Windows beim ersten Start?**
Das Programm hat keine kostenpflichtige Signatur. Klicken Sie auf „Weitere Informationen → Trotzdem ausführen“. Um sicher zu sein, dass die Datei echt ist, laden Sie sie nur von [dieser Seite](https://github.com/TiDaGo/PrintStress/releases/latest) und vergleichen Sie die Prüfsumme: `Get-FileHash PrintStress-Setup-1.0.0.exe` in PowerShell muss dasselbe ergeben wie `SHA256.txt`.

**Das Programm meldet, dass WebView2 fehlt.**
Das Installationsprogramm bietet an, es von Microsoft herunterzuladen. Wenn Sie das Programm ohne Installation nutzen, installieren Sie es selbst von der [Microsoft-Website](https://developer.microsoft.com/microsoft-edge/webview2) und starten Sie das Programm erneut.

**Warum G-Code und nicht STL?**
Die Festigkeit hängt von Wänden, Füllung und Schichtrichtung ab. Eine STL-Datei enthält nichts davon.

**Mein Slicer steht nicht in der Liste.**
Probieren Sie es: Die meisten G-Code-Dateien lassen sich öffnen. Werden Linien falsch erkannt, [melden Sie es](https://github.com/TiDaGo/PrintStress/issues/new?template=problem.yml) und fügen Sie die Datei bei.

**Wie funktionieren Updates?**
Das Programm meldet eine neue Version und öffnet die Download-Seite. Sie installieren selbst; Ihre Kunststoffe und Einstellungen bleiben erhalten. Die Abfrage lässt sich in den **Einstellungen** abschalten.

**Wo liegen meine Daten?**
Im Ordner `%LocalAppData%\PrintStress`. Siehe [Datenschutz](privacy.md).

**Kostet es etwas?**
Nein. Wenn Ihnen das Programm geholfen hat, können Sie [den Autor unterstützen](https://boosty.to/krogosh/donate).
