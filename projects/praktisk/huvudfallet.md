# Huvudfallet

Huvudfallet är taget från Databasens egna paketfångst(Elev 43). Fångsten har sedan jämförts mot andra i teamet och saden skapat en tabell av resultatet.


## huvudfallet tillsammans med laget
| Händelse | Huvudfallet - Elev 43 | Elev 05 | Elev 10 | Elev 35 | Skillnader |
|---|---|---|---|---|---|
<<<<<<< HEAD
| Portskanning | 220 SYN-paket | | 220 SYN-paket från en källa (källport 44000) mot många olika portar, första paket 83 | | Elev 10: samma antal som huvudfallet |
| SSH brute force | 15 anslutningsförsök | | Saknas. Bara en avbruten anslutning mot port 22 (paket 219–221) och en lång session (paket 533) | | Elev 10: steget finns inte |
| Lateral rörelse | Paket 698–707 | | Paket 542–551, SSH från servern vidare till en annan intern maskin | | Elev 10: samma mönster (10 paket), andra paketnummer |
| DNS-tunnling | DNS TXT | | 14 TXT-frågor mot samma domän, första paket 552 | | |
| Felkonfiguration | TCP 1514 | | SYN var 5:e sekund mot loggservern port 1514, svar RST | | Elev 10: samma |
=======
| Portskanning | 220 SYN-paket | Skanning mot 172.20.1.105 | 220 SYN-paket från en källa (källport 44000) mot många olika portar, första paket 83 | 220 SYN-paket från 172.20.1.119 (källport 44000) mot 220 olika portar på 172.20.1.135. Första paketet är 85. | 220 SYN-paket |
| SSH brute force | 15 anslutningsförsök | Korta SSH-försök mot port 22 | Saknas. Bara en avbruten anslutning mot port 22 (paket 219–221) och en lång session (paket 533) | 15 korta SSH-anslutningar till 172.20.1.135 på port 22. Den första börjar i paket 533 och den sista i paket 675. Sessionen med lyckad inloggning börjar i paket 685. | 15 försök |
| Lateral rörelse | Paket 698–707 | Ingen lateral SSH-rörelse noterad | Paket 542–551, SSH från servern vidare till en annan intern maskin | Ingen vidare SSH-anslutning från 172.20.1.135 till en annan intern maskin syns i fångsten. | Avviker från huvudfallets paketintervall |
| DNS-tunnling | DNS TXT | DNS-frågor med base32-subdomäner | 14 TXT-frågor mot samma domän, första paket 552 | 14 DNS TXT-frågor till underdomäner under sync.telemetri-app.net. Första frågan är paket 696 och sista är paket 728. | Kodad data i subdomäner i stället för enbart TXT-post |
| Felkonfiguration | TCP 1514 | Flöde i jämn takt | SYN var 5:e sekund mot loggservern port 1514, svar RST | 34 SYN-paket till loggservern 172.20.1.58 på TCP-port 1514, ungefär var femte sekund. Loggservern svarar med RST. | Samma port (1514) |
>>>>>>> origin/main
