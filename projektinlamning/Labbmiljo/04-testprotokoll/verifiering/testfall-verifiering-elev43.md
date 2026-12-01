Verifiering av CSV skript på inkommande: `sudo journalctl -k --since today | grep "ZON-IN-DROP"`

Dec 01 11:16:32 elev-43 kernel: ZON-IN-DROP IN=eth1 OUT= MAC=86:00:00:26:0f:80:d2:74:7f:6e:37:e3:08:00 SRC=172.20.1.2 DST=172.20.1.143 LEN=60 TOS=0x00 PREC=0x00 TTL=63 ID=4834 DF PROTO=TCP SPT=35584 DPT=80 WINDOW=64860 RES=0x00 SYN URGP=0
Dec 01 11:16:33 elev-43 kernel: ZON-IN-DROP IN=eth1 OUT= MAC=86:00:00:26:0f:80:d2:74:7f:6e:37:e3:08:00 SRC=172.20.1.2 DST=172.20.1.143 LEN=60 TOS=0x00 PREC=0x00 TTL=63 ID=4835 DF PROTO=TCP SPT=35584 DPT=80 WINDOW=64860 RES=0x00 SYN URGP=0
Dec 01 11:18:12 elev-43 kernel: ZON-IN-DROP IN=eth1 OUT= MAC=86:00:00:26:0f:80:d2:74:7f:6e:37:e3:08:00 SRC=172.20.1.2 DST=172.20.1.143 LEN=60 TOS=0x00 PREC=0x00 TTL=63 ID=64807 DF PROTO=TCP SPT=47704 DPT=80 WINDOW=64860 RES=0x00 SYN URGP=0
Dec 01 11:18:13 elev-43 kernel: ZON-IN-DROP IN=eth1 OUT= MAC=86:00:00:26:0f:80:d2:74:7f:6e:37:e3:08:00 SRC=172.20.1.2 DST=172.20.1.143 LEN=60 TOS=0x00 PREC=0x00 TTL=63 ID=64808 DF PROTO=TCP SPT=47704 DPT=80 WINDOW=64860 RES=0x00 SYN URGP=0
Dec 01 11:32:44 elev-43 kernel: ZON-IN-DROP IN=eth1 OUT= MAC=86:00:00:26:0f:80:d2:74:7f:6e:37:e3:08:00 SRC=172.20.1.2 DST=172.20.1.143 LEN=60 TOS=0x00 PREC=0x00 TTL=63 ID=38174 DF PROTO=TCP SPT=35378 DPT=80 WINDOW=64860 RES=0x00 SYN URGP=0
Dec 01 11:32:45 elev-43 kernel: ZON-IN-DROP IN=eth1 OUT= MAC=86:00:00:26:0f:80:d2:74:7f:6e:37:e3:08:00 SRC=172.20.1.2 DST=172.20.1.143 LEN=60 TOS=0x00 PREC=0x00 TTL=63 ID=38175 DF PROTO=TCP SPT=35378 DPT=80 WINDOW=64860 RES=0x00 SYN URGP=0
Dec 01 11:32:47 elev-43 kernel: ZON-IN-DROP IN=eth1 OUT= MAC=86:00:00:26:0f:80:d2:74:7f:6e:37:e3:08:00 SRC=172.20.1.2 DST=172.20.1.143 LEN=60 TOS=0x00 PREC=0x00 TTL=63 ID=11373 DF PROTO=TCP SPT=38850 DPT=80 WINDOW=64860 RES=0x00 SYN URGP=0
Dec 01 11:32:48 elev-43 kernel: ZON-IN-DROP IN=eth1 OUT= MAC=86:00:00:26:0f:80:d2:74:7f:6e:37:e3:08:00 SRC=172.20.1.2 DST=172.20.1.143 LEN=60 TOS=0x00 PREC=0x00 TTL=63 ID=11374 DF PROTO=TCP SPT=38850 DPT=80 WINDOW=64860 RES=0x00 SYN URGP=0
Dec 01 11:37:34 elev-43 kernel: ZON-IN-DROP IN=eth1 OUT= MAC=86:00:00:26:0f:80:d2:74:7f:6e:37:e3:08:00 SRC=172.20.1.2 DST=172.20.1.143 LEN=60 TOS=0x00 PREC=0x00 TTL=63 ID=16197 DF PROTO=TCP SPT=55276 DPT=80 WINDOW=64860 RES=0x00 SYN URGP=0
Dec 01 11:37:35 elev-43 kernel: ZON-IN-DROP IN=eth1 OUT= MAC=86:00:00:26:0f:80:d2:74:7f:6e:37:e3:08:00 SRC=172.20.1.2 DST=172.20.1.143 LEN=60 TOS=0x00 PREC=0x00 TTL=63 ID=16198 DF PROTO=TCP SPT=55276 DPT=80 WINDOW=64860 RES=0x00 SYN URGP=0
Dec 01 11:54:30 elev-43 kernel: ZON-IN-DROP IN=eth2 OUT= MAC=86:00:00:19:fb:c3:d2:74:7f:6e:37:e3:08:00 SRC=10.40.4.20 DST=10.40.4.34 LEN=60 TOS=0x00 PREC=0x00 TTL=63 ID=35328 DF PROTO=TCP SPT=41570 DPT=5432 WINDOW=64860 RES=0x00 SYN URGP=0
Dec 01 11:54:31 elev-43 kernel: ZON-IN-DROP IN=eth2 OUT= MAC=86:00:00:19:fb:c3:d2:74:7f:6e:37:e3:08:00 SRC=10.40.4.20 DST=10.40.4.34 LEN=60 TOS=0x00 PREC=0x00 TTL=63 ID=35329 DF PROTO=TCP SPT=41570 DPT=5432 WINDOW=64860 RES=0x00 SYN URGP=0

Verifiering av CSV skript på utgående: `sudo journalctl -k --since today | grep "ZON-UT-DROP"`
Dec 01 11:42:44 elev-43 kernel: ZON-UT-DROP IN= OUT=eth0 SRC=178.105.121.88 DST=2.28.140.211 LEN=60 TOS=0x08 PREC=0x40 TTL=64 ID=51980 DF PROTO=TCP SPT=50222 DPT=22 WINDOW=64240 RES=0x00 SYN URGP=0
Dec 01 11:42:45 elev-43 kernel: ZON-UT-DROP IN= OUT=eth0 SRC=178.105.121.88 DST=2.28.140.211 LEN=60 TOS=0x08 PREC=0x40 TTL=64 ID=51981 DF PROTO=TCP SPT=50222 DPT=22 WINDOW=64240 RES=0x00 SYN URGP=0
Dec 01 11:42:47 elev-43 kernel: ZON-UT-DROP IN= OUT=eth0 SRC=178.105.121.88 DST=2.28.140.211 LEN=60 TOS=0x08 PREC=0x40 TTL=64 ID=51982 DF PROTO=TCP SPT=50222 DPT=22 WINDOW=64240 RES=0x00 SYN URGP=0
Dec 01 11:42:51 elev-43 kernel: ZON-UT-DROP IN= OUT=eth0 SRC=178.105.121.88 DST=2.28.140.211 LEN=60 TOS=0x08 PREC=0x40 TTL=64 ID=51983 DF PROTO=TCP SPT=50222 DPT=22 WINDOW=64240 RES=0x00 SYN URGP=0
Dec 01 11:42:59 elev-43 kernel: ZON-UT-DROP IN= OUT=eth0 SRC=178.105.121.88 DST=2.28.140.211 LEN=60 TOS=0x08 PREC=0x40 TTL=64 ID=51984 DF PROTO=TCP SPT=50222 DPT=22 WINDOW=64240 RES=0x00 SYN URGP=0

Aktiv nftables vid verifiering: `sudo nft list ruleset`

<pre>
table inet zon {
        chain in {
                type filter hook input priority filter; policy drop;
                ct state established,related accept
                ct state invalid drop
                iif "lo" accept
                iifname "eth1" ip saddr 172.20.1.2 tcp dport 22 accept comment "D1 SSH från jump"
                iifname "eth1" ip saddr 172.20.1.10 tcp dport 22 accept comment "D2 kontroll från CTF"
                iifname "eth1" ip saddr { 172.20.1.2, 172.20.1.10 } ip daddr 172.20.1.143 tcp dport 7543 accept comment "D8 Zonvakt"
                iifname "eth1" ip saddr 172.20.1.10 ip daddr 172.20.1.143 tcp dport 80 accept comment "D9 CTF Apache"
                limit rate 10/minute burst 5 packets log prefix "ZON-IN-DROP " level info
        }

        chain ut {
                type filter hook output priority filter; policy drop;
                ct state established,related accept
                oif "lo" accept
                ip daddr { 185.12.64.1, 185.12.64.2 } meta l4proto { tcp, udp } th dport 53 accept comment "D3 DNS"
                ip daddr 213.239.239.164 udp dport 123 accept comment "D4 NTP chrony"
                ip daddr 172.20.1.58 tcp dport 6514 accept comment "D5 logg till loggserver över TLS"
                oifname "eth1" ip daddr 172.20.0.1 udp sport 68 udp dport 67 accept comment "D6 DHCP eth1"
                oifname "eth2" ip daddr 10.40.4.1 udp sport 68 udp dport 67 accept comment "D6 DHCP eth2"
                ip daddr 172.31.1.1 udp dport 67 accept comment "D6 DHCP ut"
                ip daddr 146.75.122.132 tcp dport 443 accept comment "D7 Rocky Linux paketuppdateringar"
                limit rate 10/minute burst 5 packets log prefix "ZON-UT-DROP " level info
        }
}
</pre>

## D3 – Kompletterande DNS-verifiering

**Datum:** 2026-12-01

| Testfall | Destination | Förväntat | Faktiskt | Status |
|---|---|---|---|---|
| D3-UDP-1 | 185.12.64.1:53 | Öppen | DNS-svar | Godkänd |
| D3-UDP-2 | 185.12.64.2:53 | Öppen | DNS-svar | Godkänd |
| D3-UDP-nek | 1.1.1.1:53 | Tyst | Timeout | Godkänd |
| D3-TCP-nek | 1.1.1.1:53 | Tyst | Timeout | Godkänd |

Båda nekade testfallen verifierades genom
ZON-UT-DROP med DPT=53 och respektive protokoll.

UDP: 15:16:59–15:17:02
TCP: 15:18:43–15:18:47

Tidigare positiva TCP-tester är också godkända.
Inga ändringar av regelverket genomfördes.

## D4 – NTP-verifiering

**Datum:** 2026-12-01

| Testfall | Destination | Förväntat | Faktiskt | Status |
|---|---|---|---|---|
| D4-till | 213.239.239.164:123/UDP | Öppen | Aktiv tidssynkronisering, Reach 377 | Godkänd |
| D4-nek | 162.159.200.1:123/UDP | Blockerad | PermissionError | Godkänd |

Blockeringen verifierades genom brandväggsloggen
15:28:03 med ZON-UT-DROP, PROTO=UDP och DPT=123.

## D5 – Kompletterande loggtrafiktest

**Datum:** 2026-12-01

| Testfall | Destination | Förväntat | Faktiskt | Status |
|---|---|---|---|---|
| D5-nek | 172.20.1.58:514/TCP | Tyst | Timeout (124) | Godkänd |

Blockeringen verifierades kl. 15:35:09–15:35:10
genom ZON-UT-DROP, PROTO=TCP och DPT=514.

Tidigare positivt test mot TCP/6514 är godkänt.
UDP/514 omfattades inte av detta test.

## D6 – DHCP-verifiering

**Datum:** 2026-12-01

NetworkManager bekräftar en tilldelad DHCP-adress
på eth0 kl. 15:06:14 efter systemstart.

De specifika D6-reglerna är inte verifierade.
Aktiva DHCP-tester avstås för att undvika
störningar i nätverksanslutningen.

Status: Delvis verifierad.

##### upddateringar:
2026-12-01 jesperthomsen-git@elev-43: lade till ## D3 – Kompletterande DNS-verifiering
2026-12-01 jesperthomsen-git@elev-43: lade till ## D4 – NTP-verifiering
2026-12-01 jesperthomsen-git@elev-43: lade till ## D6 – DHCP-verifiering
2026-12-01 jesperthomsen-git@elev-43: lade till ## D5 – Kompletterande loggtrafiktest