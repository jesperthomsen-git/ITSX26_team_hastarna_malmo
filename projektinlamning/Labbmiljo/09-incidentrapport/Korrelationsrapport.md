
# Korrelationstabell –

# Milstolpe 8 – elev-43:s Huvudfallet

Fångst: U8.1-scenario.pcap (elev-43)
Datum: 2026-11-18
Tidsreferens: UTC. Alla tider och paketnummer nedan gäller elev-43.

| Händelse | Paket | Tid (UTC) | Loggbevis | Bedömning | Detektion |
|---|---|---|---|---|---|
| Portskanning (T1046) | 87–533 | 11:11:04–16 | Inga matchande träffar | Stöds av nätverksbevis | Ej verifierat |
| Brute force (T1110) | 535–677 | 11:11:19–23 | Inga matchande träffar | Misstänkt | Ej verifierat |
| SSH-inloggning (T1078) | 689 | 11:11:26 | Accepted password, 11:11:28.308777, källport 58455 | Lyckad autentisering bekräftad | Ej verifierat |
| Lateral rörelse (T1021.004) | 698–707 | 11:11:33 | Inga matchande träffar | Misstänkt | Ej verifierat |
| DNS-tunnling (T1048) | 710–742 | 11:11:37–41 | Inga matchande träffar | Misstänkt | Ej verifierat |
| Felkonfiguration (TCP/1514) | Upprepade SYN och RST/ACK | Ej fastställd | Inga träffar den 18 november | Misstänkt felkonfiguration | Ej verifierat |

### Slutsats

Den lyckade SSH-autentiseringen stöds av både nätverksfångsten och Wazuh-loggen. Tid och källport överensstämmer. Källadressen behöver också överensstämma för fullständig korrelation.

Övriga händelser stöds av nätverksbevis, men saknar matchande loggbevis.

Avsaknad av loggträffar innebär inte nödvändigtvis att händelserna inte loggades.

### Föreslagna förbättringar

- Förbättra central insamling av brandväggsloggar.
- Utöka detektionen av upprepade SSH-försök.
- Korrelera SSH-trafik med mottagande servers autentiseringsloggar.
- Inför DNS-loggning och detektion av avvikande DNS-frågor.
- Undersök orsaken till avvisade anslutningar mot TCP/1514.

## Skillnader mot huvudfallet

Se [skillnadstabell.md](skillnadstabell.md).


# Milstolpe 8 – elev-35:s jämförelse med huvudfallet
Fångst: U8.1-scenario.pcap (elev-35)
Datum: 2026-11-18
Tidsreferens: UTC. Alla tider och paketnummer nedan gäller elev-35.
**Jämförelsefall:** elev-35

## Skillnader mot huvudfallet
| Steg i huvudfallet | Elev-35 | Skillnad mot huvudfallet |
|---|---|---|
| Portskanning | Från kl. 11:12:22 skickade 172.20.1.119:44000 220 SYN-paket till flera portar på 172.20.1.135. Första paketet var 85. | Portskanning syns i båda fångsterna. |
| SSH-inloggning | Kl. 11:12:38–11:12:41 såg jag 15 anslutningsförsök mot port 22 (paket 533–675). Sessionen från 172.20.1.119:45605 började i paket 685 kl. 11:12:44,886971. På elev-35 registrerade sshd en lyckad lösenordsinloggning från samma IP och källport kl. 11:12:46,429041. | Båda fångsterna visar en lyckad inloggning. I min fångst föregicks den av 15 anslutningsförsök. |
| Lateral rörelse via SSH | Jag hittade ingen utgående SSH-anslutning från min server till en annan intern värd efter inloggningen. | Den vidare SSH-anslutningen i huvudfallet saknar motsvarighet i min analys. Nästa observerade steg var DNS-trafiken. |
| DNS TXT | Kl. 11:12:53–11:12:57 såg jag 14 TXT-frågor i paketintervallet 696–728. | TXT-trafik syns i båda fångsterna. I min fångst kom den efter inloggningen utan någon observerad lateral SSH-anslutning däremellan. |
| Återkommande trafik till TCP/1514 | Jag såg 34 SYN-paket till 172.20.1.58:1514 med ungefär fem sekunders mellanrum och RST-svar. | Båda fångsterna visar regelbundna anslutningsförsök som avvisas. Mönstret stöder hypotesen om en felkonfiguration. |

# Milstolpe 8 elev-10:s jämförelse med huvudfallet
Korrelationslogg: elev-10
Fångst: elev-10, 2026-11-18 (UTC). Loggkälla: Wazuh Discover, index wazuh-archives-*.
Matchning: tid (inom ca 2 s), källadress och källport.
**Jämförelsefall:** elev-10

## Skillnader mot huvudfallet

| Steg | Nätverksbevis (Wireshark) | Loggbevis (Wazuh) | Tid (UTC) | Lucka |
|---|---|---|---|---|
| Portskanning (T1046) | 220 SYN-paket från en källa (källport 44000) mot många portar, första paket 83 | Sökte ZON-IN-DROP 18 nov 11:10–11:14 UTC: 2 träffar, men de är från elev-05 och en annan källa (85.217.140.47, port 443). Ingen träff från 172.20.1.114 | paket 11:11:59,156 | Loggen visar inte skanningen |
| Port 22 hittad öppen | SYN, SYN-ACK, RST mot port 22, paket 219–221 | Ingen träff för 172.20.1.114 vid den tiden | 11:12:02,777 | Loggen saknar steget |
| Lyckad inloggning (T1078) | Lång SSH-session, paket 533 (källport 51115) | sshd: Accepted password, regel 5715, srcip 172.20.1.114, srcport 51115 | paket 11:12:17,361, full_log 11:12:18 | Ca 1,5 s |
| SSH vidare (T1021, hypotes) | Paket 542–551, SSH från servern till en annan intern maskin | Ingen träff på 172.20.1.118 | 11:12:22,395 | Loggen saknar steget. Utgående SSH loggas inte på min server |
| DNS-tunnel (T1048) | 14 TXT-frågor mot samma domän, första paket 552 | Ingen träff på telemetri-app | 11:12:25,660 | Syns bara i nätverket. Wazuh tar inte emot DNS-frågor |
| Felkonfiguration | SYN var 5:e sekund mot loggservern port 1514, svar RST | Sökte 1514: träffarna är audit-id från en annan server, inte porten. Ingen relevant träff | Hela fångsten | Loggen visar inte steget |
| Brute force (T1110) | Saknas: bara 3 SYN mot port 22 (paket 219, 533, 542) | Saknas | – | Steget finns inte i min fångst |
Observation och slutsats
Observation: träffarna på 172.20.1.114 är tre inloggningar kl. 11:00:56, 11:12:18 och 11:42:00. Bara 11:12:18 (port 51115) matchar paket 533.

Observation: ZON-IN-DROP-träffarna i fönstret 11:10–11:14 UTC kommer från elev-05 och en annan källadress, inte från 172.20.1.114.
Slutsats (min tolkning): T1078 är styrkt för paket 533. T1021 är en hypotes, eftersom loggbevis saknas och inloggningen varade bara ca 0,24 s.
Slutsats (min tolkning): bara den lyckade inloggningen syns i både nätverket och loggen. De andra stegen syns bara i nätverksfångsten. För att se dem i loggar behövs DNS-loggar eller nätverksloggar (till exempel Suricata) och loggar från den andra maskinen.

# Milstolpe 8 elev-05:s jämförelse med huvudfallet

**Tidsreferens:** UTC (ur fångsten)  
**Jämförelsefall:** elev-05

## Skillnader mot huvudfallet

| Steg | Nätverksbevis (paketnr + tid) | Loggbevis (tid, källa, relevant text) | Larmade en detektion? (vilken, när) | Lucka (ja/nej – vad saknas och varför) |
| :--- | :--- | :--- | :--- | :--- |
| **1 – Portskanning (T1046)** | Paket `87` (`11:13:44,027`) till paket `454` (`11:13:53,533`): `172.20.1.109` → `172.20.1.105` (SYN-skanning mot många portar, bl.a. port 403 och port 22). | Ingen post i Wazuh. | Nej (inget larm i loggplattformen). | **Ja** – paketnivå/halvöppna SYN-skanningar utan etablerad tjänstesession loggas inte av hostens applikationsloggar (sshd) och kräver nätverks-IDS (t.ex. Suricata/Zeek) eller brandväggsloggning. |
| **2 – SSH brute force (T1110)** | Paket `537–677` (`11:14:01,571` – `11:14:05,129`): 15 korta TCP-anslutningsförsök från `172.20.1.109` mot `172.20.1.105:22`. | *[Kontrollera i Discover om `Failed password` från `172.20.1.109` finns i `sshd`-loggen]* | *[Ange om Wazuh/egen detektionsregel från v.6 larmade, annars Nej]* | **Ja/Delvis** – om endast lyckade inloggningar (U8.3) matades in i strömmen saknas misslyckade försök i central logg, vilket gör att brute force-fasen inte syns i loggplattformen. |
| **3 – Lyckad SSH-inloggning / Valid Accounts (T1078)** | Paket `689` (`11:14:07,536`): `172.20.1.109:48090` → `172.20.1.105:22` (lång aktiv SSH-session). | `2026-11-18 11:14:XX` UTC (`full_log` via Wazuh, `sshd`, rule `5715`): `Accepted password for student from 172.20.1.109 port 48090` (`nonce: fdda94dc`). | Ja – Wazuh rule `5715` (Authentication success) vid mottagning i loggplattformen. | **Nej** – händelsen kan beläggas fullt ut genom korrelation mellan käll-IP, källport (`48090`) och tidsstämpel i både PCAP och Wazuh-logg. |
| **4 – DNS-exfiltrering (T1048)** | Paket `700–730` (`11:14:17,217` – `11:14:20,456`): `172.20.1.105` → `185.12.64.1`, upprepade DNS TXT-frågor med base32-kodade subdomäner mot `*.sync.telemetri-app.net`. | Ingen post i Wazuh. | Nej (inget larm i loggplattformen). | **Ja** – utgående DNS-frågor från klienten (`172.20.1.105`) loggas inte av Linux-värden som standard och saknar DNS-query-loggning / NDR-inspektion. |
| **5 – Felkonfigurerad tjänst (ej angrepp)** | Paket `5, 7, 9 …` (`11:12:01,194` och var 5:e sekund): `172.20.1.105` → `172.20.1.58:1514` (`[SYN]`, svar `[RST]`). | Ingen post i Wazuh (anslutningen nekas direkt på TCP-nivå). | Nej (normalt brus/felkonfiguration, ej ett angrepp). | **Ja** – nekade utgående anslutningar på port `1514` (Wazuh agent) loggas inte lokalt utan utgående brandväggsloggning eller agentens egen fellogg (`ossec.log`). |

### Återstående kompletteringar – elev-05

- T1110: Verifiera misslyckade SSH-inloggningar i Wazuh och dokumentera eventuella loggluckor.
- T1078: Komplettera med exakt UTC-tidsstämpel för lyckad SSH-inloggning och korrelera mot paket 689.
- Detektion: Verifiera om regel 5715 och övriga relevanta detektionsregler larmade.
- Ersätt kvarvarande platshållare med verifierade resultat.

**Status:** Inväntar individuell verifiering av elev-05.


## Luckor och föreslagna förbättringar

| Steg | Vad saknas? | Föreslagen förbättring |
|---|---|---|
| 1 | Korrelation med brandväggsloggar | Logga nekade anslutningar med flödes-ID. |
| 2 | Bekräftade autentiseringsförsök | Utöka SSH-detektionen till samtliga servrar. |
| 3 | Bekräftad lyckad inloggning | Säkerställ central insamling av lyckade SSH-inloggningar. |
| 4 | Bekräftad lateral rörelse | Korrelera utgående SSH-trafik med mottagarens autentiseringslogg. |
| 5 | Spårbarhet för DNS-tunnling | Inför DNS-loggning och detektion av avvikande DNS-frågor. |

## AI-bedömningar

Se [ai-domar](ai-domar).


##### upddateringar:
2026-12-01 jesperthomsen-git@elev-43: Tagit bort huvuddelen mot en verifierad del # Milstolpe 8 – elev-43:s Huvudfallet.
2026-12-01 jesperthomsen-git@elev-43: Lagt till allas korrelationsrapporter till en fullständig rapport.
2026-12-01 jesperthomsen-git@elev-43: lagt till ### Återstående kompletteringar – elev-05
