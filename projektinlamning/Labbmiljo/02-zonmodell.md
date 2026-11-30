# Zonmodell – Team 4 Hästarna

## Logisk zonindelning

Labbmiljön är uppdelad i fyra huvudsakliga zoner.
Varje zon har ett eget syfte och tillhörande
säkerhetskrav.

## Logisk zonindelning

```text
Internet ── [Molnbrandvägg]
                  │
             Webb / DMZ
              elev-05
                  │
        endast beslutade flöden
                  │
Klient ───── Applikation ───── Databas
elev-35        elev-10         elev-43

Labbnät (eth1)
├── Jumpserver – administration
├── CTF-server – kurskontroller
└── Loggserver – central loggning

Teamnät (eth2)
└── Kommunikation mellan teamets zoner
```

Linjerna visar möjliga funktionella relationer, inte generell tillåtelse.

Trafiken mellan zonerna begränsas genom värdbrandväggar (nftables) och molnregler där dessa är tillämpliga.

Riktning, tjänst och kontrollpunkt anges per flöde i flödestabellen. Trafik som inte uttryckligen tillåts nekas enligt principen default deny.


# Zonmodell – Labbmiljö

## Delnät inom teamblocket 10.40.4.0/24

| Prefix | Syfte | Användbart adressintervall | Ansvarig funktion | Reserverat utrymme | Uträkning och kommentar |
|---|---|---|---|---|---|
| 10.40.4.0/28 | Webb / DMZ | 10.40.4.2–10.40.4.14 | Ludvig | .1 Gateway | 32 − 28 = 4 värdbitar, 16 adresser, 13 tillgängliga serveradresser |
| 10.40.4.16/28 | Applikation | 10.40.4.17–10.40.4.30 | Stefan | Nej | 32 − 28 = 4 värdbitar, 16 adresser, 14 användbara |
| 10.40.4.32/29 | Databas | 10.40.4.33–10.40.4.38 | Jesper | Nej | 32 − 29 = 3 värdbitar, 8 adresser, 6 användbara |
| 10.40.4.40/29 | Klient | 10.40.4.41–10.40.4.46 | Edvin | Nej | 32 − 29 = 3 värdbitar, 8 adresser, 6 användbara |
| Återstående utrymme | Ej allokerat | – | Ej tilldelad | Ja | 208 adresser reserverade för framtida behov |

## Tillgångsförteckning

| ID | Tillgång eller grupp | Nät | Innehåll | Ansvarig | Kritikalitet / exponering |
|---|---|---|---|---|---|
| ZONE-DMZ | Webbzon | 10.40.4.0/28 | elev-05 | Ludvig | Hög |
| ZONE-APP | Applikationszon | 10.40.4.16/28 | elev-10 | Stefan | Hög |
| ZONE-DATA | Databaszon | 10.40.4.32/29 | elev-43 | Jesper | Hög |
| ZONE-CLIENT | Klientzon | 10.40.4.40/29 | elev-35 | Edvin | Medel |
| ZONE-RES | Reserv | Ej allokerat | Inga aktiva tillgångar | Ej tilldelad | Reserverad |

## Tillitsgränser

Ingen implicit tillit mellan zonerna.
Endast dokumenterade och godkända trafikflöden tillåts.
Trafiken regleras genom värdbrandväggar och molnregler.

Tillåtna flöden specificeras i flödestabellen.

## Dokumentstatus

Zonindelningen bygger på teamets befintliga adressplan.
Zon-ID och kritikalitetsklassning är föreslagna.
Den faktiska nätverksisoleringen verifieras separat
genom teamets testprotokoll.