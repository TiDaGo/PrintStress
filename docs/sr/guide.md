# Kako se koristi PrintStress

[Na glavnu stranicu](../../README.sr.md)

Da vidite kako sve radi, pritisnite **Primeri**: program će otvoriti gotov deo, postaviti teret i izračunati.

## Vaš deo

1. Obradite model u slajseru i sačuvajte G-code (ili obrađeni 3MF).
2. Pritisnite **Dodaj deo** i izaberite datoteku.
3. Izaberite plastiku, njenu vlagu i temperaturu mlaznice. Ako temperaturu ne navedete, uzima se iz G-code-a.
4. Pritisnite **Zadaj osnovu** i kliknite na stranu na kojoj deo stoji ili kojom je pričvršćen. Odgovaraju i kose strane.
5. Dodajte teret: **Šipka**, **Disk**, **Girja** ili samo **Sila**. Kliknite na mesto i unesite težinu.
6. Pritisnite **Izračunaj**.

## Kako čitati rezultat

- **Težina pri kojoj se deo lomi** uvek je data kao raspon: plastike i štampe se razlikuju.
- **Rezerva čvrstoće** pokazuje koliko puta je deo jači od zadatog opterećenja. Uzmite najmanje 3.
- **Način loma** govori šta da promenite. Slojevi se razdvajaju: okrenite deo pri štampi. Linije se kidaju: dodajte zidove ili uzmite drugu plastiku.
- **Izviće se u stranu**: težina pri kojoj visok ili tanak deo pod pritiskom gubi stabilnost. Ako se to desi pre loma, ukupan odgovor je dat prema toj težini.
- Boje na delu pokazuju rezervu čvrstoće; crveno se lomi prvo.

**tačnije, ali sporije** čini mrežu sitnijom.

## Više delova

1. Dodajte drugi deo.
2. Pritisnite **Poklapanje** i kliknite na dve strane koje naležu jedna na drugu. Odgovarajući otvori se sami poklapaju.
3. U svojstvima spoja izaberite zavrtnje ili lepak.

**Koaksijalno**, **Paralelnost**, **Rastojanje** i **Ugao** tačnije određuju položaj. Ako veza nije moguća, program navodi razlog. Šipka može da leži na dva dela odjednom. Otvori na kosim stranama se ne pronalaze, pa se takvi delovi spajaju samo lepkom.

## Vaša plastika

Čvrstoća u programu potiče iz tehničkih listova; vaša može biti drugačija. Slomite uzorak, ispod proračuna pritisnite **Slomili ste takav deo? Zapišite rezultat** i unesite težinu. Kako bezbedno izvesti ogled, sa slikama pokazuje dugme **Uputstvo** u programu.

**Kotur** u svojstvima dela navodi brend, liniju proizvoda i boju. Deo podataka dolazi iz slajsera: uporedite ih sa koturom.

Posle zapisivanja dugme **Podeli rezultat** pravi arhivu sa izveštajem i fotografijama i otvara obrazac na GitHub-u. Provereni rezultati ulaze u zajednički spisak kada postoje bar tri uzorka od dvoje ljudi. Takve plastike su u spisku u grupi **Prema podacima korisnika**.

## Datoteke i tasteri

- **Ctrl+S** čuva sklop u datoteku `.printstress` zajedno sa G-code-om.
- **Izveštaj** čuva rezultat u PDF.
- **Ctrl+Z** i **Ctrl+Y** poništavaju i vraćaju radnje, **Del** briše izabrano, **Esc** otkazuje izbor.

## Šta se ne uzima u obzir

Dugotrajno opterećenje, zamor, udari, sunce i greške štampe. Čvrstoća zavrtnjeva, lepka i samih tegova se ne proverava.

Kod visokih delova pod pritiskom ne uzimaju se u obzir gužvanje tankih zidova i visina samog tega. Spojeni delovi se proveravaju na izvijanje pojedinačno, pa će se stub ili toranj od više delova izviti pri manjoj težini nego što je prikazano.
