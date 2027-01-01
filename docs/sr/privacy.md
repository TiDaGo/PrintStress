# Privatnost

[Na glavnu stranicu](../../README.sr.md)

Datum: 1. januar 2027.

PrintStress računa na vašem računaru. Ne prikuplja lične podatke, ne traži nalog, ne prikazuje reklame i ne vodi statistiku.

**Vaše datoteke.** Program pristupa samo datotekama koje otvorite ili izaberete za čuvanje. Njihov sadržaj ostaje na vašem računaru; autor ga ne dobija.

**Internet.** Posle pokretanja i na svakih 6 sati program pita GitHub za broj najnovije verzije. O vama i vašim datotekama ne šalje ništa, ali GitHub, kao i svaki sajt, vidi vašu IP adresu: [GitHub izjava o privatnosti](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement). To se može isključiti u podešavanjima. Verzija iz Microsoft Store-a ne šalje taj upit. Jednom dnevno program učitava sa GitHub-a i zajednički spisak plastika; to se isključuje posebno. Ako nedostaje WebView2, instalacioni program ga preuzima od Microsoft-a, ali samo uz vašu saglasnost. Linkovi u programu otvaraju se u pregledaču samo kada kliknete na njih.

**Prijave.** „Prijavi problem” i „Deo se slomio” otvaraju obrazac na GitHub-u sa verzijom programa, a za problem i sa verzijom Windows-a. Dok ga ne pošaljete, ništa se ne prenosi. Ono što pošaljete je javno.

**Deljenje rezultata.** Dugme **Podeli rezultat** pravi arhivu na vašem računaru i otvara obrazac na GitHub-u; arhivu prilažete i šaljete sami. U njoj su težina pri lomu, prognoza, plastika, vaš opis i fotografije, a ako dozvolite, i G-code sa sklopom. Iz G-code-a program uklanja nazive datoteka i fascikli, beleške i adrese štampača, a iz fotografija mesto snimanja i podatke o kameri. Oblik dela ostaje vidljiv. U zajednički spisak ulaze samo čvrstoće i uslovi, bez imena.

**Šta se čuva.** U fascikli `%LocalAppData%\PrintStress` (kod verzije iz Microsoft Store-a u fascikli podataka aplikacije) nalaze se vaše plastike sa rezultatima ogleda, podešavanja, dnevnik grešaka, učitani spisak plastika i pomoćne datoteke prozora. Datoteka `.printstress` sadrži izvorni G-code i korišćene plastike: imajte to u vidu kada je šaljete drugima.

**Greške programa.** Posle greške program upisuje izveštaj u `errors.log` u istoj fascikli: vreme, verzije programa i Windows-a i mesto u kodu gde je greška nastala. U njemu nema naziva ni sadržaja vaših datoteka. Stari zapisi se brišu kada datoteka dostigne 256 KB. Program ne šalje izveštaj: možete ga kopirati i priložiti prijavi.

**Kako obrisati.** Obrišite tu fasciklu. Instalacioni program pita za nju pri uklanjanju; verzija iz Microsoft Store-a sama uklanja svoje podatke.

**Microsoft komponente.** Prozor prikazuje Microsoft Edge WebView2, deo Windows-a. Njegove izveštaje o padovima i proveru adresa program isključuje. Ostalom dijagnostikom upravljaju podešavanja Windows-a: [Microsoft izjava o privatnosti](https://privacy.microsoft.com/privacystatement).

**Izmene.** Ako program počne drugačije da postupa sa podacima, ova stranica će se promeniti pre izlaska te verzije.

**Kontakt.** [GitHub Issues](https://github.com/TiDaGo/PrintStress/issues)
