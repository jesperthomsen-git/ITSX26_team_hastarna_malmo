# Individuell verifiering – elev-35

Utförd av Edvin Pihl den 3 december 2026.
Tidsangivelser i testunderlaget är UTC.

## Metod

Testskriptet är hämtat från vecka 4-studieguidens sida 7.
Testfall med förväntat utfall skrevs före körningen.
Inkommande tester kördes från jump (172.20.1.2) mot
elev-35 (172.20.1.135). Utgående tester kördes på elev-35.

Skriptet provar TCP-anslutningar med tre sekunders timeout.
Resultaten jämfördes med paketfångst, brandväggsloggar och regelräknare.
Timeout ensam betraktas inte som bevis för att den lokala brandväggen nekat.

## Resultat

| Test | Förväntat | Faktiskt | Bedömning |
|---|---|---|---|
| Jump till elev-35 TCP 22 | Öppen | Öppen | Förväntat; TCP-handskakning i fångsten |
| Jump till elev-35 TCP 80 | Tyst | Tyst | Bekräftat med fångst och ZON-IN-DROP |
| Jump till elev-35 TCP 7535 | Tyst | Tyst | Bekräftat med fångst och ZON-IN-DROP |
| Jump till elev-35 TCP 9000 | Tyst | Tyst | Bekräftat med fångst och ZON-IN-DROP |
| Elev-35 till portal 10.40.4.10 TCP 80 | Öppen | Tyst | Avvikelse, se nedan |
| Elev-35 till DNS 185.12.64.1 TCP 53 | Öppen | Öppen | Förväntat |
| Elev-35 till loggserver 172.20.1.58 TCP 6514 | Öppen | Öppen | Förväntat på TCP-nivå |
| Elev-35 till loggserver TCP 514 | Tyst | Tyst | Bekräftat med ZON-UT-DROP |
| Elev-35 till 146.75.122.132 TCP 443 | Öppen | Öppen | Förväntat på TCP-nivå |
| Elev-35 till portal TCP 81 | Tyst | Tyst | Bekräftat med ZON-UT-DROP |

## F4-avvikelse

Anslutningen till 10.40.4.10:80 gav timeout.
F4-regelns accept-räknare och separat paketfångst visar att
SYN-paketen tillåts lokalt och lämnar eth2 med källa 10.40.4.42.
Inget svar syns i fångsten. Flödets funktion är därför inte verifierad.
Orsaken på målservern eller nätvägen är inte fastställd.
Se f4-avvikelse.md och f4-felsokning.pcap.

## Rättat regelverk

En kopia av serverns sparade regelverk finns i zon.nft:
- TCP 80 och 7535 tillåts från ctf 172.20.1.10.
- D4 begränsas till 213.239.239.166 UDP 123.
- D7 är begränsad till 146.75.122.132 TCP 443.
- Tillåtelsen för TCP 514 är borttagen; TCP 6514 behålls.
- Kedjan ut innehåller ct state invalid drop.

## Avgränsning

TCP-testet mot 6514 bevisar inte TLS eller central loggleverans.
TCP-testet mot 443 bevisar inte en fullständig paketuppdatering.
UDP-flöden och tillåtna anslutningar från ctf testas inte av dessa CSV-körningar.

## Underlag

- test.sh: testskript
- testfall-jump.csv och testfall-ut.csv: förväntade utfall
- protokoll-jump.csv och protokoll-ut.csv: faktiska utfall
- jump-brandvaggslogg.txt och ut-brandvaggslogg.txt: nekade flöden
- jump-test.pcap och jump-paketutdrag.txt: inkommande trafik
- regler-fore-ut.txt och regler-efter-ut.txt: regelräknare
- f4-*: separat felsökning av portalflödet

## AI-stöd

ChatGPT användes för att tolka instruktionerna, föreslå regeländringar,
formulera testfall och sammanställa resultaten.
Edvin utförde kommandona och testkörningarna.
