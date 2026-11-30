# Tillitsregler – Labbmiljö

## Grundregler

1. Neka inkommande och utgående trafik som standard.
2. En IP-adress eller nätverkszon ger inte implicit tillit.
3. Tillåt endast dokumenterade trafikflöden mellan angivna system.
4. Begränsa åtkomst enligt principen om minsta privilegium.
5. Logga säkerhetshändelser och nekad trafik.
6. Verifiera regeländringar genom testprotokoll.
7. Dokumentera och motivera undantag från regelverket.

## Åtkomst, enhetsstatus och omprövning

| Kontroll | Konkret krav | Verkställs av | Ansvarig funktion |
|---|---|---|---|
| Användaridentitet | Autentisering vid administrativ åtkomst | SSH | Serveransvarig |
| Tjänsteidentitet | Begränsa tjänsternas åtkomst och behörigheter | Tjänstekonfiguration och SELinux | Serveransvarig |
| Enhetsstatus | Kontrollera säkerhetsstatus, uppdateringar och härdning | Wazuh och lokala verifieringar | Serveransvarig |
| Minsta behörighet | Tillåt endast nödvändiga tjänster och trafikflöden | nftables, molnbrandvägg och SELinux | Teamet |
| Omprövning | Granska regler vid förändrade behov eller upptäckta avvikelser | Testprotokoll och logganalys | Teamet |
| Avbrott i kontrollfunktion | Neka trafik som inte uttryckligen tillåts | Brandväggarnas default deny-policy | Serveransvarig |
| Loggning | Samla säkerhetshändelser centralt och använd krypterad loggöverföring | rsyslog och Wazuh | Teamet |

## Zonregler

| Zon | Adressblock | Tillitsregel |
|---|---|---|
| Webb / DMZ | 10.40.4.0/28 | Tillåt dokumenterad webbtrafik. Begränsa åtkomst till applikationszonen enligt F2. |
| Applikation | 10.40.4.16/28 | Tillåt dokumenterad trafik från webbzonen. Begränsa databasåtkomst enligt F3. |
| Databas | 10.40.4.32/29 | Tillåt endast dokumenterade databasanslutningar från applikationsservern samt godkända driftflöden. |
| Klient | 10.40.4.40/29 | Tillåt åtkomst till webbportalen enligt F4. Neka direkt databasåtkomst. |
| Labbnät | 172.20.1.0/24 | Begränsa administration, kurskontroller och loggning till dokumenterade system och tjänster. |
| Reserv och oallokerat | 10.40.4.48–10.40.4.255 | Inga aktiva tilldelningar eller tillåtande flöden. |

## Kommunikationsskydd och stödtjänster

Administrativ åtkomst sker genom SSH.

Loggöverföring ska skyddas med TLS.
DNS, NTP och DHCP begränsas enligt flödestabellen.

HTTP och traditionell DNS och NTP innebär kvarstående
begränsningar i kommunikationsskyddet.

Trafik mellan teamets servrar filtreras genom
värdbrandväggar. Molnbrandväggen kompletterar skyddet
där den ser trafiken.

## Nätverksresiliens och återställning

Brandväggsregler, tjänstekonfigurationer och
SELinux-policyer ska kunna återställas.

Efter omstart ska följande kontrolleras:

- Brandväggsregler är aktiva.
- SELinux körs i enforcing.
- Nödvändiga tjänster fungerar.
- Loggöverföringen fungerar.
- Otillåtna trafikflöden nekas.

Resultaten dokumenteras i härdningsrapporten
och testprotokollet.

## Ändrings- och kontrollrutin

Ändringar i regelverket ska motiveras, dokumenteras
och verifieras.

Testa både tillåtna och nekade trafikflöden.
Kontrollera att relevanta säkerhetshändelser loggas.

## Workshop 1, del 1 – checklista

| Princip (NIST SP 800-207, 2.1) | Kontrollfråga | Vad räknas som bevis för ja? | Vem eller vad kan visa beviset? |
|---|---|---|---|
| 1. Resurser | Är system och beroenden dokumenterade? | Adressplan och tillgångsförteckning som stämmer med miljön | Teamet |
| 2. Kommunikationsskydd | Skyddas kommunikationen oavsett nätverkszon? | Verifierad SSH, TLS och dokumenterade undantag | Serveransvarig |
| 3. Åtkomst per resurs och session | Begränsas åtkomst till nödvändiga resurser? | Brandväggstester och verifierade tjänstebehörigheter | nftables, SELinux och tjänstekonfiguration |
| 4. Dynamisk policy | Påverkar aktuell identitet och säkerhetsstatus åtkomsten? | Test som visar förändrat åtkomstbeslut vid ändrad status | Serveransvarig |
| 5. Säkerhetsstatus | Övervakas systemens säkerhetsstatus? | Wazuh-händelser och verifierad härdning | Wazuh och härdningsrapport |
| 6. Autentisering och auktorisering | Kontrolleras och omprövas åtkomsten? | Tester av autentisering, behörigheter och återkallad åtkomst | SSH och tjänstekonfiguration |
| 7. Kontinuerlig förbättring | Används insamlad information för förbättringar? | Dokumenterade ändringsförslag baserade på loggar och nätverksbevis | Incidentrapport och beslutsunderlag |

## Workshop 1, del 2 – markeringstabell

| Plats i zonmodellen | Kontrollfråga som faller eller behöver verifieras | Var den implicita tilliten ligger | Föreslagen ändring | Vad ändringen kostar i drift |
|---|---|---|---|---|
| Teamnätet | Är trafik mellan samtliga zoner begränsad? | Risk att privata nät betraktas som betrodda | Anpassa värdbrandväggarna efter serverroller | Regelunderhåll och testning |
| Webb / DMZ | Är kommunikationen skyddad? | HTTP saknar kryptering | Utvärdera HTTPS | Certifikathantering |
| Applikation och databas | Är tjänsteåtkomsten tillräckligt begränsad? | Risk att nätverksadress används som enda åtkomstkontroll | Verifiera tjänsteidentitet och behörigheter | Kontohantering och testning |
| Administration | Omprövas administrativ åtkomst? | Risk att tidigare godkänd åtkomst fortsätter gälla | Granska SSH-behörigheter och autentisering | Behörighetsunderhåll |
| Utgående trafik | Är destinationerna tillräckligt begränsade? | Tillåtande regler mot valfria externa mål | Begränsa destinationer där det är möjligt | Underhåll av destinationsregler |
| Enhetsstatus | Påverkar säkerhetsstatus åtkomstbeslut? | Risk att en komprometterad enhet behåller åtkomst | Utvärdera dynamisk åtkomstkontroll | Integration och övervakning |
| Loggning | Kan säkerhetshändelser följas genom hela loggkedjan? | Risk att uteblivna larm tolkas som normal trafik | Verifiera loggkedjan och åtgärda upptäckta luckor | Logglagring och analys |

## Dokumentstatus

Tillitsreglerna bygger på teamets adressplan,
flödestabell och dokumenterade säkerhetsarbete.

Föreslagna förbättringar ska inte betraktas som
implementerade innan de har verifierats.
