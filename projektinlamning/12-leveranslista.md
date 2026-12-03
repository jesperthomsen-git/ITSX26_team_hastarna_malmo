\# Leveranslista

\#\# Läsanvisning

\- Uppdragets syfte:  
\- Vad teamet har byggt:  
\- Rekommenderad läsordning:

\#\# Statusförklaring

\- K – Finns och är komplett.  
\- O – Finns men är ofullständig.  
\- S – Saknas.  
\- V – Finns i flera motstridiga versioner.

Alla leveranser som inte har status K ska  
dokumenteras i rättningslistan.

\#\# 1\. Leveranslista

\| Nr \| Leverans \| Sökväg \| Ansvarig \| Status \|  
\|---\|---\|---\|---\|---\|  
\| 1 \| Tillgångsförteckning med klassning \| projektinlamning/Labbmiljo/02-zonmodell.md – avsnitt Tillgångsförteckning \|Edvin och Stefan; sammanställt av Jesper \|K – tillgångar, ansvar och föreslagen kritikalitet redovisas\|  
\| 2 \| Trafikbaslinje \| projektinlamning/Foretagsmiljo/trafikbaslinje.md – avsnitten Fångstunderlag och Rapporterade flöden \| Stefan och Jesper \| K – rapporterade labbobservationer och begränsningar i fångstunderlaget redovisas \|  
\| 3 \| IP-adressplan \| projektinlamning/Labbmiljo/01-adressplan.md \| Ludvig \| K \|  
\| 4 \| Zonmodell med flödestabell \| projektinlamning/Labbmiljo/02-zonmodell.md samt projektinlamning/Labbmiljo/03-regelverk/flodestabell.md \|Jesper och Stefan\| K \|  
\| 5 \| Regelverk med spårbarhetslista \| projektinlamning/Labbmiljo/03-regelverk/ samt projektinlamning/Labbmiljo/05-loggstrategi/sparbarhetslista.md \| Ludvig \| K – spårbarhetslistan är uppdaterad med nytt material som passar labbmiljön\|  
\| 6 \| Testprotokoll med verifieringsskript \|projektinlamning/Labbmiljo/04-testprotokoll/\|Edvin och Jesper för uppladdade verifieringar; varje medlem för sin server\|P – fullständig verifiering av samtliga flöden återstår\|  
\| 7 \| Loggstrategi \|projektinlamning/Labbmiljo/05-loggstrategi/insamlingen.md samt loggkallan-urval.md i samma mapp\|Stefan och Jesper\|K\|  
\| 8 \| Skyddsbeskrivning av loggkedjan \|projektinlamning/Labbmiljo/05-loggstrategi/skyddsbeskrivning-elev-10.md\|Stefan\|K – omfattar elev-10\|  
\| 9 \| Detektioner (minst fyra) \|projektinlamning/Labbmiljo/06-detektioner.md\|Stefan och Jesper\|K – fyra detektioner dokumenterade\|  
\| 10 \| Playbooks – en per detektion \|projektinlamning/Labbmiljo/07-playbooks-och-triagelogg.md\|Stefan och Jesper\|K – fyra playbooks dokumenterade\|  
\| 11 \| Härdningsrapport \|projektinlamning/Labbmiljo/08-hardningsrapport/hardningsrapport.md\|Jesper och Stefan; samtliga för respektive server\|P – rapporten listar kvarstående verifieringsunderlag\|  
\| 12 \| Incidentrapport \|projektinlamning/Labbmiljo/09-incidentrapport/\|Jesper för sammanställningen; Edvin, Stefan och Ludvig för sina jämförelsefall\|P – individuell komplettering för elev-05 återstår\|  
\| 13 \| Beslutsunderlag med beslutslista \|projektinlamning/10-beslutsunderlag.md\|Jesper; granskat av samtliga\|K\|  
\| 14 \| Metodbilaga för AI-stöd \|projektinlamning/11-metodbilaga.md samt projektinlamning/ai-usage.md\|Stefan och Jesper\|P – konfliktmarkeringar finns kvar i båda filerna\|  
\| 15 \| Demons körschema \| \[Körschema\](Demons körschema.md) \| Stefan \| K \|  
\| 16 \| Innehållsförteckning och rättningslista \|projektinlamning/README.md. Individuell rättelselogg finns i projektinlamning/Labbmiljo/08-hardningsrapport/individuella-rapporter/appdata-elev-10/harden-elev-10.md\|Jesper för innehållsförteckningen; Stefan för individuell rättelselogg\|P – innehållsförteckningen behöver rättas och en gemensam rättningslista saknas\|

\#\#\#\# korrigering av leveranslistan  
Gamla rader läggs här  
\| 2 \| Trafikbaslinje \|projektinlamning/Foretagsmiljo/trafikbaslinje.md\|Stefan och Jesper\|P – fångstpunkt, mätperiod och vissa paketreferenser saknas\|  
\| 5 \| Regelverk med spårbarhetslista \| projects/teoretisk/sparbarhetslista.md \| Ludvig \| K \| jag fixad

Den är inte i MD

\#\# 2\. Korsningstabell håller på att kontrollera alla som står som O

Adressplanen är källan. Zonmodell och regelverk  
ska överensstämma med denna.

En rad per nät, inga tomma celler.

\#\# Korsningstabell – Labbmiljön

\| Nät \| Zon \| Regler in \| Regler ut \| Regelverkets placering \| Tillgångsklass \|  
\|----------------\|-----------------------\|--------\|-----\|---\|---\|  
\| 10.40.4.0/28   \| Webb/DMZ – elev-05    \| F1, F4 \| F2  \| Molnbrandvägg (F1), värdbrandvägg (zon.nft)      \| Hög \|  
\| 10.40.4.16/28  \| Applikation – elev-10 \| F2     \| F3                      \| Värdbrandvägg (zon.nft)      \| Hög \|  
\| 10.40.4.32/29  \| Databas – elev-43     \| F3     \| Inga nya interna flöden \| Värdbrandvägg (zon.nft)      \| Hög \|  
\| 10.40.4.40/29   \| Klient – elev-35        \| Inga nya interna flöden          \| F4 \| Värdbrandvägg (zon.nft) \| Medel \|  
\| 10.40.4.48/28   \| Ej allokerat               \| Inga \| Inga \| Default deny \| Reserverad \|  
\| 10.40.4.64/26   \| Ej allokerat               \| Inga \| Inga \| Default deny \| Reserverad \|  
\| 10.40.4.128/25 \| Ej allokerat               \| Inga \| Inga \| Default deny \| Reserverad \|

\#\#\# Gemensamma driftflöden

Samtliga aktiva servrar omfattas även av följande  
driftflöden via sina respektive nätverksgränssnitt.

\- Inkommande: D1 och D2.  
\- Utgående: D3, D4, D5, D6 och D7.  
\- D8 och D9: Zonvakt och Apache enligt respektive  
  servers dokumenterade regelverk.  
\- Svarstrafik tillåts genom established,related.  
\- Övrig trafik nekas genom N1 (default deny).

\#\#\# Underlag

\- \[Adressplan\](Labbmiljo/01-adressplan.md)  
\- \[Zonmodell\](Labbmiljo/02-zonmodell.md)  
\- \[Flödestabell\](Labbmiljo/03-regelverk/flodestabell.md)  
\- \[Molnregler\](Labbmiljo/03-regelverk/moln-regler.md)  
\- \[Värdbrandvägg\](Labbmiljo/03-regelverk/zon.nft)  
\- \[Beslutsunderlag\](10-beslutsunderlag.md)

\#\# Rättningslista

Sammanställning av genomförda rättningar och kvarstående  
avvikelser per 2026-12-03.

\| Dokument/område \| Vad var fel? \| Vad gjordes? \| Vem? \| Klart \|  
\|---\|---\|---\|---\|---\|  
\| D6 – DHCP    \| DHCP-destination saknades i flödestabellen \| Kompletterades med 172.31.1.1 \| Jesper \| Ja, dokumentation \|  
\| D5 – elev-43 \| Okrypterad loggtransport tilläts \| TCP 514 stängdes och 6514 behölls. Portåtkomst verifierad \| Jesper \| Ja \|  
\| D5 – elev-35 \| Okrypterad loggtransport tilläts \| TCP 514 stängdes och 6514 behölls. Portåtkomst verifierad \| Edvin \| Ja \|  
\| D7 – elev-43 \| HTTPS tilläts mot alla destinationer \| Begränsades till godkänd IP. Funktion och beständighet verifierades \| Jesper \| Ja \|  
\| D7 – elev-10 \| För bred HTTPS-regel \| Destinationsbegränsning implementerad \| Stefan \| Delvis \|  
\| D7 – elev-35 \| För bred HTTPS-regel \| Destinationsbegränsning implementerad. TCP-åtkomst verifierad \| Edvin \| Delvis \|  
\| D7 – elev-05 \| För bred HTTPS-regel \| Gemensamt beslut om destinationsbegränsning fattat \| Ludvig \| Ej bekräftat \|  
\| Testprotokoll – elev-43 \| Otillräcklig testdokumentation \| CSV-filer, testresultat och brandväggsloggar kompletterades \| Jesper \| Ja, dokumentation \|  
\| Testprotokoll – elev-35 \| Otillräcklig testdokumentation \| Testresultat, paketfångster och regelräknare dokumenterades \| Edvin \| Ja, dokumentation \|  
\| F3 – databas \| Positivt funktionstest saknas \| Nekad trafik verifierades. Ingen databastjänst lyssnar på port 5432 \| Jesper och Stefan \| Delvis \|  
\| F4 – klient till webb \| Tillåtet flöde ger timeout \| Paketfångst visar att trafiken lämnar klienten. Orsaken är inte fastställd \| Edvin och Ludvig \| Delvis \|  
\| D4 – SELinux-detektion \| Oberoende verifiering saknas \| Eget positivt och negativt test genomfördes. Logginsamling från ytterligare server verifierades \| Jesper \| Delvis \|  
\| D2 – detektion \| Förnyad falsklarmsmätning saknas \| Tidigare mätning dokumenterad \| Stefan \| Delvis \|  
\| Beslutsunderlag \| Beslut och motiveringar behövde sammanställas \| Sex ADR dokumenterades och godkändes av teamet \| Jesper \| Ja \|  
\| Informationsklassning \| Skyddsnivå behövde fastställas \| Kunddata och säkerhetsloggar klassades högt \| Teamet \| Ja \|  
\| Incidentrapport \| Konfigurationsändring efter incidentanalysen saknas \| Brister och kvarstående behov dokumenterades \| Ansvarig behöver utses \| Nej \|  
\| Flödestabell – D5 \| Port 514 anges fortfarande \| Behöver uppdateras till TCP 6514 \| Ansvarig behöver utses \| Nej \|  
\| Flödestabell – D7 \| För bred regel dokumenterad \| Behöver anpassas till ADR-003 \| Ansvarig behöver utses \| Nej \|  
\| Flödestabell – D8/D9 \| Kursens tjänsteflöden saknas \| Behöver dokumenteras per server \| Ansvarig behöver utses \| Nej \|  
\| Gemensam zon.nft \| Inkommande F2/F4 saknas eller är otydligt representerade \| Behöver jämföras med individuella regelverk \| Ansvarig behöver utses \| Nej \|  
\| Loggstrategi \| Samtliga valda loggkällor är inte verifierade \| Grundläggande central logginsamling verifierad \| Ansvarig behöver utses \| Delvis \|  
\| Testprotokoll \| Alla flöden har inte positiva och negativa testfall \| Befintliga testluckor dokumenterade \| Respektive serveransvarig \| Delvis \|  
\| Innehållsförteckning \| Äldre sökvägar och filnamn förekommer \| Behöver uppdateras mot aktuell repositorystruktur \| Ansvarig behöver utses \| Nej \|  
\| Korsningstabell \| Samlad jämförelse saknades \| Adressplan, zonmodell och regelverk jämfördes \| Jesper \| Ja, utkast \|

\#\# 4\. Individuella bidrag

\| Teammedlem \| Dokument och avsnitt \| Uppgifter på projektbrädan \| Del i demon \|  
\|---\|---\|---\|---\|  
\| \| \| \| \|

\#\#\# 4.1 Elev-05

\| Teammedlem \| Dokument och avsnitt \| Uppgifter på projektbrädan \| Del i demon \|  
\|---\|---\|---\|---\|  
\| Ludvig \| sparbarhetslista.md, adressplan.md \| sparbarhetslista.md, adressplan.md \| 'Varje val kopplar till kravet att kunna visa vem som gjort vad', 'Fyra risker kvar, och vad vi rekommenderar', 'AI-användningen' \|  
\| Ludvig \| [leveranslista.md](http://leveranslista.md) \| Kontroll av struktur och helhet mot en AI \| “Utanför demon” \|

\#\#\# 4.2 Elev-10

\| Teammedlem \| Dokument och avsnitt \| Uppgifter på projektbrädan \| Del i demon \|  
\|---\|---\|---\|---\|  
\| Stefan Antovic \| Ursprunglig trafikbaslinje. Vidareutveckling av tillgångsförteckning, adressplan och flödestabell. Dokumentation av logginsamling och skyddsbeskrivning för elev-10. Detektioner, playbooks och triagelogg tillsammans med Jesper. Individuell härdningsrapport, rättelselogg och incidentjämförelse för elev-10. Bidrag till AI-metodbilagan och presentationsmanuset. \| Analysera trafikbaslinjen och dokumentera tillåtna flöden. Konfigurera och verifiera central loggning på elev-10. Beskriva loggkedjans skydd. Utforma detektioner och playbooks. Dokumentera härdning, incidentanalys och AI-användning. Förbereda presentationen. \| Inledning och beskrivning av uppdraget, bild 1–2, 00:00–01:10. Presentera brandväggen, ett blockerat trafikflöde och testsystemet, bild 5–6, 03:00–06:30. Ansvara för tidshållningen. \|

\#\# 4.3 Elev-35

\| Teammedlem \| Dokument och avsnitt \| Uppgifter på projektbrädan \| Del i demon \|  
\|---\|---\|---\|---\|  
\| Edvin Pihl \| Ursprunglig tillgångsförteckning. Brandväggskonfiguration och brandväggsjournal för elev-35. Individuell verifiering i projektinlamning/Labbmiljo/04-testprotokoll/verifiering/elev-35/ med testskript, testfall, resultat, paketfångster och dokumenterad F4-avvikelse. Jämförelse av elev-35 med huvudfallet i incidentrapportens korrelationsrapport. \| Ta fram tillgångsförteckning. Konfigurera och verifiera brandväggen på elev-35. Testa tillåten och nekad trafik. Felsöka och dokumentera portalflödet F4. Analysera det individuella incidentfallet och jämföra med huvudfallet. \| Visa brandväggsregler och testresultat för elev-35. Förklara hur nekad trafik verifieras med brandväggsloggar och paketfångst. Redovisa F4-avvikelsen och jämförelsen med huvudfallet. \|

\#\# 4.4 Elev-43

\| Dokument och avsnitt \| Individuellt bidrag \|  
\|---\|---\|  
\| Adressplan, zonmodell och trafikbaslinje \| Subnätsberäkningar, segmentering, tillgångsförteckning och tillitsgränser. \|  
\| Regelverk \| Implementation och verifiering av nftables, komplettering av D6 samt begränsning av D7. \|  
\| Testprotokoll \| Testskript, positiva och negativa testfall, verifieringsresultat och dokumentation av avvikelser. \|  
\| Loggstrategi \| Central logginsamling, TLS, brandväggsloggar och verifiering efter omstart. \|  
\| Detektioner och playbooks \| Implementation, verifiering och triage av D4 i Wazuh. \|  
\| Härdningsrapport \| SELinux-härdning, utveckling och felsökning av Zonvakts policy samt verifieringsskript. \|  
\| Incidentrapport \| Paketanalys, tidslinje, avvikelselista och sammanställning av korrelationsrapporten. \|  
\| Beslutsunderlag \| Sammanställning av ADR-001–006, alternativa lösningar, lagkrav, informationsklassning och kvarstående risker. \|  
\| Metodbilaga \| Individuell AI-logg, kritisk granskning och praktisk verifiering av AI-genererade förslag. \|  
\| Projektleverans \| GitHub-struktur, dokumentationsgranskning, leveranslista, korsningstabell, rättningslista och demons körschema. \|

\#\#\# Ansvarsområden

Databaszon (elev-43), brandväggsverifiering, SELinux, D4, incidentanalys, beslutsunderlag och kvalitetssäkring av projektdokumentationen.

\#\#\# Del i demon

\- Bild 7: Loggkedjan och D4-larmet.  
\- Bild 8: Detektioner och falsklarmsmätningar.  
\- Bild 9: Triage och åtgärdsbeslut.  
\- Tidshållning under presentationen.

\#\#\# Spårbarhet

Individuella bidrag kan följas genom Git-commits, pull requests, dokumentationen under \`docs/jesper/\`, verifieringsunderlagen för elev-43 och namngivna avsnitt i gemensamma dokument.

Individuella bidrag ska vara spårbara genom  
Git-commits och namngivna dokumentationsavsnitt.  
