# 03 AI-användningslogg

## tillitsregler
| Tillfälle | Fråga/prompt till AI | Sammanfattning av AI-svar | Vad kontrollerade du själv? | Vad ändrade eller valde du bort? | Slutsats med egna ord |
|---|---|---|---|---|---|
| 1 | Skapa tillitsregler baserat på adressplanen enligt Zero Trust Architecture. Ta hänsyn till nätverkssegmentering, trafikstyrning, kryptering, nätverksresiliens, synlighet och analys, automatisering samt styrning. | AI föreslog att nätverket ska delas upp i segment och att åtkomst begränsas efter behov. Trafik bör styras och krypteras, nätverket ska kunna återhämta sig vid störningar och aktivitet bör övervakas. Åtgärder kan automatiseras och reglerna bör ses över regelbundet. | Jag behöver jämföra förslagen med adressplanen och kontrollera att segment, system och åtkomstbehov stämmer. Eftersom adressplanen inte ingick här kunde jag inte kontrollera några specifika adresser eller flöden. | Jag skulle ta bort eller ändra regler som inte stöds av adressplanen eller verksamhetens behov. Jag skulle också undvika att ange specifika IP-adresser eller portar utan underlag. | AI kan hjälpa till att strukturera förslag på tillitsregler, men reglerna måste anpassas och kontrolleras mot den faktiska adressplanen innan de används. |
### Egen reflektion

Jag använde AI som stöd för att strukturera ett förslag på tillitsregler utifrån Zero Trust-principer. AI:s svar behöver dock kontrolleras mot adressplanen och de faktiska behoven i nätverket. Jag kunde därför inte använda generella förslag som färdiga regler utan att först kontrollera och anpassa dem.


## Zonförslag
| Tillfälle | Fråga/prompt till AI | Sammanfattning av AI-svar | Vad kontrollerade du själv? | Vad ändrade eller valde du bort? | Slutsats med egna ord |
|---|---|---|---|---|---|
| 2 | Föreslå var zonerna DMZ, applikation, data, drift och klienter kan placeras i den angivna adressplanen för `10.40.0.0/16`. | En möjlig placering är klienter i `10.40.16.0/21` och drift/management i `10.40.29.0/24`, eftersom dessa nät redan har motsvarande syften. Applikations- och dataservrar kan placeras i `10.40.0.0/20`, men bör vid behov delas upp i mindre separata subnät. `10.40.128.0/17` är märkt som extern/integrationszon och kan vara en utgångspunkt för integrationssystem, men bör inte automatiskt betraktas som en DMZ. | Jag jämförde zonförslagen med syftena som redan anges i adressplanen. Jag behöver också kontrollera vilka system och trafikflöden som ska finnas i varje zon innan jag bestämmer exakta subnät. | Jag valde bort att behandla hela `10.40.128.0/17` som DMZ, eftersom det är ett mycket stort nät och adressplanen beskriver det som en extern/integrationszon. Jag angav inte heller exakta nya prefix för applikation och data utan mer information om behoven. | Adressplanen ger en grund för att placera klienter och drift, men applikationer, data och DMZ bör separeras tydligare innan reglerna fastställs. Zonernas placering behöver även stämma med vilka system som ska kommunicera med varandra. |

<<<<<<< HEAD
## Detektioner, Playbooks och Nedbrytning  
| Tillfälle | Fråga/prompt till AI | Sammanfattning av AI-svar | Vad kontrollerade du själv? | Vad ändrade eller valde du bort? | Slutsats med egna ord |
|---|---|---|---|---|---|
| 1. Nedbrytning av detektioner (D1, D2, D3) | Jag gav AI mallen och mina egna loggrader och mätningar och bad den hjälpa mig skriva ihop dem. | AI skrev utkastet i mallens form och räknade om mina antal till träffar per timme. | Jag gjorde själv alla sökningar och räknade träffarna i Discover (61 och 2 för D1, 0 för D2, 8 och 43 för D3). Jag valde rätt index och tid och kollade fältnamnen. | Jag rättade fel index och tidsfönster. Sådant jag inte mätt skrev jag inte in. | Brus ska mätas, inte gissas. Regel 5710 larmar för ofta, så 5712 är bättre. |
| 2. Playbooks D1, D2, D3 | Jag bad AI skriva ett utkast till playbooks med NIST:s fyra faser. | AI skrev utkast med faserna och när man ska eskalera eller avfärda. | Jag läste varje steg mot det jag själv sett i loggarna och kollade att faserna hålls isär. | Jag lät inte AI skriva "testad av" och datum. Det ska fyllas i av den som testar. | En playbook ska kunna följas av en främling, och varje avfärdande behöver ett skäl som går att kolla i loggen. |
| 3. Triagelogg | Jag bad AI formulera tre triageposter av mina loggrader. | AI delade upp dem i vad som hände, vad som berördes och vad som ska göras. | Jag kollade att observationen bara är det som står i loggen. Jag jämförde tiderna i D2 med `date` efter mitt eget test. | Jag tog bort sådant jag inte kunde bevisa. | Observation är det jag ser. Slutsats är det jag drar av det. De ska hållas isär. |
=======


## 2026-12-01 – Kompletterande verifiering och dokumentation

| Tillfälle | Fråga/prompt till AI | Sammanfattning av AI-svar | Vad kontrollerade du själv? | Vad ändrade eller valde du bort? | Slutsats med egna ord |
|---|---|---|---|---|---|
| 1 – D7 beständighet | Hur verifierar jag att den begränsade D7-regeln finns kvar efter omstart? | AI föreslog kontroll av nftables-tjänsten, konfigurationsfilen, automatisk start och aktivt regelverk. | Kontrollerade systemd-konfigurationen, `/etc/sysconfig/nftables.conf`, `zon.nft`, tjänstens aktiveringsstatus och syntax. Kontrollerade även senaste systemstarten. | En ny omstart genomfördes inte eftersom servern redan hade startats om efter D7-ändringen. | D7 är begränsad till den avsedda IP-adressen och porten. Regeln finns kvar efter omstart. |
| 2 – D3 DNS | Hur verifierar jag tillåten och nekad DNS-trafik över UDP och TCP? | AI föreslog separata funktionstester mot tillåtna och otillåtna DNS-servrar samt kontroll av nftables-loggar. | Testade båda tillåtna DNS-servrarna över UDP. Testade nekad UDP- och TCP-trafik mot 1.1.1.1 och kontrollerade ZON-UT-DROP, protokoll och port 53. | Använde befintliga verktyg (`host`) istället för att installera nya program. | Både tillåten och nekad DNS-trafik kunde verifieras. Loggarna bekräftade blockeringarna. |
| 3 – D4 NTP | Hur verifierar jag att NTP endast tillåts mot den angivna tidsservern? | AI föreslog att kontrollera chronys aktiva tidskälla och testa en otillåten NTP-destination. | Kontrollerade `chronyc -n sources` och verifierade att 213.239.239.164 var vald tidsserver. Skickade en separat UDP-förfrågan och kontrollerade brandväggsloggen. | När Python-testet gav PermissionError användes loggen för att verifiera att paketet faktiskt blockerades. | NTP fungerar mot den tillåtna servern och nekad trafik bekräftades genom ZON-UT-DROP. |
| 4 – D5 loggtrafik | Hur verifierar jag att klartextport 514 är blockerad medan TLS-port 6514 är tillåten? | AI föreslog ett negativt TCP-test och kontroll av brandväggsloggen. | Testade TCP/514 och fick timeout (124). Kontrollerade loggarna och verifierade målporten med en exakt sökning. | AI:s första loggfilter gav ett missvisande resultat eftersom DPT=514 delvis matchade DPT=51. Jag använde `grep -w` och `grep -o` för att verifiera exakt port. | Klartextporten är blockerad och loggningen bekräftar rätt målport. Tidigare positivt test mot 6514 är godkänt. |
| 5 – D6 DHCP | Hur kan DHCP-verifieringen dokumenteras utan att riskera nätverksanslutningen? | AI föreslog kontroll av NetworkManager-loggar och DHCP-händelser. | Kontrollerade DHCP-loggar efter aktuell systemstart och identifierade en tilldelad adress på eth0. | Avstod från aktiva DHCP-tester eftersom de kunde störa nätverksanslutningen. | DHCP är delvis verifierad. De specifika D6-reglerna är fortfarande inte fullständigt testade. |
| 6 – Sammanställning och dokumentation | Hjälp mig sammanställa verifieringsresultaten och kontrollera att README överensstämmer med testprotokollen. | AI föreslog en sammanställning av testresultat, begränsningar och slutsatser samt en uppdaterad ändringshistorik. | Jämförde testresultaten med faktiska kommandoutdata, journalctl-loggar och nftables-regler. Granskade dokumentationen på GitHub. | Behöll ej verifierade flöden som öppna begränsningar istället för att markera dem som godkända. | Dokumentationen ska skilja mellan genomförda tester, verifierade resultat och kvarstående testluckor. |
| 7 – Teamets ansvarsfördelning | Hjälp mig identifiera vad som återstår i elev-05:s korrelationsrapport. | AI identifierade ofullständiga tidsstämplar och verifieringar som behövde kompletteras. | Jämförde rapportens uppgifter med den dokumenterade korrelationsanalysen och Wazuh-resultaten. | Lät elev-05 ansvara för sin egen komplettering istället för att fylla i uppgifter utan tillgång till hans verifieringsunderlag. | Varje teammedlem ansvarar för att verifiera och dokumentera sina egna resultat. |

### Egen reflektion

AI användes som stöd för felsökning, verifieringsplanering och dokumentation. Jag(elev-43) genomförde själv testerna på labbservern och jämförde resultaten med faktiska nftables-loggar och konfigurationsfiler.

Jag ifrågasatte även AI:s slutsatser när resultaten inte stämde, exempelvis vid portfiltreringen för TCP/514 och när en ny omstart föreslogs trots att servern redan hade startats om efter ändringen.

Jag valde att dokumentera begränsningar öppet istället för att påstå att samtliga flöden var verifierade.

Arbetet resulterade i kompletterade testprotokoll, verifiering av D7:s beständighet och en uppdaterad README.

| Tillfälle | Fråga/prompt till AI | Sammanfattning av AI-svar | Vad kontrollerade du själv? | Vad ändrade eller valde du bort? | Slutsats med egna ord |
|---|---|---|---|---|---|
| 2026-12-03 | Hjälp mig att korrigera spårbarhetslistan under 05-loggstrategi. | AI jämförde adressplanen, flödestabellen, regelverket och verifieringsunderlagen. Föreslog korrigerade adresser, portar, flödes-ID:n och verifieringsstatusar. | Jag kontrollerade att ADR 002 fortfarande var aktuell | Inaktuella adresser, portar och flödes-ID:n ersattes i dokumentationsförslaget. Ej verifierade flöden markerades som sådana. | Spårbarhetslistan ska återspegla labbmiljön och tydligt skilja mellan beslutade, implementerade och verifierade regler. Dokumentationsändringar är inte bevis för fungerande implementation. |


##### uppdateringar:
2026-12-01 jesperthomsen-git@elev-43: lagt till ## 2026-12-01 – Kompletterande verifiering och dokumentation
2026-12-03 jesperthomsen-git@elev-43: lagt till ny Ai usage angående hjälp med spårbarhetslistan
