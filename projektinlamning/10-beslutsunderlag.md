# 10. Beslutsunderlag – Team 4 Hästarna

**Kurs:** ITSX26 – Infrastruktur och nätverksgrunder <br>
**Datum:** 2026-12-02 <br>
**Status:** Granskat och godkänt av samtliga teammedlemmar. <br>
**Godkännandedatum:** 2026-12-03 <br>

## Syfte och skyddsvärda tillgångar

Kundens krav är att i efterhand kunna visa vem som gjort vad. Projektets viktigaste skyddsvärda tillgångar är därför loggarna och kunddatan i databaszonen.

## Informationsklassning

Teamet har beslutat att kunddata och säkerhetsloggar
har hög skyddsnivå, med utgångspunkt i
tillgångsklassningen från vecka 2.

Kunddata skyddas genom segmentering och begränsad
åtkomst. Säkerhetsloggar skyddas genom krypterad
loggtransport och begränsad åtkomst.

---

## ADR-001 – Zonindelning och tillåtna trafikflöden

### 1. Kontext

Nätverket var ursprungligen platt, vilket innebar att servrarna kunde nå varandra och att loggarna låg kvar lokalt.

**Skyddsvärd tillgång:** Kunddata och loggar.

### 2. Övervägda alternativ

- Alternativ A: Platt nätverk.
- Alternativ B: Företagsmiljöns mer omfattande zonmodell med nio funktionella zoner.
- Alternativ C: Förenklad zonmodell med fyra zoner anpassade till labbmiljön.

Teamet var ursprungligen överens om alternativ B.
Några veckor senare blev infrastrukturens begränsning till sex subnät känd.
Teamet valde då alternativ C för att förenkla implementationen och fördela ansvaret mellan de fyra teammedlemmarna.

### 3. Valt alternativ och motivering

Företagsmiljöns nio funktionella zoner kunde inte realiseras fullt ut i labbmiljön eftersom den tillhandahållna infrastrukturen var begränsad till sex subnät.

Teamet valde därför fyra zoner, en per teammedlem, vilket gav en tydlig ansvarsfördelning.

Teamnätet `10.40.4.0/24` delas in i fyra zoner:

- Webb (DMZ)
- Applikation
- Databas
- Klient

Enligt målbilden tillåts endast dokumenterade
trafikflöden F1–F4. Övriga flöden nekas enligt N1.

Brandväggen använder policy drop och loggar nekad
trafik genom `ZON-IN-DROP` och `ZON-UT-DROP`.

Segmenteringen begränsar möjligheten till lateral
förflyttning och minskar risken för att ett intrång
i webbzonen leder till direkt åtkomst till kunddatan.

### 4. Konsekvenser

- Fördel: Minskad angreppsyta och tydligare kontroll över trafikflöden.
- Nackdel: Ökad administration av brandväggsregler.
- Kvarstående risk: Felaktiga regler kan förhindra legitima trafikflöden.

Nya trafikflöden behöver dokumenteras och verifieras innan de tillåts.

### 5. Status

Implementerat enligt utkastet. Fullständig verifiering av samtliga trafikflöden återstår att bekräfta.

### 6. Krav och referenser

- NIST SP 800-207 – Zero Trust.
- MCFFS 2026:11, 4 kap. 11 § – Segmentering och informationsflöden.
- Projektets zonmodell, regelverk och testprotokoll.

---

## ADR-002 – Krypterad loggtransport

### 1. Kontext

Loggar skickas från servrarna till den centrala loggservern `172.20.1.58`. Loggarnas innehåll behöver skyddas under transport.

**Skyddsvärd tillgång:** Säkerhetsloggar.

### 2. Övervägda alternativ

- Alternativ A: Okrypterad loggtransport på port 514.
- Alternativ B: Krypterad loggtransport med TLS på TCP 6514.

### 3. Valt alternativ och motivering

Loggar skickas över TLS på TCP 6514.

Okrypterad loggtransport valdes bort eftersom loggar annars riskerar att läsas eller manipuleras under transport.

Enligt utkastet stängdes port 514 den 1 december, både i det aktiva regelverket och i `/etc/nftables/zon.nft`.

Utkastet beskriver även D5c på port 80 för certifikathämtning. Regelns omfattning och behov behöver bekräftas.

### 4. Konsekvenser

- Fördel: Skyddad loggtransport och förbättrad tillförlitlighet.
- Nackdel: Certifikat behöver administreras och förnyas.
- Kvarstående risk: Ogiltiga certifikat kan störa loggtransporten.

### 5. Status

D5b-till, D5c och D5b-nek är verifierade på elev-10.

Testfallen D5b-till och D5b-nek visar att TCP 6514 är tillgänglig och TCP 6515 nekas. Dessa tester verifierar portåtkomst, inte i sig TLS-krypteringen.

### 6. Krav och referenser

- MCFFS 2026:11, 4 kap. 21 § – Skydd av säkerhetsloggar.
- MCFFS 2026:11, 4 kap. 25 § – Kryptering av säkerhetsloggar under överföring.
- Projektets loggstrategi och testprotokoll.

---

## ADR-003 – Begränsning av utgående HTTPS (D7)

### 1. Kontext

Servrarna behöver kunna hämta säkerhets- och paketuppdateringar. Rocky Linux använder spegelservrar vars IP-adresser kan förändras.

En bred HTTPS-regel innebär samtidigt att trafik kan skickas till obehöriga destinationer.

**Skyddsvärd tillgång:** Systemens integritet och information.

### 2. Övervägda alternativ

- Alternativ A: Tillåta TCP 443 till samtliga destinationer.
- Alternativ B: Begränsa TCP 443 till root genom `meta skuid 0`.
- Alternativ C: Begränsa TCP 443 till specifika IP-adresser för paketuppdateringar.

### 3. Valt alternativ och motivering

**Gemensamt beslut:** Alternativ C är accepterat av teamet.

På elev-43, elev-10 och elev-35 har alternativ C implementerats för att begränsa utgående HTTPS till en specifik destination för Rocky Linux-paketuppdateringar. Implementering och verifiering på elev-05 återstår.

Alternativ A ger högre tillgänglighet för paketuppdateringar men tillåter även HTTPS till andra destinationer.

Alternativ B begränsar vilka processer som får använda HTTPS, men begränsar inte destinationerna.

Alternativ C valdes eftersom det begränsar trafiken till godkända destinationer och därmed minskar risken för obehörig informationsöverföring. Nackdelen är att regelverket behöver uppdateras när spegelserverns IP-adress förändras.

### 4. Konsekvenser

- Fördel: Minskad möjlighet till obehörig utgående trafik vid destinationsbegränsning.
- Nackdel: Ökat underhållsbehov.
- Kvarstående risk: Paketuppdateringar kan sluta fungera om destinationens IP-adress ändras.

### 5. Status

- Gemensamt beslut: Alternativ C accepterat.
- Elev-43: Implementerat och verifierat,
  inklusive beständighet efter omstart.
- Elev-10 och elev-35: Implementerat.
- Elev-05: Implementering och verifiering återstår.

### 6. Krav och referenser

- Principen om minsta privilegium.
- NIST SP 800-207 – Zero Trust.
- Projektets brandväggsregler.
- 04-testprotokoll/verifiering/elev-43/verifiering-D7-elev-43.md

---

## ADR-004 – SELinux Enforcing och detektion av nekanden

### 1. Kontext

Tjänsten zonvakt försökte enligt utkastet skriva till en skyddad fil, vilket nekades av SELinux.

**Skyddsvärd tillgång:** Systemintegritet.

### 2. Övervägda alternativ

- Alternativ A: SELinux i Permissive.
- Alternativ B: SELinux i Enforcing.

### 3. Valt alternativ och motivering

SELinux används i Enforcing för att stoppa otillåtna handlingar, inte enbart registrera dem.

Wazuh-regel `100200` matchar AVC-nekanden. Detektion D4 genererar larm vid minst fem träffar inom fem minuter.

Permissive valdes bort som driftläge eftersom otillåtna handlingar då loggas men inte förhindras.

### 4. Konsekvenser

- Fördel: Otillåtna handlingar stoppas och kan upptäckas.
- Nackdel: Legitima tjänster kan behöva anpassade SELinux-policyer.
- Kvarstående risk: Felaktiga policyer eller detektionsgränser kan påverka funktionalitet och larmkvalitet.

### 5. Status

Rapporterad verifiering den 1 december:

- Fem nekanden mellan 08:41:22 och 08:41:30 UTC.
- Larm genererades 08:42 UTC.

Elev-43 bekräftar att larm och loggning i Wazuh är implementerat.

Oberoende verifiering återstår.

### 6. Krav och referenser

- Principen om minsta privilegium.
- Projektets SELinux-dokumentation.
- Projektets detektionsregler och testprotokoll.

---

## ADR-005 – Nekad okänd utgående trafik (N1)

### 1. Kontext

Trafikbaslinjen visade återkommande HTTP-trafik mot `46.224.108.117` ungefär var 40\:e sekund.

Trafikens syfte och ägare var inte fastställda.

**Skyddsvärd tillgång:** Kunddata och systemintegritet.

### 2. Övervägda alternativ

- Alternativ A: Tillåta trafiken för att undvika eventuella driftstörningar.
- Alternativ B: Neka och logga trafiken tills dess syfte har utretts.

### 3. Valt alternativ och motivering

HTTP-trafiken mot 46.224.108.117 nekas genom N1 eftersom trafikens syfte, ägare och verksamhetsbehov inte har verifierats.

Trafikbaslinjen B3 beskriver 15 korta HTTP-anslutningar på TCP-port 80 med cirka 40 sekunders intervall. Trafiken observerades efter DNS-frågor, men sambandet har inte verifierats.

Ingen ersättande HTTPS-regel införs eftersom varken funktionsbehov eller stöd för HTTPS har fastställts.

Beslutet följer principerna om minsta privilegium och default deny.

### 4. Konsekvenser

- Fördel: Minskad risk för obehörig informationsöverföring.
- Nackdel: Legitima men odokumenterade tjänster kan påverkas.
- Kvarstående risk: Trafikens ursprungliga syfte är fortfarande okänt.

Nya trafikflöden behöver utredas och dokumenteras innan de tillåts.

### 5. Status

Implementerat enligt beslutsunderlaget.
Trafikens ursprungliga syfte är fortfarande
inte verifierat.

### 6. Krav och referenser

- NIST SP 800-207 – Zero Trust.
- Principen om default deny.
- Projektets trafikbaslinje och brandväggsregler.
- 02-trafikbaslinje.md – rad 19, 41 och 91.
- 03-tillitsregler.md – rad 49 och 96.
- projects/teoretisk/v.3flodestabell.md – rad 39.

---

## ADR-006 – Val av loggkällor

### 1. Kontext

Kunden behöver kunna fastställa vem som gjort vad, när en händelse inträffade och vilka system som påverkades.

**Skyddsvärd tillgång:** Säkerhetsloggar och kunddata.

### 2. Övervägda alternativ

- Alternativ A: Omfattande loggning, inklusive varje nätverkspaket och detaljerade databasfrågor.
- Alternativ B: Behovsstyrd loggning utifrån dokumenterade säkerhetsfrågor.

### 3. Valt alternativ och motivering

Alternativ B valdes enligt projektets dokumenterade loggurval.

| Loggkälla | Motivering                                                                       |
|-----------|----------------------------------------------------------------------------------|
| System och tjänster | Identifiera systemfel och förändringar.                                |
| Autentisering       | Spåra inloggningar och användning av sudo.                             |
| Audit               | Identifiera användares och processers handlingar.                      |
| Värdbrandvägg       | Identifiera tillåtna och nekade trafikförsök.                          |
| Webbserver          | Spåra klientförfrågningar och fel.                                     |
| Applikation         | Identifiera applikationsanrop och fel.                                 |
| Databas             | Identifiera anslutningar, autentisering och fel.                       |
| Molnbrandvägg       | Undersöka trafikflöde F1, förutsatt att plattformen stöder loggexport. |

Loggning av varje nätverkspaket valdes bort eftersom det skapar stora loggvolymer och försvårar identifieringen av relevanta händelser.

### 4. Konsekvenser

- Fördel: Bättre spårbarhet och mindre loggbrus.
- Nackdel: Loggurvalet behöver underhållas när säkerhetsbehoven förändras.
- Kvarstående risk: Händelser utanför loggurvalet kan missas.

### 5. Status

Grundläggande logginsamling är verifierad. Tjänstespecifik loggning ingår i målbilden men är inte fullständigt verifierad i labbmiljön.

### 6. Krav och referenser

- MCFFS 2026:11, 4 kap. 21 § – Säkerhetsloggning.
- MCFFS 2026:11, 4 kap. 22 § – Analys av säkerhetsloggar.
- Projektets loggstrategi och loggkällekarta.

## Förändringar efter incidentanalysen

Incidentanalysen under vecka 8 identifierade potentiella säkerhetsbrister och rekommenderade åtgärder. Inga konfigurationsändringar genomfördes direkt till följd av analysen.

Begränsningen av D7 genomfördes senare till följd av lärarens återkoppling och utgör en separat säkerhetsförbättring.

---

## Koppling till lagar och föreskrifter

### Cybersäkerhetslag (2025:1506), 2 kap.

| Paragraf | Krav                                            |
| -------- | ----------------------------------------------- |
| 3 §      | Riskhanteringsåtgärder                          |
| 5 §      | Tidig varning inom 24 timmar                    |
| 6 §      | Incidentanmälan, normalt inom 72 timmar         |
| 7 §      | Delrapport på begäran                           |
| 8 §      | Slutrapport inom en månad efter incidentanmälan |

Tidsfristerna för tidig varning och incidentanmälan räknas från kännedom om en betydande incident.

### MCFFS 2026:11

| Kapitel och paragraf | Område                                       |
| -------------------- | -------------------------------------------- |
| 3 kap. 11 §          | Informationsklassning                        |
| 4 kap. 11 §          | Segmentering och informationsflöden          |
| 4 kap. 21 §          | Säkerhetsloggning och skydd                  |
| 4 kap. 22 §          | Analys av säkerhetsloggar                    |
| 4 kap. 23 §          | Korrekt tid                                  |
| 4 kap. 25 §          | Kryptering vid överföring av säkerhetsloggar |

Kraven används som grund för projektets säkerhetsmotiveringar. Deras formella tillämplighet på kunden behöver bedömas separat.

---

## Kvarstående punkter

| Punkt | Status |
|---|---|
| D7 på elev-05 | Implementering och verifiering återstår |
| D7 på elev-10 och elev-35 | Implementerat. Regelns förekomst kontrollerad av elev-43. Funktionstest och beständighet återstår att verifiera. |
| F3 mot TCP 5432 | Planerat simulerat databasflöde. Negativt test verifierat på elev-43. Positivt funktionstest återstår eftersom ingen tjänst lyssnar på porten. |
| Oberoende verifiering av detektion D4 | Ej bekräftad |
| Förnyad falsklarmsmätning för D2 | Tidigare brusmätning dokumenterad. Förnyad mätning återstår. |
| Verifiering av samtliga loggkällor | Grundläggande logginsamling verifierad. Fullständig verifiering av samtliga valda loggkällor återstår. |
| Förändring till följd av incidentanalysen | Ingen förändring genomförd. Behöver stämmas av med läraren |

## AI-användning

AI har använts för att strukturera beslutsunderlaget, förbättra formuleringar och identifiera uppgifter som behöver bekräftas. Teamet ansvarar för att granska innehållet och dokumentera AI-användningen i metodbilagan.



## Sammanhängande motivering av säkerhetslösningen

Teamets säkerhetslösning utgår från behovet av att skydda kunddata, begränsa obehörig åtkomst och säkerställa spårbarhet vid säkerhetsincidenter.

Nätverket har delats in i fyra zoner för att begränsa kommunikationen mellan olika system. Ett platt nätverk valdes bort eftersom det innebär större möjligheter till lateral förflyttning vid ett intrång. Genom segmentering, default deny och uttryckligen tillåtna trafikflöden tillämpas principen om minsta privilegium.

Loggstrategin bygger på centraliserad, krypterad och behovsstyrd loggning. Loggning av varje nätverkspaket valdes bort eftersom det skulle skapa stora loggvolymer och försvåra incidentanalysen. De valda loggkällorna ska i stället ge relevant information om autentisering, systemförändringar, tjänster och nätverkstrafik.

SELinux i enforcing-läge kompletterar nätverksskyddet genom att begränsa processers behörigheter. Wazuh-detektionerna ska bidra till att misstänkta händelser upptäcks och utreds i tid.

Sammantaget bygger lösningen på flera samverkande säkerhetslager. Syftet är att förebygga intrång, begränsa konsekvenserna och skapa förutsättningar för incidentutredning och rapportering enligt tillämpliga krav.
