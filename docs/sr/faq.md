# Pitanja i odgovori

[Na glavnu stranicu](../../README.sr.md)

**Koliko je proračun tačan?**
Još se ne zna: proveren je po formulama i drugim programom, ali ne i na stvarnim slomljenim delovima. Zato je odgovor raspon. [Pošaljite svoje rezultate](https://github.com/TiDaGo/PrintStress/issues/new?template=broken-part.yml) i pomozite da se to sazna.

**Mogu li mu poveriti deo koji drži ljude?**
Ne. Ni hvat za penjanje, ni stolicu, ni dečje sedište, ni kočnicu, niti bilo šta čiji lom može nekoga da povredi.

**Zašto Windows upozorava pri prvom pokretanju?**
Program nema plaćeni potpis. Pritisnite *More info → Run anyway*. Da biste bili sigurni da je datoteka prava, preuzimajte je samo sa [ove stranice](https://github.com/TiDaGo/PrintStress/releases/latest) i uporedite kontrolni zbir: `Get-FileHash PrintStress-Setup-1.0.0.exe` u PowerShell-u mora dati isto što i `SHA256.txt`.

**Program javlja da nedostaje WebView2.**
Instalacioni program nudi da ga preuzme od Microsoft-a. Ako program koristite bez instalacije, instalirajte ga sami sa [Microsoft sajta](https://developer.microsoft.com/microsoft-edge/webview2) i ponovo pokrenite program.

**Zašto G-code, a ne STL?**
Čvrstoća zavisi od zidova, ispune i pravca slojeva. U STL datoteci toga nema.

**Mog slajsera nema na spisku.**
Probajte: većina G-code datoteka će se otvoriti. Ako su linije pogrešno prepoznate, [prijavite](https://github.com/TiDaGo/PrintStress/issues/new?template=problem.yml) i priložite datoteku.

**Kako rade ažuriranja?**
Program javlja da je izašla nova verzija i otvara stranicu za preuzimanje. Instalirate je sami; vaše plastike i podešavanja ostaju. Provera se može isključiti u **Podešavanjima**.

**Gde su moji podaci?**
U fascikli `%LocalAppData%\PrintStress`. Više: [Privatnost](privacy.md).

**Da li se plaća?**
Ne. Ako vam je program pomogao, možete [podržati autora](https://boosty.to/krogosh/donate).
