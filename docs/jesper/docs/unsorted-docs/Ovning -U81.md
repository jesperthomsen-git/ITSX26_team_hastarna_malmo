DNS Tunnels:

0 c22phyfs
0 nnxxe5q korv
0 guxqgtvs


1 5lgzatxy 
1 mjqxg5dv bastu
1 lggtazji

2 gk3kqh4b
2 i37p42ao
2 nnuxi5dfnq kittel

3 etiqwher
3 onvxs3du skylt
3 g7qwqw3e

# Vad finns? Vilka protokoll förekommer?

| Protokoll  | Antal paket Funktion
|---|---|
|Ethernet    | 768	
|IP	         | 768	
|TCP         | 732	
|UDP         | 36	
|DNS         | 36	
|HTTP        | 10	
|SSH         | 34	

# Vilka pratar? Vilka IP-adresser kommunicerar?
10 unika IP addresser varpå en är min IP

### Dessa IP addresser är dem som framkommer mest i paketfångsten:

172.20.1.107 - 172.20.1.143 har högst tafrik mellan varandra med 602 paket fram och tillbaka

172.20.1.58 - 172.20.1.143 med 70 paket fram och tillbaka

185.12.64.1 - 172.20.1.143 36 paket fram och tillbaka

### Portar: 
* 224 på port 44000
* 105 på port 22

Vanlig trafik på port 80

# Vad är normalt?	Vad stämmer med baslinjen?

* min egna IP adress.
* SSH – port 22.
* HTTPS – port 443.
* HTTP – port 80.

# Vad avviker?	Vilken trafik är misstänkt?

- 98 paket mot port 22 – oväntad SSH-trafik.
- 224 paket mot port 44000 – oväntad port och upprepad trafik.
- 35 paket mot port 1514 – trafik utanför min baseline.
- Flera DNS-förfrågningar som behöver undersökas.

Avvikelserna behöver analyseras vidare för att avgöra
om de beror på normal trafik, felkonfiguration eller attack.


# Vad hände?	I vilken tidsordning sker händelserna?

1. Attacken började med en misstänkt nätverksskanning (T1046), bevis; SYN-paket fick RST som svar.

2. Därefter ser jag brute force-angrepp mot SSH (T1110) med ett lyckat inloggningsförsök.

3. Angriparen användemin IP address, sannolikt lyckades inloggningen (T1078) för att förflytta sig lateralt (T1021) till en annan IP-adress som var samma IP som attackerade.

4. i slutet av paketfångsten ser jag DNS-tunnling, vilket tyder på möjlig exfiltration av data från min IP (T1048).

# Vad betyder det?	Är det ett angrepp eller en felkonfiguration?

* Vilka konsekvenser kan attacken ha fått?
	Konsekvenserna i denna paketfångst visar tecken på DNS tunneling(bevis på att det var genom inlämning av flagga). Detta kan vara farligt då känslig information kan ha skickats över till angriparens server

* Vilka säkerhetsbrister kan ha möjliggjort attacken?
	det första jag tänker på är hur angriparen tog sig in, detta var genom bruteforce så det kan antyda på för svagt lösenord. När angriparen då lyckades komma in så skyddades inte min server ytterligare genom nftables regler eller SELinux som kan ha stoppat attacken genom att hindra åtkomst till nftables.

	Förtydligande: det är inte bevisat att SELinux kan ha stoppat ändringen till nftables

* Vilka åtgärder skulle du rekommendera?
Jag skulle undersöka lösenordstyrkan, nftables med ssh regel som endast tillåter mig att koppla till ssh och möjligtvis kontrolla SELinux.

Då jag endast kör SSH via nycklar så kan jag bekräfta statusen genom "sudo sshd -T | grep -E 'passwordauthentication|pubkeyauthentication|kbdinteractiveauthentication'"

här kan jag se att lösenordsaut. är fortfarande påslaget. detta är en attackyta som kunde ha förhindrat denna slags attack




## Avvikelselista

| Tidpunkt (relativ) | Flöde | Avvikelse | Paketnummer | Säkerhetsgrad | Bedömning | verifiering |
|---|---|---|---|---|---|---|
| 0,984–170,994 s | TCP 1514 | 35 paket mot samma mål(172.20.1.58) och port 1514 med cirka 5 sekunders intervall | 5, 7, 9, 11, 23, 765, 767 | Hög | Felkonfiguration, verifierad genom U8.4 | tshark -r U8.1-scenario.pcap -Y "tcp.dstport == 1514" -T fields -e frame.number -e frame.time_relative|
|104.612-122.394 s|TCP 44000 |221 paket mot samma mål(172.20.1.143) mot olika portar som slutar på 22 på korta tidsintervaller |87, 89, 91, 529, 531, 533, 657 | Hög |Portskanning, verifierad genom U8.2. (T1046)|tshark -r U8.1-scenario.pcap -Y "tcp.srcport == 44000 && tcp.flags.syn == 1 && tcp.flags.ack == 0" -T fields -e frame.number -e frame.time_relative -e tcp.dstport | sort -n | uniq -c|
| 119,297–122,755 s | TCP 22 | 15 täta anslutningsförsök med varierande källportar | 535, 545, 555, 647, 657, 667, 677 | Medel | SSH brute force, verifierad genom U8.2 (T1110)| tshark -r U8.1-scenario.pcap -Y "tcp.dstport == 22" -T fields -e tcp.stream | sort -n | uniq -c |
| 133,210 s | TCP 22, utgående | SSH-anslutning mot en annan IP-adress efter tidigare misstänkt angrepp | 698–707 | Hög | Lateral rörelse, verifierad genom U8.2 (T1021.004) | wireshark: ip.src == 172.20.1.143 && tcp.dstport==22|
| 137–141 s | DNS TXT | Upprepade DNS-frågor med kodliknande subdomäner mot samma domän | 710, 712, 714, 716, 728, 738, 740, 742 | Hög | DNS-tunnling, verifierad genom flagginlämning (T1048) | wireshark: ip.src == 172.20.1.143 && dns |


## Angreppets tidslinje

| Steg | Relativ tid (s) | Händelse | ATT&CK | Avvikelse |
|---|---|---|---|---|
| 1 | 104,612–116,229 | Portskanning | T1046 | 2 |
| 2 | 119,297–122,755 | SSH brute force | T1110 | 3 |
| 3 | 126,433 | Misstänkt lyckad SSH-inloggning | T1078 | 3 |
| 4 | 133,210 | Misstänkt lateral rörelse | T1021.004 | 4 |
| 5 | 137–141 | DNS-tunnling | T1048 | 5 |