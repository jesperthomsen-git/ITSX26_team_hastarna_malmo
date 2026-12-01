
| Tillfälle | Fråga/prompt till AI | Sammanfattning av AI-svar | Vad kontrollerade du själv? | Vad ändrade eller valde du bort? | Slutsats med egna ord |
|---|---|---|---|---|---|
| 1 – Subnetting | Jag frågade hur jag enklare kunde räkna ut nätverksadresser, broadcast och användbara IP-adresser. | AI visade en enklare metod med division och avrundning nedåt baserat på min logik| Jag gjorde egna uträkningar och jämförde med AI och ipcalc. | Jag rättade mina misstag och använde den metod som passade mig bäst. | Jag förstår nu logiken bättre och känner mig säkrare på att räkna själv. |

**MALL**
| Tillfälle | Fråga/prompt till AI | Sammanfattning av AI-svar | Vad kontrollerade du själv? | Vad ändrade eller valde du bort? | Slutsats med egna ord |
|---|---|---|---|---|---|
| 1 |---|---|---|---|---|



# Metodbilaga

## 1. Underlag som matades in

| Vecka | Filnamn                                                          | Uppladdad |
| ----- | ---------------------------------------------------------------- | --------- |
| 5     | Vecka 5 – studieguide: Centralloggning och spårbarhet.pdf        | 16/11     |
| 6     | Vecka 6 – studieguide: SOC-miljö och detektion-1.pdf             | 22/11     |
| 7     | Vecka 7 – studieguide: Härdning med Mandatory Access Control.pdf | 17/11     |
| 8     | Vecka 8 – studieguide: Incidentutredning i egen miljö.pdf        | 24/11     |


# min egna ai-usage

### Subnetting och brandväggar

| Tillfälle | Fråga/prompt till AI | Sammanfattning av AI-svar | Vad kontrollerade du själv? | Vad ändrade eller valde du bort? | Slutsats med egna ord |
|---|---|---|---|---|---|
| 16/11 – Subnetting | Hur kan jag enklare beräkna nätverksadresser, broadcast och användbara IP-adresser? | AI förklarade blockstorlekar och beräkningar utifrån prefixlängden. | Egna uträkningar jämfördes med AI och ipcalc. | Rättade felaktiga uträkningar. | Jag kom fram till att jag glömde att ta med -1 i uträkningen för broadcastaddressen |
| 16/11 – nftables | Hur tolkar jag informationen i en brandväggslogg? | AI förklarade källadress, måladress, portar och TCP-flaggor. | Granskade loggen och skrev en egen brandväggsregel. | Korrigerade källadressen och skillnaden mellan comment och log prefix. | Jag såg och förstod hur AI resonerade om nftable uppbyggnaden men höll mig till standarden som redan var lagd |

### Vecka 7 – SELinux och zonvakt

Arbetet dokumenterades under vecka 7. Journalutdraget för listen är daterat 19/11; exakta datum för övriga AI-tillfällen är inte fastställda.

Underlag: [Egna zonvakt-anteckningar](docs/zonvakten/zonvakten-elev-43-notes.md).

| Tillfälle | Fråga/prompt till AI | Sammanfattning av AI-svar | Vad kontrollerade du själv? | Vad ändrade eller valde du bort? | Slutsats med egna ord |
|---|---|---|---|---|---|
| Vecka 7 – Domänövergång | Hur fungerar övergången mellan SELinux-domäner och hur kontrollerar jag att zonvakt körs i rätt domän? | AI förklarade processkontext, filkontext, entrypoint och domänövergång. | Kontrollerade tjänstens konfiguration, processkontext med ps -eZ och filkontext med ls -Z. Anteckningarna beskriver övergången från init_t till zonvakt_t via zonvakt_exec_t. | Jag gick vidare från den generella förklaringen och undersökte min egen tjänst och policy. | Jag lärde mig att kontrollera både processens och programmets SELinux-kontext, inte bara att tjänsten är aktiv. |
| Vecka 7 – AVC och setopt | Varför nekas setsockopt() och vad innebär behörigheten setopt för zonvakt? | AI hjälpte mig att koppla AVC-nekandet till Python-anropet setsockopt() och SO_REUSEADDR. | Jämförde AVC-posten med Python-koden i main() och tjänstens omstartsproblem. Anteckningarna beskriver att nekandet stoppade körningen innan bind() och listen(). | Jag skilde mellan om SO_REUSEADDR är absolut nödvändigt för en TCP-server och att den befintliga Python-koden förväntar sig att anropet lyckas. | En behörighet kan behövas för den befintliga implementationen utan att vara ett absolut krav för alla TCP-servrar. |
| Vecka 7 – AVC och getattr | Betyder ett denied { getattr } att jag måste lägga till behörigheten? | AI hjälpte mig att skilja mellan ett observerat AVC-nekande och bevis för att nekandet orsakar ett funktionsfel. | Jämförde AVC för getattr på self:tcp_socket med traceback och audituppgifter för bind(), inklusive syscall=49 och exit=-13 (EACCES). | Jag drog inte slutsatsen att getattr orsakade bind-felet. Anteckningarna anger uttryckligen att behovet av getattr inte var slutgiltigt bevisat. | Ett AVC-nekande är inte ensamt tillräckligt skäl för att lägga till en behörighet. Orsak och funktionell påverkan måste verifieras separat. |
| Vecka 7 – AVC och listen | Varför kraschar zonvakt vid s.listen(5)? | AI hjälpte mig att jämföra SELinux-nekandet med Python-tracebacken och förklara vad listen gör för en TCP-server. | Kontrollerade journalutdraget från 19 november 14:53:32. Tracebacken pekade på s.listen(5) och AVC visade denied { listen } för zonvakt_t på self:tcp_socket. | Jag skilde detta från getattr: här pekade både traceback och AVC på samma nekade operation. | Underlaget visar att listen behövdes för att den aktuella tjänsten skulle kunna lyssna efter inkommande anslutningar. |
| Vecka 7 – Policygranskning och funktionstest | Hur avgör jag vilka policybehörigheter som ska behållas och hur kontrollerar jag att zonvakt fungerar? | AI hjälpte mig att granska policyförslag och väga dem mot AVC-underlag, funktionstester och least privilege. | Anteckningarna redovisar positivt test hej som gav svar från zonvakt och negativt test overtrad som nekades med Permission denied. Jag kontrollerade också att SSSD- och /etc/passwd-nekanden inte hindrade de verifierade funktionerna. | Jag valde bort extra behörigheter för SSSD och /etc/passwd eftersom de inte behövdes för de verifierade funktionerna. | Jag ska inte tillåta allt som audit2allow föreslår. Varje regel behöver motiveras av tjänstens faktiska behov och kontrolleras med funktionstest. |

**Egen reflektion – Vecka 7**

Under SELinux-arbetet använde jag AI som stöd för att förstå domänövergångar, läsa AVC-loggar och felsöka zonvakt. Jag jämförde AI:s förklaringar med faktiska AVC-poster, Python-tracebacks, tjänstens konfiguration och funktionstester.

Jag ifrågasatte särskilt om varje nekad behörighet verkligen behövdes. Arbetet med getattr visade att ett AVC-nekande inte automatiskt bevisar att behörigheten orsakar ett fel. För listen fanns däremot både ett tydligt AVC-nekande och en traceback som pekade på samma anrop.

Jag granskade även förslag från audit2allow i stället för att automatiskt godkänna dem. Nekanden för SSSD och /etc/passwd behölls utan extra tillstånd eftersom de inte hindrade de funktioner som verifierades.

Min slutsats är att AI var mest användbart som bollplank och förklarande stöd. Jag behövde själv jämföra förslagen med loggar och tester och avgöra vilka ändringar som faktiskt var motiverade.


### Vecka 8 – Incidentutredning

| Tillfälle | Fråga/prompt till AI | Sammanfattning av AI-svar | Vad kontrollerade du själv? | Vad ändrade eller valde du bort? | Slutsats med egna ord |
|---|---|---|---|---|---|
| 29/11 – Paketfångst | Hur analyserar jag innehållet i paketfångsten? | AI föreslog capinfos och tshark för att undersöka trafikens omfattning och protokoll. | Kontrollerade 768 paket och en inspelningstid på cirka 171 sekunder. | Jag utgick från verktygens faktiska utdata och undvek att dra slutsatser om innehåll som inte kunde utläsas ur fångsten. | Paketantal och inspelningstid beskriver fångstens omfattning, men bevisar inte i sig att trafiken är skadlig. |
| 29/11 – Baslinje | Vilken trafik kan betraktas som normal? | AI förklarade skillnaden mellan förväntad trafik och en verifierad baslinje. | Identifierade mina egna SSH-anslutningar. | Betraktade inte automatiskt all SSH-trafik som normal. | Mina egna SSH-anslutningar kan användas som en del av baslinjen. |
| 29/11 – ATT&CK | Hur klassificerar jag angreppsstegen? | AI förklarade skillnaden mellan T1046, T1110, T1078, T1021 och T1048. | Jämförde teknikerna med mina observationer i paketfångsten. | Valde att inte använda AI:s omskrivna svar utan behöll min egen formulering. | ATT&CK-tekniker ska kopplas till konkreta observationer; en möjlig klassificering är inte automatiskt bevis för att hela angreppskedjan har skett. |
| 29/11 – DNS-tunnling | Vilka konsekvenser kan DNS-tunnling ha? | AI förklarade att DNS-tunnling kan användas för informationsöverföring, men inte automatiskt bevisar att känslig information har läckt. | Verifierade DNS-tunnling genom flagginlämningen. | Skilde mellan möjlig och bevisad informationsläcka. | Känslig information kan ha skickats till angriparens server. |
| 29/11 – SSH-härdning | Vilka säkerhetsbrister kan ha möjliggjort angreppet? | AI föreslog kontroll av lösenordsautentisering, brandvägg och SELinux. | Kontrollerade sshd-konfigurationen och konstaterade att lösenordsautentisering fortfarande var aktiverad. | Förtydligade att det inte var bevisat att SELinux hade kunnat stoppa ändringen av nftables. | Lösenordsautentisering utgör en attackyta som kan minskas. |
| 29/11 – Felkonfiguration | Hur skiljer jag återkommande trafik från en portskanning? | AI föreslog att undersöka målport, tidsintervall och paketnummer. | Identifierade 35 paket mot TCP 1514 med cirka fem sekunders intervall. Verifierade felkonfigurationen genom U8.4. | Klassificerade trafiken som felkonfiguration istället för angrepp. | Mönster och sammanhang måste vägas in innan trafik klassificeras som ett angrepp. |
| 29/11 – Portskanning | Hur verifierar jag att trafiken från port 44000 är en portskanning? | AI föreslog ett filter för initiala SYN-paket och visning av målportar. | Kontrollerade paketnummer, tidsstämplar och olika målportar. | Skilde mellan källport och målport. | Trafiken testar flera olika portar under kort tid. |
| 29/11 – Paketberäkning | Hur många SYN-paket innehåller flödet? | AI förklarade att paketnummer inte alltid följer ett regelbundet intervall och föreslog wc -l. | Räknade först fram 224 paket manuellt och verifierade sedan 221 paket med kommandot. | Korrigerade antalet till 221, varav 220 tillhör den tidigare skanningssekvensen. | Jag verifierade den manuella beräkningen med ett kommando och rättade antalet utifrån resultatet. |
| 29/11 – Avvikelselista | Hur dokumenterar jag avvikelser i Markdown? | AI föreslog en tabell med tidpunkt, flöde, avvikelse, paketnummer, säkerhetsgrad och bedömning. | Sammanställde egna observationer från paketfångsten. | Lade själv till kolumnen verifiering för att dokumentera använda kommandon. | En avvikelse blir lättare att granska när observation, bedömning och verifieringsmetod redovisas separat. |
| 29/11 – Instuderingsövningar | Hur kan lärarens lösningsförslag sammanställas? | AI hjälpte till att strukturera dokumentet, förenkla språket och formulera svaren utifrån lärarens lösningsförslag. | Jämförde formuleringarna med lärarens lösningsförslag och behöll innehåll som stämde med underlaget. | Använde AI för struktur och språk, inte för att ersätta lösningsförslaget eller hitta på svar. | AI kan göra materialet lättare att läsa, men facit och egna kunskaper måste styra vad som lämnas in. |


### 30/11 – Begränsning av D7

| Tillfälle | Fråga/prompt till AI | Sammanfattning av AI-svar | Vad kontrollerade du själv? | Vad ändrade eller valde du bort? | Slutsats med egna ord |
|---|---|---|---|---|---|
| 30/11 – D7 | Hur begränsar och verifierar jag utgående HTTPS för paketuppdateringar? | AI hjälpte mig att resonera om destinationsbegränsning och positiva och negativa funktionstester. | Kontrollerade aktiv nftables-regel, körde dnf makecache --refresh för BaseOS, AppStream och Extras samt testade HTTPS mot example.com. Timeout och ZON-UT-DROP med DPT=443 bekräftade blockeringen. | Begränsade D7 till paketförrådets IP-adress i stället för att tillåta all utgående HTTPS. Dokumenterade att CDN-adressen kan förändras eller delas med andra tjänster. | En IP-baserad regel minskar angreppsytan men är inte samma sak som en domänbaserad begränsning. Både tillåten och nekad trafik behöver testas. |

Underlag: [Verifiering av D7](../../projektinlamning/Labbmiljo/04-testprotokoll/verifiering/verifiering-D7-elev-43.md).

### 1/12 – Individuell verifiering efter lärarfeedback

| Tillfälle | Fråga/prompt till AI | Sammanfattning av AI-svar | Vad kontrollerade du själv? | Vad ändrade eller valde du bort? | Slutsats med egna ord |
|---|---|---|---|---|---|
| 1/12 – D7 beständighet | Hur verifierar jag att min individuella D7-regel finns kvar efter omstart? | AI hjälpte mig att kontrollera systemd-tjänsten, nftables-konfigurationen och det aktiva regelverket. | Kontrollerade tjänstens status, `/etc/sysconfig/nftables.conf`, inkluderad `zon.nft`, syntax och aktivt regelverk. Jämförde även med tidpunkten för senaste omstarten. | Gjorde ingen extra omstart eftersom servern redan hade startats om efter regeländringen. | Jag kunde bekräfta att den begränsade D7-regeln fanns kvar efter omstart. |
| 1/12 – DNS | Hur verifierar jag tillåten och nekad DNS-trafik över UDP och TCP? | AI föreslog separata funktionstester mot tillåtna och otillåtna DNS-servrar samt kontroll av brandväggsloggar. | Testade DNS mot 185.12.64.1 och 185.12.64.2. Testade nekad UDP- och TCP-trafik mot 1.1.1.1 och kontrollerade ZON-UT-DROP, protokoll och port 53. | Använde befintliga verktyg i stället för att installera nya program. | DNS-svar och brandväggsloggar gav underlag för både tillåten och blockerad trafik. |
| 1/12 – NTP | Hur verifierar jag att rätt NTP-server används och att en otillåten server blockeras? | AI föreslog kontroll av chronys aktiva tidskälla och ett separat test mot en otillåten NTP-destination. | Kontrollerade `chronyc -n sources`, såg 213.239.239.164 som vald tidsserver med Reach 377 och kontrollerade loggen efter ett separat UDP-test mot 162.159.200.1:123. | Python-testet gav PermissionError. Jag använde därför ZON-UT-DROP med PROTO=UDP och DPT=123 för att verifiera att paketet blockerades. | Ett felmeddelande från klienten räcker inte ensamt för att fastställa orsaken; brandväggsloggen gav det avgörande stödet. |
| 1/12 – Loggtrafik | Hur verifierar jag att TCP/514 är blockerad medan TCP/6514 används för krypterad loggning? | AI föreslog ett negativt TCP-test och kontroll av brandväggsloggen. | Testade TCP/514 och fick timeout (124). Kontrollerade ZON-UT-DROP och extraherade målporten med `grep -o`. | Den första visningen av loggraden visade DPT=51 trots att sökningen avsåg DPT=514. Jag gjorde en separat extraktion av fältet och fick DPT=514. | När loggutdata såg motsägelsefulla ut kontrollerade jag det enskilda fältet innan jag drog slutsatsen. Tidigare positivt test mot TCP/6514 fanns sedan tidigare. |
| 1/12 – DHCP | Hur kan DHCP-status kontrolleras utan att riskera nätverksanslutningen? | AI föreslog att kontrollera NetworkManager-loggar efter DHCP-händelser. | Kontrollerade `journalctl -u NetworkManager -b` och såg att eth0 fick en DHCP-lease med en tilldelad IP-adress. | Avstod från aktiva DHCP-tester eftersom de kunde störa nätverksanslutningen. | DHCP-lease är bekräftad, men loggen verifierar inte ensam de specifika D6-brandväggsreglerna. |
| 1/12 – Dokumentation efter feedback | Hjälp mig sammanställa testresultat, begränsningar och slutsatser utan att markera oprövade flöden som godkända. | AI hjälpte till att strukturera testresultat, begränsningar och slutsatser i verifieringens README. | Jämförde sammanställningen med egna kommandoutdata, journalctl-loggar och tidigare testprotokoll. | Behöll ej verifierade flöden som begränsningar och skilde mellan direkt testresultat och loggbaserad verifiering. | Dokumentationen måste visa både vad som faktiskt verifierats och vad som fortfarande är okänt eller ofullständigt. |

### Egen reflektion – 1/12

Jag använde AI som stöd för att planera verifiering, tolka kommandoutdata och strukturera dokumentationen efter lärarens feedback. Jag genomförde själv testerna och jämförde resultaten med brandväggsloggar, systemkonfiguration och aktiva regler.

Jag ifrågasatte resultat när utdata inte stämde, bland annat vid kontrollen av TCP/514. Jag gjorde en separat extraktion av målporten innan jag dokumenterade resultatet. När ett NTP-test gav PermissionError använde jag brandväggsloggen för att kontrollera om paketet faktiskt hade blockerats.

Jag avstod från aktiva DHCP-tester för att inte riskera nätverksanslutningen och dokumenterade därför D6 som delvis verifierad. Jag markerade inte flöden som godkända när underlag saknades.

Min slutsats är att AI kan hjälpa till med felsökning och dokumentation, men att jag själv måste kontrollera resultat, ifrågasätta avvikelser och tydligt skilja mellan testbevis och antaganden.




## 2. Prompt, ordagrant - Har fått OK att använda egen mall

## 3. Råsvar, oredigerat - Har fått OK att använda egen mall

## 4. Rättelselogg - Har fått OK att använda egen mall

| Påst. nr | Påstående (kort) | Dom: stämmer/fel/ogrundat | Kommando som avgjorde | Faktiskt utfall | Feltyp | Ändrat till |
|---|---|---|---|---|---|---|
| 1 | | | | | | |

## 5. Utelämningslista

* Känsliga IP-adresser som identifierar den egna labbservern, nycklar, tokens och andra autentiseringsuppgifter utelämnas. Publika tjänsteadresser som behövs för att förstå testresultaten kan anges.
* personlig information som inte är mitt namn eller som redan finns från registreringen av konto




