# Questions and answers

[Back to the main page](../../README.md)

**How accurate is it?**
Nobody knows yet: the calculation has been checked against formulas and another program, but not against real broken parts. That is why the answer is a range. [Send your results](https://github.com/TiDaGo/PrintStress/issues/new?template=broken-part.yml) and help to find out.

**Can I trust it with something that carries people?**
No. Not with a climbing hold, a chair, a child seat or a brake, nor with anything whose failure can hurt someone.

**Why does Windows warn me at the first start?**
The program has no paid signature. Press *More info → Run anyway*. To be sure the file is genuine, download it only from [this page](https://github.com/TiDaGo/PrintStress/releases/latest) and compare its checksum: `Get-FileHash PrintStress-Setup-1.0.0.exe` in PowerShell must give the same as `SHA256.txt`.

**It says WebView2 is missing.**
The installer offers to download it from Microsoft. If you run the program without installation, get it from the [Microsoft website](https://developer.microsoft.com/microsoft-edge/webview2) yourself and start the program again.

**Why G-code and not STL?**
Strength depends on walls, infill and the direction of layers. An STL file has none of that.

**My slicer is not in the list.**
Try it: most G-code will open. If the lines are recognised wrongly, [report it](https://github.com/TiDaGo/PrintStress/issues/new?template=problem.yml) and attach the file.

**How do updates work?**
The program tells you about a new version and opens the download page. You install it yourself; your plastics and settings stay. The check can be turned off in **Settings**.

**Where is my data?**
In the folder `%LocalAppData%\PrintStress`. See [Privacy](privacy.md).

**Does it cost anything?**
No. If the program has helped you, you can [support the author](https://boosty.to/krogosh/donate).
