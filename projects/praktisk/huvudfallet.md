| Händelse | Huvudfallet - Elev 43 | Elev 05 | Elev 10 | Elev 35 | Skillnader |
|---|---|---|---|---|---|
| Portskanning | 220 SYN-paket | Skanning mot 172.20.1.105 | | | 220 SYN-paket |
| SSH brute force | 15 anslutningsförsök | Korta SSH-försök mot port 22 | | | 15 försök |
| Lateral rörelse | Paket 698–707 | Ingen lateral SSH-rörelse noterad | | | Avviker från huvudfallets paketintervall |
| DNS-tunnling | DNS TXT | DNS-frågor med base32-subdomäner | | | Kodad data i subdomäner i stället för enbart TXT-post |
| Felkonfiguration | TCP 1514 | Flöde i jämn takt | | | Samma port (1514) |
