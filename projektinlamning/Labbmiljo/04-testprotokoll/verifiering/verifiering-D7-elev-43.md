# Verifiering av D7 – elev-43

**Datum:** 2026-11-30

## Åtgärd

D7 begränsades från utgående HTTPS till samtliga
destinationer till en specifik IP-adress för
Rocky Linux paketförråd.

Paketförråden BaseOS, AppStream och Extras
konfigurerades för direktanslutning över HTTPS.

## Motivering

Minska angreppsytan och tillämpa minsta privilegium.

## Verifiering

| Kontroll | Kommando | Förväntat | Faktiskt resultat | Status |
|---|---|---|---|---|
| Aktiv brandväggsregel | sudo nft list ruleset | D7 begränsad till 146.75.122.132:443 | Överensstämmer | Godkänd |
| Paketuppdateringar | sudo dnf makecache --refresh | Samtliga tre förråd nås | Metadata cache created | Godkänd |
| Otillåten HTTPS | curl -4 -I --connect-timeout 5 https://example.com | Timeout | Timeout och ZON-UT-DROP med DPT=443 | Godkänd |
| Beständighet | uptime -s och sudo nft list ruleset | D7 fortfarande aktiv | Omstart 2026-12-01 15:06:04, korrekt D7-regel aktiv | Godkänd |

## Rådata

### sudo dnf makecache --refresh

Rocky Linux 9 - BaseOS          25 kB/s | 4.3 kB     00:00
Rocky Linux 9 - AppStream       28 kB/s | 4.8 kB     00:00
Rocky Linux 9 - Extras          18 kB/s | 3.1 kB     00:00

### Negativt svar: curl -4 -I --connect-timeout 5 https://example.com
curl: (28) Failed to connect to example.com port 443: Connection timed out


Verifiering: 
Nov 30 19:20:49 elev-43 kernel: ZON-UT-DROP IN= OUT=eth0 SRC=178.105.121.88 DST=172.66.147.243 LEN=60 TOS=0x00 PREC=0x00 TTL=64 ID=33861 DF PROTO=TCP SPT=51606 DPT=443 WINDOW=64240 RES=0x00 SYN URGP=0


## Begränsning

Paketförrådets IP-adress tillhör ett CDN och kan
förändras eller delas med andra tjänster.
Regeln begränsar destinationen, inte domännamnet.

## Slutsats

D7 har begränsats enligt principen om minsta
privilegium.

- Tillåten trafik: Samtliga tre paketförråd fungerar.
- Otillåten trafik: HTTPS mot annan destination blockeras.
- Brandväggsloggen bekräftar blockeringen genom
  ZON-UT-DROP, PROTO=TCP och DPT=443.

Både positivt och negativt funktionstest är godkända.




##### uppdateringar:
2026-12-01 jesperthomsen-git@elev-43: tagit bort `| Beständighet | Kontroll efter omstart | D7 fortfarande aktiv | Ej testat | Kvarstår | och lagt ` till `| Beständighet | uptime -s och sudo nft list ruleset | D7 fortfarande aktiv | Omstart 2026-12-01 15:06:04, korrekt D7-regel aktiv | Godkänd |`


