| Händelse | Huvudfallet - Elev 43 | Elev 05 | Elev 10 | Elev 35 | Skillnader |
|---|---|---|---|---|---|
| Portskanning | 220 SYN-paket | | 220 SYN-paket från en källa (källport 44000) mot många olika portar, första paket 83 | | Elev 10: samma antal som huvudfallet |
| SSH brute force | 15 anslutningsförsök | | Saknas. Bara en avbruten anslutning mot port 22 (paket 219–221) och en lång session (paket 533) | | Elev 10: steget finns inte |
| Lateral rörelse | Paket 698–707 | | Paket 542–551, SSH från servern vidare till en annan intern maskin | | Elev 10: samma mönster (10 paket), andra paketnummer |
| DNS-tunnling | DNS TXT | | 14 TXT-frågor mot samma domän, första paket 552 | | |
| Felkonfiguration | TCP 1514 | | SYN var 5:e sekund mot loggservern port 1514, svar RST | | Elev 10: samma |
