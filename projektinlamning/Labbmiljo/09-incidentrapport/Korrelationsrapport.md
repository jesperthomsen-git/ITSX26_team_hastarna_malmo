
# Korrelationstabell – Milstolpe 8

**Tidsreferens:** Relativ tid i sekunder från fångstens början.
Kompletteras med UTC.
**Huvudfall:** elev-43

## Korrelationstabell

| Steg | Nätverksbevis (paketnr + tid) | Loggbevis | Larmade en detektion? | Lucka |
|---|---|---|---|---|
| 1 – Portskanning (T1046) | Paket 87–533, 104,612–116,229 s. SYN mot flera portar. | Ej verifierat | Ej verifierat | Brandväggsloggar behöver undersökas. |
| 2 – Misstänkt brute force (T1110) | Paket 535–677, 119,297–122,755 s. Upprepade SSH-anslutningar. | Ej verifierat | D1 relevant, men monitorn gäller elev-10. | SSH-loggar behövs för att styrka autentiseringsförsök. |
| 3 – Misstänkt lyckad SSH-inloggning (T1078) | Paket 689, 126,433 s. Längre SSH-session. | Ej verifierat | Ej verifierat | Lyckad autentisering behöver styrkas med sshd-logg. |
| 4 – Misstänkt lateral rörelse (T1021.004) | Paket 698–707, 133,210 s. Utgående SSH-anslutning. | Ej verifierat | Ej verifierat | Loggar från mottagande server behövs. |
| 5 – DNS-tunnling (T1048) | Paket 710, 712, 714, 716, 728, 738, 740, 742. Tid 137–141 s. Kodliknande DNS-frågor. | Ej verifierat | D4 är inte implementerad. | DNS-loggar och fungerande detektion saknas som verifieringsunderlag. |

## Skillnader mot huvudfallet

Se [skillnadstabell.md](skillnadstabell.md).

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





Milstolpe 8 – elev-35:s jämförelse med huvudfallet
Fångst: U8.1-scenario.pcap (elev-35)
Datum: 2026-11-18
Tidsreferens: UTC. Alla tider och paketnummer nedan gäller elev-35.

Skillnader mot huvudfallet
| Steg i huvudfallet | Elev-35 | Skillnad mot huvudfallet |
|---|---|---|
| Portskanning | Från kl. 11:12:22 skickade 172.20.1.119:44000 220 SYN-paket till flera portar på 172.20.1.135. Första paketet var 85. | Portskanning syns i båda fångsterna. |
| SSH-inloggning | Kl. 11:12:38–11:12:41 såg jag 15 anslutningsförsök mot port 22 (paket 533–675). Sessionen från 172.20.1.119:45605 började i paket 685 kl. 11:12:44,886971. På elev-35 registrerade sshd en lyckad lösenordsinloggning från samma IP och källport kl. 11:12:46,429041. | Båda fångsterna visar en lyckad inloggning. I min fångst föregicks den av 15 anslutningsförsök. |
| Lateral rörelse via SSH | Jag hittade ingen utgående SSH-anslutning från min server till en annan intern värd efter inloggningen. | Den vidare SSH-anslutningen i huvudfallet saknar motsvarighet i min analys. Nästa observerade steg var DNS-trafiken. |
| DNS TXT | Kl. 11:12:53–11:12:57 såg jag 14 TXT-frågor i paketintervallet 696–728. | TXT-trafik syns i båda fångsterna. I min fångst kom den efter inloggningen utan någon observerad lateral SSH-anslutning däremellan. |
| Återkommande trafik till TCP/1514 | Jag såg 34 SYN-paket till 172.20.1.58:1514 med ungefär fem sekunders mellanrum och RST-svar. | Båda fångsterna visar regelbundna anslutningsförsök som avvisas. Mönstret stöder hypotesen om en felkonfiguration. |