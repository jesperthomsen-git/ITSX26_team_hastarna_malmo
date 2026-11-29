# Vecka 8 – Instuderingsövningar

## Ö1 – Normal eller avvikande TCP?

- A: Normalt eftersom TCP-handskakningen genomförs, data skickas och anslutningen avslutas korrekt.
- B: Avvikande eftersom en IP-adress skickar SYN till flera olika portar och får RST tillbaka. Detta tyder på portskanning.
- C: Normalt eftersom återsändningar kan förekomma vid en långsam anslutning.
- D: Normalt eftersom en stängd port svarar med RST.

## Ö2 – Avfärda bruset

Vanliga ARP- och DNS-förfrågningar är normalt i ett nätverk.

200 ARP-svar per sekund utan förfrågningar avviker och kan vara ARP-spoofing. En DNS-förfrågan med en lång slumpmässig subdomän kan tyda på DNS-tunnling.

## Ö3 – Fel port för protokollet

- A: HTTP på port 443 avviker eftersom trafiken förväntas vara krypterad.
- B: SSH på port 80 kan vara en felkonfiguration eller ett försök att kringgå brandväggen.
- C: Ett DNS-svar på 4000 byte är ovanligt stort och kan tyda på exempelvis DNS-tunnling eller amplifiering.

## Ö4 – Felkonfiguration eller angrepp?

Jag skulle bedöma detta som en möjlig felkonfiguration eftersom anslutningsförsöken sker regelbundet mot samma IP-adress och port.

Vid en portskanning förväntar jag mig försök mot flera olika portar under en kortare tidsperiod.

## Ö5 – ATT&CK

1. T1046 – Network Service Discovery.
2. T1110 – Brute Force.
3. T1078 – Valid Accounts.
4. T1021 – Remote Services.
5. T1048 – Exfiltration Over Alternative Protocol.

## Ö6 – Kryptering är inte exfiltration

Även om trafiken är krypterad kan jag fortfarande analysera destinationen, trafikens riktning, datavolymen och tidpunkten.

Genom att jämföra detta med min baseline kan jag identifiera avvikelser. Krypterad trafik behöver inte innebära att information stjäls.

## Ö7 – Stämmer, fel eller ogrundat?

Hypotesen är ogrundad eftersom trafiken är krypterad och filtret letar efter HTTP POST.

Filtret fungerar, men det är inte lämpligt för att bekräfta hypotesen.

Skillnaden mellan fel och ogrundat är att fel innebär att bevisen säger emot hypotesen, medan ogrundat innebär att det saknas tillräckliga bevis.

## Ö8 – Tidsstämplar

- Loggpost: 08:14:03 UTC.
- Paket: 08:14:03,402 UTC.
- Tidsskillnad: 0,402 sekunder.

Det kan vara samma händelse eftersom tidsskillnaden är liten. Jag behöver även kontrollera tidszonerna och om det finns någon skillnad mellan systemens klockor.

## Ö9 – Lucka eller ingen händelse?

Jag skulle först kontrollera att min sökning är korrekt, därefter tidsfönstret och slutligen om loggningen är aktiverad.

Genom att söka efter en händelse som jag vet har inträffat kan jag kontrollera att sökningen fungerar.

## Ö10 – Från lucka till ändring

Om SSH-trafik mellan interna servrar syns i paketfångsten men inte i loggarna behöver loggningen förbättras.

Jag skulle föreslå att SSH-loggar skickas till loggservern och att en detektionsregel skapas för oväntad SSH-trafik mellan servrarna.

Genom nätverkssegmentering kan vi även begränsa SSH-trafiken så att administration endast sker via jump-servern.