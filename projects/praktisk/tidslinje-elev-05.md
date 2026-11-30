# Tidslinje – Elev 05: (fångst U8.1)

Alla tider är UTC ur fångsten. Datum: 2026-11-18

| Tid (UTC) | Flöde | Avviker | Paket | Loggpost | Säkerhet | Bedömning |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 11:13:44,027 | 172.20.1.109 → 172.20.1.105, SYN mot port 403 (första i skanningen) | en källa, många olika portar, tätt | 87 | ingen | Hög | angrepp, T1046 |
| 11:13:53,533 | 172.20.1.109 → 172.20.1.105 port 22, SYN | port 22 hittad öppen under skanningen | 454 | ingen | Medel | angrepp, T1046 |
| 11:14:01,571 | 172.20.1.109 → 172.20.1.105 port 22, SYN (15 korta försök) | upprepade korta anslutningsförsök mot SSH | 537–677 | ingen | Hög | angrepp, T1110 |
| 11:14:07,536 | 172.20.1.109:48090 → 172.20.1.105 port 22, SYN | start på lång SSH-session | 689 | | Medel | angrepp, T1078 (hypotes, bekräftad av loggposten) |
| 11:14:XX,XXX | (loggpost) sshd: Accepted password för student från 172.20.1.109 port 48090 (`nonce: fdda94dc`) | inloggning lyckades | 689 | ja, wazuh-alerts/archives, rule 5715 | Hög | stöder paket 689 |
| 11:14:17,217 | 172.20.1.105 → 185.12.64.1, DNS TXT-fråga mot `*.sync.telemetri-app.net` | långt kodat namn, första i tunneln | 700 | ingen | Hög | angrepp, T1048 |
| 11:12:01 → | 172.20.1.105 → 172.20.1.58 port 1514, SYN var 5:e sekund, svar RST | jämn takt, ett enda mål | 5, 7, 9 … | ingen | Hög | felkonfiguration |