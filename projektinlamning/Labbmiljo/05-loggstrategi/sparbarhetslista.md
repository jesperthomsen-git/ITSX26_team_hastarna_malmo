### Spårbarhetslista

# Spårbarhetslista – Labbmiljö

| ID | Riktning | Källa | Mål | Protokoll/port | Lager | Motivering | Regel-ID | Status |
|---|---|---|---|---|---|---|---|---|
| D1 | In | Jump 172.20.1.2 | Teamservrar | TCP/22 | Värd | Administration | D1 | Delvis verifierad |
| D2 | In | CTF 172.20.1.10 | Teamservrar | TCP/22 | Värd | Kurskontroller | D2 | Ej fullständigt verifierad |
| D3 | Ut | Teamservrar | 185.12.64.1–2 | TCP och UDP/53 | Värd | DNS | D3 | Delvis verifierad |
| D4 | Ut | Teamservrar | 213.239.239.164 eller .166 | UDP/123 | Moln och värd | Tidssynkronisering | D4 | Delvis verifierad |
| D5 | Ut | Teamservrar | 172.20.1.58 | TCP/6514 | Värd | Central loggning över TLS | D5 | Delvis verifierad |
| D6 | Ut | Teamservrar | 172.20.0.1, 10.40.4.1 | UDP/68 till 67 | Värd | DHCP | D6 | Ej fullständigt verifierad |
| D6 | Ut | Teamservrar | 172.31.1.1 | UDP/67 | Värd | DHCP | D6 | Ej fullständigt verifierad |
| D7 | Ut | Teamservrar | 146.75.122.132 | TCP/443 | Moln och värd | Paketuppdateringar | D7 | Delvis implementerad och verifierad |
| D8 | In | Godkända labbsystem | Respektive teamserver | TCP/7505, 7510, 7535 eller 7543 | Värd | Zonvakt | D8 | Delvis verifierad |
| D9 | In | CTF 172.20.1.10 | Berörd teamserver | TCP/80 | Värd | Apache och kurskontroller | D9 | Delvis verifierad |
| F1 | In | Internet | Webb/DMZ, elev-05 | TCP/80 | Moln och värd | Publik webbportal | F1 | Ej fullständigt verifierad |
| F2 | Ut/in | 10.40.4.10 | 10.40.4.20 | TCP/8080 | Värd | Portal till applikation | F2 | Ej fullständigt verifierad |
| F3 | Ut/in | 10.40.4.20 | 10.40.4.34 | TCP/5432 | Värd | Applikation till databas | F3 | Negativt test verifierat |
| F4 | Ut/in | 10.40.4.42 | 10.40.4.10 | TCP/80 | Värd | Klientåtkomst till portal | F4 | Avvikelse – timeout |
| N1 | In/ut | Övrig trafik | Övriga mål | Alla | Moln och värd | Default deny | N1 | Delvis verifierad |

## Loggning

Nekad trafik loggas i värdbrandväggen med prefixen `ZON-IN-DROP` och `ZON-UT-DROP`, med frekvensbegränsning. Tillåten trafik loggas inte generellt av brandväggens accept-regler.

## Kvarstående avvikelser

- D4: NTP-destinationen varierar mellan individuella regelverk.
- D5: Äldre dokument hänvisar fortfarande till TCP/514.
- D6: Gemensamt regelverk saknar destinationen 172.31.1.1.
- D7: Gemensamt regelverk behöver anpassas till ADR-003.
- D8 och D9: Saknas i den gemensamma flödestabellen.
- F2: Inkommande regel saknas i det gemensamma regelverket.
- F3: Positiv funktion är inte verifierad.
- F4: Trafiken lämnar klientservern, men svar har inte verifierats.
- D5c: Certifikathämtning över TCP/80 beskrivs i ADR-002, men regelns omfattning och behov behöver bekräftas.

## Underlag

- [Adressplan](../01-adressplan.md)
- [Flödestabell](../03-regelverk/flodestabell.md)
- [Värdbrandvägg](../03-regelverk/zon.nft)
- [Molnregler](../03-regelverk/moln-regler.md)
- [Testprotokoll](../04-testprotokoll/)
- [Beslutsunderlag](../../10-beslutsunderlag.md)

Spårbarhetslistan redovisar beslutade flöden och dokumenterade verifieringsresultat. Den innebär inte att samtliga regler är implementerade eller verifierade på alla servrar.





#### uppdateringar:

2026-12-03 jesperthomsen-git@elev-43: Tog bort äldre spårbarhetslista med ny modell ovan

| Rad-id | Riktning | Källzon / Källa | Målzon / Mål | Proto/port | Lager (moln/värd) | Motivering (verksamhetsfunktion) | Regelns identifierare | Loggar? | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **F1** | IN | 10.0.10.0/24 | 10.0.20.5 | TCP/22 | Host (nftables) | - | rule-ssh-mgmt-allow | JA | Aktiv |
| **F2** | IN | 0.0.0.0/0 | 10.0.20.10 | TCP/443 | Cloud (NSG/FW) | - | secgrp-web-https-in | NEJ | Aktiv |
| **F3** | OUT | 10.0.20.0/24 | 8.8.8.8/1.1.1.1 | UDP/53 | Host (nftables) | - | rule-dns-out-allow | NEJ | Aktiv |
| **F4** | IN | 10.0.20.10 | 10.0.30.15 | TCP/5432 | Host (nftables) | - | rule-db-pg-allow | JA | Aktiv |
| **F5** | OUT | 10.0.20.0/24 | 0.0.0.0/0 | TCP/80,443 | Host/Cloud | - | rule-egress-web-allow | JA | Under granskning |
| **F6** | IN | Alla (0.0.0.0/0) | Alla (0.0.0.0/0) | ANY | Host (nftables) | - | rule-default-drop-input | JA | Aktiv (Default Drop) |
| **D4** | OUT | Lokal Host | NTP-server | UDP/123 | Host (nftables) | - | rule-ntp-out | NEJ | Aktiv |
| **D5** | OUT | Lokal host | 172.20.1.58 | TCP/5432 / 514 | Host (nftables) | - | rule-syslog-out | JA | Aktiv |
| **D6** | OUT/IN | Lokal host | DHCP-server | UDP/67,68 | Host (nftables) | - | rule-dhcp-req | NEJ | Aktiv |
| **D7** | OUT | Lokal host | Repositories | TCP/443 | Host/Cloud | - | rule-dnf-update | NEJ | Valfri / Aktiv |
| **F-01** | IN | Internet | DMZ | TCP/443 | Cloud (NSG/FW) | Kunder når den publika portalen | secgrp-portal-https-in | TBD | Ny |
| **F-02** | IN | Klienter | DMZ | TCP/443 | Host (nftables) | Personalen använder portalen | rule-portal-internal-allow | TBD | Ny |
| **F-03** | OUT | DMZ | Applikation | TCP/8080 | Host (nftables) | Portalen hämtar orderdata åt användarna | rule-app-order-allow | TBD | Ny |
| **F-04** | OUT | Applikation | Data | TCP/5432 | Host (nftables) | Appen läser och skriver kunddata | rule-app-db-allow | TBD | Ny |
| **F-05** | IN | Internet (admin) | Management (jump) | TCP/22 | Cloud (NSG/FW) | Admin loggar in på jump-servern | secgrp-jump-ssh-in | TBD | Ny |
| **F-06** | OUT | Management (jump) | Alla servrar | TCP/22 | Host (nftables) | Förvaltning och underhåll av servrarna | rule-jump-mgmt-allow | TBD | Ny |
| **F-07** | OUT | Alla servrar | Driftzonen (loggserver) | TCP/6514 | Host (nftables) | Central loggning över TLS | rule-syslog-tls-out | JA | Ny |
| **F-08** | OUT | Alla servrar | Extern DNS-server | UDP/53 | Cloud (NSG/FW) | Namnuppslag mot internet | secgrp-dns-out | TBD | Ny |
| **F-09** | OUT | Alla servrar | Extern tidskälla | UDP/123 | Cloud (NSG/FW) | Rätt tid, så att loggar/certifikat stämmer | secgrp-ntp-out | TBD | Ny |
| **F-10** | OUT | Alla servrar | Uppdateringsserver | TCP/443 | Cloud (NSG/FW) | Säkerhetsuppdateringar och patchning | secgrp-repo-update-out | TBD | Ny |
| **F-11** | OUT | Driftzonen | Hanterade system | TCP/TBD | Host (nftables) | Övervakning, backup och patchning | rule-mgmt-ops-allow | TBD | Under utredning |
| **F-12** | IN/OUT | Alla | Alla | ANY | Host/Cloud | Default Deny (allt annat nekas) | rule-default-drop-all | JA | Aktiv (Default Drop) |
