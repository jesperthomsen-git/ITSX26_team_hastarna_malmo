# Playbooks och triagelogg – Team 4 Hästarna (D1, D2, D3 och D4)

---

# Playbook D1 – Brute force mot SSH

**Monitor:** `Brute force SSH elev-10 (T1110)` (regel 5710/5712, se nedbrytning, händelse 1)
**Testad av:** (elev-10) · **Datum:** (11/11-2026)

## 1. Förberedelse
- Monitorn är Enabled och vi vet hur ofta den normalt larmar (5710 cirka 115 per timme, 5712 cirka 4 per timme i normaltrafik, mätt 11 nov 08:05-08:37).
- Vi har adressplanen till hands, så vi kan se vilken zon en källadress tillhör och om den är en känd källa (till exempel ctf-servern 172.20.1.10 vid övningar).
- Åtkomst till Discover (`wazuh-alerts-*`) och till servern via jump. Vi vet vem i teamet som triagerar och vem som får blockera.

## 2. Upptäckt och analys
1. Anteckna tid, `rule.id`, server (`location`), `data.srcip` och `data.srcuser` från larmet. Skriv bara det som står i loggen.
2. Räkna hur många försök och under hur lång tid (Discover, samma `data.srcip`).
3. **Sök utan serverfilter** (`data.srcip: <IP>`): träffar samma adress fler servrar?
4. Sök efter lyckad inloggning från samma adress (`rule.id: 5715` och samma `data.srcip`) efter försöken.
5. Jämför adressen mot adressplanen och mot kända tester (chattmeddelande med tid).

**Eskalera (till Peter/teamets ansvarige) om något av detta stämmer:**
- en lyckad inloggning från samma adress efter misslyckade försök,
- samma adress träffar flera servrar,
- adressen finns inte i adressplanen och är inte en känd källa,
- en ny användare eller ett root-kommando syns efter försöken (D3).

**Avfärda som falsklarm/legitimt om allt detta stämmer:**
- adressen är en känd testkälla eller ligger i en zon där sådan trafik förväntas (adressplanen, eller chattmeddelande med tidsstämpel),
- ingen lyckad inloggning från adressen,
- loggen kommer från normaltrafiken (`normal.log`).
Skriv alltid ett skäl som någon annan kan kontrollera (sökning, adress, tidsstämplat meddelande).

## 3. Begränsning, utrotning och återställning
- **Begränsa:** blockera adressen i paketfiltret (nftables) och i molnbrandväggen. Lås kontot om det fanns en lyckad inloggning.
- **Utrota:** vid lyckad inloggning: byt lösenord/nycklar, leta efter nya användare (`last`, `sudo ausearch`), avsluta okända sessioner.
- **Återställ:** ta bort blockeringen först när hotet är borta, och kontrollera att tjänsten fungerar (SSH från jump).

## 4. Aktiviteter efter incidenten
- Skriv en post i triageloggen (observation och slutsats i olika fält).
- Justera monitorn om den larmade för ofta eller missade något (tröskel, tidsfönster).
- Uppdatera brus och falsklarmsrisk i nedbrytningen. Anteckna vad vi lärde oss.

---

# Playbook D2 – Zonöverträdelse (blockerad utgående trafik)

**Monitor:** `Zonöverträdelse elev-10 (ZON-UT-DROP)` (se nedbrytning, händelse 2)
**Testad av:** (elev-10) · **Datum:** (11/11-2026)

## 1. Förberedelse
- Monitorn söker i `wazuh-archives-*` på `data.action: "ZON-UT-DROP"` för vår server. Mätt 9-11 nov: 0 träffar i normaltrafik (0,53 timmar) och 4 träffar på 50 timmar, alla våra egna tester.
- Uppdatering 16 nov: efter 11 nov syns fler stoppade anslutningar. En stor topp den 12 nov och mindre toppar varje dag därefter. De senaste raderna visar att elev-10 själv får utgående trafik till 172.20.1.142 på port 80 stoppad. Därför ska träffmängden mätas om innan falsklarmsrisken anses vara låg.
- Vi har flödestabellen (D1-D7) och adressplanen, så vi kan se vad som är tillåtet.
- Åtkomst till servern för att kontrollera processer och `audit.log`.

## 2. Upptäckt och analys
1. Anteckna tid, `data.srcip`, `data.dstip`, `data.dstport` och protokoll.
2. **Sök utan serverfilter** (`data.action: "ZON-UT-DROP"`): försöker andra servrar samma mål?
3. Kolla vad som försökte ansluta: på servern, `sudo ausearch -ts recent -i` och `ss -tp`, och leta efter program och konto.
4. Upprepas det med jämna mellanrum mot samma mål? (jämför med U6.5, ATT&CK T1071.001)
5. Jämför målet med flödestabellen: saknas det ett flöde som borde finnas?

**Eskalera om något av detta stämmer:**
- upprepade försök mot samma okända externa mål, särskilt med jämna mellanrum (beaconing),
- ett okänt program eller ett tjänstekonto försöker nå internet,
- det sker tillsammans med ett root-kommando (D3) eller en misstänkt inloggning (D1).

**Avfärda om allt detta stämmer:**
- det är ett känt test (till exempel `timeout 3 bash -c 'echo > /dev/tcp/...'` med tidsstämpel i chatten eller terminalen),
- eller en känd tjänst som saknar en regel i flödestabellen (då är det en ändring i regelverket, inte en incident).
Skriv alltid ett skäl som någon annan kan kontrollera.

## 3. Begränsning, utrotning och återställning
- **Begränsa:** trafiken är redan stoppad av paketfiltret. Behåll blockeringen. Stoppa programmet eller tjänsten som försökte (`systemctl stop <tjänst>`), och lås kontot vid misstanke.
- **Utrota:** ta bort det som startade anslutningen (okänt program, cron-jobb, tjänst) och kontrollera nya användare och uppgifter.
- **Återställ:** om det var en legitim tjänst: lägg till ett flöde i flödestabellen med motivering, testa, och verifiera att larmet slutar.

## 4. Aktiviteter efter incidenten
- Skriv en post i triageloggen.
- Uppdatera flödestabellen eller monitorn om det behövs. Notera brus och falsklarmsrisk i nedbrytningen.
- Skriv vad vi lärde oss (till exempel vilket program försökte och varför).

---

# Playbook D3 – Kommando som körs som root (sudo)

**Monitor:** `T1548-Sudo and Sudo Caching elev-43` (regel 5402, se nedbrytning, händelse 3)
**Testad av:** (elev-43) · **Datum:** (11/11-2026)

## 1. Förberedelse
- Monitorn är Enabled, tidsramen är 5 minuter och triggern är IS ABOVE 0.
- Vi vet hur ofta den normalt larmar: cirka 15 larm per timme i normaltrafik (8 larm på 32 minuter, mätt 11 nov 08:05-08:37), nästan alla läsande kommandon från student.
- Vi vet vilka konton som får använda sudo (student har `(ALL) ALL`) och vilka kommandon som är normalt arbete.
- Åtkomst till Discover och till servern via jump. Vi vet vem som triagerar.

## 2. Upptäckt och analys
1. Anteckna tid, server (`location`), vem som körde (`data.srcuser`), som vem (`data.dstuser`) och kommandot (`data.command`). Skriv bara det som står i loggen.
2. Titta på vad kommandot gör: ett läsande eller känt administrationskommando (till exempel `nft list ruleset`, `tail -n 50 /var/log/secure`, `dnf`, `systemctl status`) eller något oväntat (till exempel `useradd`, `chmod`, `rm`, `systemctl stop`, `nmap`).
3. **Sök utan serverfilter** (`rule.id: 5402 and data.srcuser: <konto>`): gör samma konto sudo på flera servrar?
4. Titta på vad som hände före och efter: misslyckade eller ovanliga inloggningar (D1, regel 5712 och 5715) och stoppad utgående trafik (D2) från samma server.

**Eskalera om något av detta stämmer:**
- kommandot ändrar användare, rättigheter eller loggar (`useradd`, `chmod`, `rm` på loggfiler, `systemctl stop rsyslog`/`auditd`),
- kommandot skannar eller undersöker nätet (till exempel `nmap`) och ingen i teamet har sagt att det är ett test,
- sudo sker direkt efter en misslyckad eller ovanlig inloggning,
- kontot är inte ett konto som ska använda sudo,
- samma konto gör ovanliga kommandon på flera servrar.

**Avfärda om allt detta stämmer:**
- kommandot är ett läsande eller känt administrationskommando,
- det körs av ett konto som får använda sudo, från en vanlig terminal (`data.tty: pts/0`),
- det går att kontrollera (teamets chatt med tidsstämpel, eller att kommandot ingår i en känd uppgift, till exempel att ladda `zon.nft`).
Skriv alltid ett skäl som någon annan kan kontrollera.

## 3. Begränsning, utrotning och återställning
- **Begränsa:** lås kontot eller ta bort sudo-rättigheten om det är misstänkt. Avsluta pågående sessioner.
- **Utrota:** kontrollera ändringar som kommandot gjort (nya användare, ändrade filer, stoppade tjänster) och återställ dem.
- **Återställ:** kontrollera att `rsyslog` och `auditd` körs och att loggar fortfarande skickas till loggservern.

## 4. Aktiviteter efter incidenten
- Skriv en post i triageloggen.
- Justera monitorn eller undanta kända läsande kommandon om den larmar för ofta. Anteckna vad vi lärde oss.

---

# Playbook D4 – Upprepade SELinux-nekanden

**Monitor:** `D4 - Upprepade SELinux-nekanden` (regel 100200, se nedbrytning, händelse 4)  
**Testad av:** (elev-43) · **Datum:** (01/12-2026)

## 1. Förberedelse

- Monitorn är Enabled, tidsramen är 5 minuter och triggern är minst 5 matchande händelser.
- Vi vet hur ofta regeln träffar i normaltrafik: 0 träffar under 48 timmar före testet.
- Vi har härdningsrapporten och SELinux-policyn till hands, så vi kan kontrollera vilka operationer tjänsten får utföra.
- Åtkomst till Discover (`wazuh-alerts-*`) och till servern via jump. Vi vet vem som triagerar.

## 2. Upptäckt och analys

1. Anteckna tid, `rule.id`, server (`location`) och relevant `full_log`. Skriv bara det som står i loggen.
2. Identifiera process (`comm`), källdomän (`scontext`), målkontext (`tcontext`) och nekad operation.
3. Räkna antalet nekanden och kontrollera under hur lång tid de inträffade.
4. **Sök utan serverfilter** (`rule.id: 100200`): förekommer liknande nekanden på andra servrar?
5. Kontrollera SELinux-läget med `getenforce` och granska lokala händelser med `sudo ausearch -m AVC -ts recent -i`.
6. Jämför händelserna med kända säkerhetstester, administrationsarbete och andra detektioner (D1, D2 och D3).

**Eskalera om något av detta stämmer:**

- en tjänst försöker upprepade gånger komma åt skyddade filer utan känd anledning,
- en okänd process genererar upprepade nekanden,
- nekandena sammanfaller med misstänkta inloggningar, root-kommandon eller blockerad utgående trafik,
- liknande oväntade nekanden förekommer på flera servrar.

**Avfärda som legitim aktivitet om allt detta stämmer:**

- händelserna kommer från ett känt säkerhetstest eller dokumenterat administrationsarbete,
- processen och den nekade operationen överensstämmer med testets förväntade resultat,
- SELinux verkställer fortfarande säkerhetspolicyn,
- aktiviteten kan bekräftas med tidsstämplade loggar eller testprotokoll.

Skriv alltid ett skäl som någon annan kan kontrollera.

## 3. Begränsning, utrotning och återställning

- **Begränsa:** operationen är redan nekad av SELinux. Behåll Enforcing-läget. Isolera berörd tjänst vid misstänkt aktivitet efter godkännande av ansvarig.
- **Utrota:** identifiera orsaken till nekandena. Undersök felkonfigurationer, oväntade processer och otillåtna ändringar. Ändra inte säkerhetspolicyn enbart för att få nekandena att upphöra.
- **Återställ:** kontrollera att tjänsten fungerar normalt, att otillåtna operationer fortfarande nekas och att loggar skickas till loggservern.

## 4. Aktiviteter efter incidenten

- Skriv en post i triageloggen.
- Justera monitorns tröskelvärde eller tidsfönster vid behov.
- Uppdatera brus och falsklarmsrisk i nedbrytningen.
- Anteckna vad vi lärde oss.

---
# Triagelogg

## Post 1 – D1 Brute force (normaltrafik)

```
ID:             T-D1-1
Tid:            2026-11-11 08:24 svensk tid (07:24 UTC)
Monitor/regel:  Brute force SSH elev-10 (T1110), rule.id 5710 (nivå 5)
Agent/källa:    /var/log/remote/inmatat/elev-10/normal.log (server elev-10)

OBSERVATION (only what's in the log, no interpretation)
Source IP:      10.40.2.8
User:           postgres, deploy med flera
Number of events and time span:
                Regel 5710 gav 61 larm på elev-10 under 08:05-08:37 svensk tid
                (11 nov). 11 av dem kom från 10.40.2.8, inom cirka 1 sekund
                (08:24:50) och med olika användarnamn.
Relevant log line(s):
                elev-10 sshd[60851]: Invalid user postgres from 10.40.2.8 port 54428
Search without host filter (query + result):
                rule.id: 5710 and data.srcip: 10.40.2.8  ->  11 träffar, alla på elev-10.

SLUTSATS
Vad hände:      Försök att logga in med konton som inte finns (postgres, deploy med flera)
                från 10.40.2.8, tätt i tid.
Vad berördes:   elev-10, SSH-tjänsten. Inget konto (kontona finns inte).
Bedömning:      Falsklarm (normaltrafik)
Skäl:           Loggen ligger i normal.log (normaltrafik). Adressen 10.40.2.8 ligger i
                Applikationszonen 10.40.2.0/23 enligt adressplanen (inget namngivet
                system på just .8). Ingen lyckad inloggning från adressen
                (rule.id: 5715 and data.srcip: 10.40.2.8 -> 0 träffar).

```

## Post 2 – D2 Zonöverträdelse

```
ID:             T-D2-1
Tid:            2026-11-11 10:36 svensk tid (09:36:08 UTC)
Monitor/regel:  Zonöverträdelse elev-10 (ZON-UT-DROP), data.action ZON-UT-DROP
Agent/källa:    /var/log/remote/elev-10/syslog.log (server elev-10)

OBSERVATION (only what's in the log, no interpretation)
Source IP:      91.99.158.191
User:           (framgår inte av loggraden)
Number of events and time span:
                2 poster, 09:36:08 och 09:36:09 UTC (1 sekund)
Relevant log line(s):
                elev-10 kernel: ZON-UT-DROP IN= OUT=eth0 SRC=91.99.158.191 DST=1.1.1.1
                PROTO=TCP SPT=46828 DPT=8080 ... SYN
Search without host filter (query + result):
                data.action: "ZON-UT-DROP" (9 nov 08:05 till 16 nov 09:11, wazuh-archives-*)
                ->  7 878 träffar totalt (alla servrar), med en stor topp den 12 nov.

SLUTSATS
Vad hände:      Servern försökte ansluta utåt till 1.1.1.1 på port 8080. Paketfiltret stoppade det.
Vad berördes:   elev-10, utgående trafik. Inget konto eller tjänst skadades.
Bedömning:      Legitimt (eget test)
Skäl:           Ett eget test kördes på servern: `timeout 3 bash -c 'echo > /dev/tcp/1.1.1.1/8080'`.
                `date` direkt efter visade 09:36:11 UTC. Tiden stämmer med loggraderna
                (09:36:08 och 09:36:09). Kontrollera: data.dstip: 1.1.1.1 and data.dstport: 8080 i Discover.

```

## Post 3 – D3 Kommando som körs som root (sudo)

```
ID:             T-D3-1
Tid:            2026-11-16 07:06 svensk tid (06:06:15 UTC)
Monitor/regel:  T1548-Sudo and Sudo Caching elev-43, rule.id 5402 (nivå 3)
Agent/källa:    sudo-raderna i secure på elev-43

OBSERVATION (only what's in the log, no interpretation)
Source IP:      (ingen, lokal terminal pts/0)
User:           student, som root (data.dstuser: root)
Number of events and time span:
                2 poster inom cirka 30 sekunder (06:06:15 och 06:06:43 UTC)
Relevant log line(s):
                sudo: student : TTY=pts/0 ; PWD=/home/student ; USER=root ;
                COMMAND=/sbin/nft -f /etc/nftables/zon.nft
                sudo: student : TTY=pts/0 ; PWD=/home/student ; USER=root ;
                COMMAND=/sbin/nft list ruleset
Search without host filter (query + result):
                rule.id: 5402 and data.srcuser: student (Last 7 days)  ->  170 träffar,
                varav 43 på elev-43. Resten kommer från andra servrar.

SLUTSATS
Vad hände:      Kontot student körde med sudo först ett kommando som läser in
                regelfilen zon.nft i brandväggen, och därefter ett kommando som listar reglerna.
Vad berördes:   elev-43, paketfiltret (nftables). Ingen ny användare eller ändrad loggfil syns.
Bedömning:      Legitimt (administrationsarbete)
Skäl:           Kommandona gäller teamets egen regelfil (/etc/nftables/zon.nft, finns i repot)
                och körs interaktivt från student (har sudo enligt skyddsbeskrivningen),
                direkt efter varandra: ladda regler, kontrollera dem. Jesper (elev-43) kan
                bekräfta att det var han vid den tiden.  

```

## Post 4 – D4 Upprepade SELinux-nekanden

```
ID:             T-D4-1
Tid:            2026-12-01 09:42 svensk tid (08:42 UTC)
Monitor/regel:  D4 - Upprepade SELinux-nekanden, rule.id 100200 (nivå 5)
Agent/källa:    /var/log/remote/elev-43/syslog.log (server elev-43)

OBSERVATION (only what's in the log, no interpretation)
Source IP:      (framgår inte av loggraden)
User:           (initierande användare framgår inte av AVC-raden)
Number of events and time span:
                5 poster inom cirka 8,45 sekunder
                (08:41:22–08:41:30 UTC).
Relevant log line(s):
                avc: denied { append } for pid=991 comm="zonvakt"
                name="zonvakt-otillaten"
                scontext=system_u:system_r:zonvakt_t:s0
                tcontext=system_u:object_r:etc_t:s0
                tclass=file permissive=0
Search without host filter (query + result):
                rule.id: 100200 (Last 48 hours) -> 6 redovisade träffar,
                samtliga på elev-43. En från det inledande testet
                och fem från det positiva monitortestet.

SLUTSATS
Vad hände:      Tjänsten zonvakt försökte upprepade gånger skriva
                till en skyddad fil. SELinux nekade operationerna.
                Monitorn utlöste ett larm klockan 08:42 UTC.
Vad berördes:   elev-43, tjänsten zonvakt och filen
                zonvakt-otillaten med SELinux-typen etc_t.
Bedömning:      Legitimt (eget säkerhetstest).
Skäl:           Jesper (elev-43) körde testa-zonvakt.sh fem gånger
                med två sekunders väntetid mellan körningarna.
                Tidpunkterna och operationerna stämmer med loggarna.
                SELinux var i Enforcing-läge och säkerhetspolicyn
                ändrades inte. Detektionen fungerade enligt
                det förväntade resultatet.
```

##### uppdateringar:
2026-12-01 jesperthomsen-git@elev-43: Tagit bort fiktiv D4 del och ersatt den med ## Post 4 – D4 Upprepade SELinux-nekanden & # Playbook D4 – Upprepade SELinux-nekanden


