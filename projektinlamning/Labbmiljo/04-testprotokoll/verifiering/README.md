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

| Flöde | Tillåten trafik | Nekad trafik |
|---|---|---|
| D1 – SSH | Godkänd | Ej testad |
| D2 – CTF | Ej testad | Ej testad |
| D3 – DNS | Godkänd TCP/UDP | Godkänd TCP/UDP |
| D4 – NTP | Godkänd | Godkänd |
| D5 – Loggtrafik | Godkänd TCP/6514 | Godkänd TCP/514 |
| D6 – DHCP | Delvis verifierad | Ej testad |
| D7 – HTTPS | Godkänd | Godkänd |
| D8 – Zonvakt | Godkänd från jump | Ej testad |
| D9 – Apache | Ej testad | Godkänd från jump |
| F3 – Databastrafik | Ej testad | Blockering loggverifierad |

## Loggverifiering

Brandväggens loggar kontrollerades genom `journalctl`.

- `ZON-IN-DROP` dokumenterar blockerad inkommande trafik.
- `ZON-UT-DROP` dokumenterar blockerad utgående trafik.
- Blockeringen verkställs genom brandväggens standardpolicy `drop`.

Loggarna bekräftar bland annat blockerad HTTP-trafik från jump till elev-43.

## Begränsningar

- Testskriptet verifierar TCP-anslutningar.
- UDP verifierades genom separata funktionstester för D3 och D4.
- CTF-tester kunde inte genomföras eftersom åtkomst saknas.
- Ytterligare tester från jump genomförs inte.
- Aktiva DHCP-tester undviks för att inte störa nätverksanslutningen.
- Fullständig verifiering av teaminterna flöden saknas.

## Slutsats

Samtliga genomförda anslutningstester överensstämmer med förväntat utfall. D7:s beständighet efter omstart är verifierad.

Återstående testluckor är dokumenterade.





##### upddateringar:
2026-12-01 jesperthomsen-git@elev-43: tagit bort ## Testresultat, ## Begränsningar och ## Slutsats med ny info

