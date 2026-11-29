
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

### Vecka 7 – SELinux

| Tillfälle | Fråga/prompt till AI | Sammanfattning av AI-svar | Vad kontrollerade du själv? | Vad ändrade eller valde du bort? | Slutsats med egna ord |
|---|---|---|---|---|---|
| Vecka 7 – SELinux | Hur fungerar övergången mellan olika SELinux-domäner? | AI förklarade processkontext, filkontext och domänövergångar. | Kontrollerade zonvakts SELinux-kontext. | Jag tog informationen AI:n gav mig och utförde en egen analys [här](docs/jesper/docs/zonvakten/zonvakten-elev-43-notes.md)    | Genom en bra genomgång med min AI lärare kunde jag därfefter både ställa mot frågor om hur, var, varför istället för att ibland råka ge mig svaret. |
| Vecka 7 – AVC | Hur tolkar jag nekade operationer i SELinux? | AI förklarade hur AVC-meddelanden visar vilka operationer som nekas. | Undersökte nekade operationer för TCP-sockets och filåtkomst. | Hör ihop med tidigare logg | Hör ihop med tidigare logg |

### Vecka 8 – Incidentutredning

| Tillfälle | Fråga/prompt till AI | Sammanfattning av AI-svar | Vad kontrollerade du själv? | Vad ändrade eller valde du bort? | Slutsats med egna ord |
|---|---|---|---|---|---|
| 29/11 – Paketfångst | Hur analyserar jag innehållet i paketfångsten? | AI föreslog capinfos och tshark för att undersöka trafikens omfattning och protokoll. | Kontrollerade 768 paket och en inspelningstid på cirka 171 sekunder. | * | * |
| 29/11 – Baslinje | Vilken trafik kan betraktas som normal? | AI förklarade skillnaden mellan förväntad trafik och en verifierad baslinje. | Identifierade mina egna SSH-anslutningar. | Betraktade inte automatiskt all SSH-trafik som normal. | Mina egna SSH-anslutningar kan användas som en del av baslinjen. |
| 29/11 – ATT&CK | Hur klassificerar jag angreppsstegen? | AI förklarade skillnaden mellan T1046, T1110, T1078, T1021 och T1048. | Jämförde teknikerna med mina observationer i paketfångsten. | Valde att inte använda AI:s omskrivna svar utan behöll min egen formulering. | * |
| 29/11 – DNS-tunnling | Vilka konsekvenser kan DNS-tunnling ha? | AI förklarade att DNS-tunnling kan användas för informationsöverföring, men inte automatiskt bevisar att känslig information har läckt. | Verifierade DNS-tunnling genom flagginlämningen. | Skilde mellan möjlig och bevisad informationsläcka. | Känslig information kan ha skickats till angriparens server. |
| 29/11 – SSH-härdning | Vilka säkerhetsbrister kan ha möjliggjort angreppet? | AI föreslog kontroll av lösenordsautentisering, brandvägg och SELinux. | Kontrollerade sshd-konfigurationen och konstaterade att lösenordsautentisering fortfarande var aktiverad. | Förtydligade att det inte var bevisat att SELinux hade kunnat stoppa ändringen av nftables. | Lösenordsautentisering utgör en attackyta som kan minskas. |
| 29/11 – Felkonfiguration | Hur skiljer jag återkommande trafik från en portskanning? | AI föreslog att undersöka målport, tidsintervall och paketnummer. | Identifierade 35 paket mot TCP 1514 med cirka fem sekunders intervall. Verifierade felkonfigurationen genom U8.4. | Klassificerade trafiken som felkonfiguration istället för angrepp. | * |
| 29/11 – Portskanning | Hur verifierar jag att trafiken från port 44000 är en portskanning? | AI föreslog ett filter för initiala SYN-paket och visning av målportar. | Kontrollerade paketnummer, tidsstämplar och olika målportar. | Skilde mellan källport och målport. | Trafiken testar flera olika portar under kort tid. |
| 29/11 – Paketberäkning | Hur många SYN-paket innehåller flödet? | AI förklarade att paketnummer inte alltid följer ett regelbundet intervall och föreslog wc -l. | Räknade först fram 224 paket manuellt och verifierade sedan 221 paket med kommandot. | Korrigerade antalet till 221, varav 220 tillhör den tidigare skanningssekvensen. | * |
| 29/11 – Avvikelselista | Hur dokumenterar jag avvikelser i Markdown? | AI föreslog en tabell med tidpunkt, flöde, avvikelse, paketnummer, säkerhetsgrad och bedömning. | Sammanställde egna observationer från paketfångsten. | Lade själv till kolumnen verifiering för att dokumentera använda kommandon. | * |
| 29/11 – Instuderingsövningar | Hur kan lärarens lösningsförslag sammanställas? | AI hjälpte till att strukturera dokumentet, förenkla språket och formulera svaren utifrån lärarens lösningsförslag. | * | * | * |



## 2. Prompt, ordagrant - Har fått OK att använda egen mall

## 3. Råsvar, oredigerat - Har fått OK att använda egen mall

## 4. Rättelselogg - Har fått OK att använda egen mall

| Påst. nr | Påstående (kort) | Dom: stämmer/fel/ogrundat | Kommando som avgjorde | Faktiskt utfall | Feltyp | Ändrat till |
|---|---|---|---|---|---|---|
| 1 | | | | | | |

## 5. Utelämningslista

* Känslig information som IP addresser, nycklar, tokens
* personlig information som inte är mitt namn eller som redan finns från registreringen av konto




