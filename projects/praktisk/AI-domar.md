## AI-domar

AI-assistenten gav förslag under utredningen. Jag kontrollerade varje förslag mot paketen och loggen.

| Förslag | Dom | Skäl | Paketnummer |
|---|---|---|---|
| Att den långa SSH-sessionen var en lyckad inloggning (T1078) | Stämmer | Loggposten `Accepted password` har samma källa, port och tid inom ett par sekunder. | 533 |
| Att DNS-tunnelns första TXT-paket var paket 566 | Fel, rättat | Listan var sorterad på längd och inte på tid. När jag sorterade på tid var det första TXT-paketet 552 (11:12:25 UTC). | 552 |
| Att SSH från min server vidare till en annan maskin är lateral rörelse (T1021) | Delvis ogrundat | Anslutningen finns (handskakning, SSH-start, avslut), men sessionen är bara ca 0,24 s och visar ingen inloggning. Jag skriver det som en hypotes. | 542–551 |
| Att SSH brute force (T1110) saknas i min fångst | Stämmer | Filtret `tcp.dstport==22 && tcp.flags.syn==1` ger bara 3 SYN: ett i skanningen (219), en inloggning (533) och SSH vidare från min server (542). Inga många korta försök. | 219, 533, 542 |  