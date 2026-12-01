# README Verifiering – elev-43

## Syfte

Verifiera att inkommande och utgående trafik överensstämmer med flödestabellen och det individuella nftables-regelverket för elev-43.

## Underlag

| Fil | Beskrivning |
|---|---|
| `testfall-jump-elev-43.csv` | Testfall för inkommande TCP-trafik från jump. |
| `testfall-ut-elev-43.csv` | Testfall för utgående TCP-trafik från labbservern. |
| `testresultat-jump-elev43.csv` | Resultat från jumpservern. |
| `testresultat-ut-elev43.csv` | Resultat från labbservern. |
| `testfall-verifiering-elev43.md` | Brandväggsloggar och aktivt nftables-regelverk vid verifieringen. |
| `verifiering-D7-elev-43.md` | Separat funktionsverifiering av paketuppdateringar. |

## Testresultat

| Testfall | Funktion | Resultat |
|---|---|---|
| D1 | SSH från jump | Godkänt |
| D3 | DNS över TCP, båda servrarna | Godkänt |
| D5 | TCP-anslutning till loggserver | Godkänt |
| D7 | HTTPS till paketförråd | Godkänt |
| D8 | Zonvakt från jump | Godkänt |
| D9-nek | Blockerad HTTP från jump | Godkänt |

Samtliga sju genomförda TCP-tester överensstämmer med förväntat resultat.

## Loggverifiering

Brandväggens loggar kontrollerades genom `journalctl`.

- `ZON-IN-DROP` dokumenterar blockerad inkommande trafik.
- `ZON-UT-DROP` dokumenterar blockerad utgående trafik.
- Blockeringen verkställs genom brandväggens standardpolicy `drop`.

Loggarna bekräftar bland annat blockerad HTTP-trafik från jump till elev-43.

## Begränsningar

- Testskriptet verifierar TCP-anslutningar, inte fullständig applikationsfunktion.
- DNS över UDP, NTP och DHCP omfattas inte av dessa TCP-tester.
- Testfall från CTF har inte genomförts eftersom åtkomst saknas.
- Beständighet för D7 efter omstart återstår att verifiera.

## Slutsats

Samtliga genomförda TCP-tester gav förväntat resultat. Testresultat, brandväggsloggar och aktivt regelverk utgör tillsammans ett spårbart verifieringsunderlag för elev-43.