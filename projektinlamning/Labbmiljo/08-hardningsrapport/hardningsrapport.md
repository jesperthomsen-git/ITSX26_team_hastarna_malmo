# Härdningsrapport – Team 4 Hästarna

## Härdningsåtgärder

| Nr | Åtgärd | Motivering – varför just här | Förväntad effekt | Hur den verifierades | Skript? |
|---|---|---|---|---|---|
| 1 | SELinux Enforcing | Förhindra otillåten åtkomst | Säkerhetspolicyn verkställs | getenforce | Ja |
| 2 | Egen SELinux-domän för zonvakt | Isolera tjänsten från övriga systemet | Begränsad åtkomst till systemresurser | ps -eZ och semodule -l | Delvis |
| 3 | Begränsade tjänstebehörigheter | Tillämpa minsta privilegium | Tillåtna operationer fungerar och otillåtna nekas | testa-zonvakt.sh | Ja |
| 4 | Begränsning av öppna portar | Minska systemets angreppsyta | Endast nödvändiga tjänster exponeras | ss -tulpen och brandväggstester | Delvis |

## Verifiering per server

| Server | Enforcing | Tillåten operation | Nekad operation | Wazuh |
|---|---|---|---|---|
| elev-05 | Godkänd | Godkänd | Godkänd | Verifierad |
| elev-10 | Godkänd | Godkänd | Godkänd | Verifierad |
| elev-35 | Godkänd | Godkänd | Godkänd | Verifierad |
| elev-43 | Godkänd | Godkänd | Godkänd | Verifierad |

## Gemensamma systemkontroller

Samtliga fyra teammedlemmar har verifierat
SELinux och zonvakt på respektive server.

| Kontroll | Kommando | Resultat |
|---|---|---|
| SELinux-läge | `getenforce` | Enforcing |
| Installerade policyer | `sudo semodule -l` | Kontrollerat |
| Processkontexter | `ps -eZ` | Kontrollerat |
| Tjänstestatus | `sudo systemctl is-active zonvakt` | active |

Kontrollerna genomfördes den 23 november 2026.

Resultaten finns sammanställda i
[hardeningloggv7.md](hardeningloggv7.md).

## Verifieringsunderlag

- [Gemensam härdningslogg](hardeningloggv7.md)
- [Verifieringsskript](SELinux/verifiera-hardning.sh)
- [Testskript för zonvakt](SELinux/testa-zonvakt.sh)
- [Brandväggens testprotokoll](../04-testprotokoll/)
- [Loggstrategi](../05-loggstrategi/)

## Kvarstående dokumentation

- Verifieringsresultat efter omstart per server.
- Exakta processkontexter för zonvakt.
- Hänvisningar till genomförda brandväggstester.