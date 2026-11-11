# Verifiering – elev-35

Testhändelsen skapades på `elev-35` med följande kommando:

```bash
logger --rfc5424 -p local6.notice -t verification "Elev-35 verifierar att manuell loggning skickas till centralserver."
```

`local6.notice` valdes eftersom serverns vidarebefordringsregel tillåter facility `local6`.

Händelsen söktes fram centralt från jump-servern:

```bash
loggsök "Elev-35 verifierar"
```

Sökningen gav följande resultat:

```text
mottaget 2026-11-11T08:51:29.282Z TLS | 2026-11-11T08:51:28.869358+00:00 172.20.1.135 elev-35 logger[3577] 1 2026-11-11T08:51:28.869199+00:00 elev-35 verification - - [timeQuality tzKnown="1" isSynced="1" syncAccuracy="327116"] Elev-35 verifierar att manuell loggning skickas till centralserver.
```

| Uppgift | Resultat |
|---|---|
| Värdnamn | `elev-35` |
| IP-adress | `172.20.1.135` |
| Identifierare | `verification` |
| Händelsetid (UTC) | `2026-11-11 08:51:28.869199` |
| Mottagningstid (UTC) | `2026-11-11 08:51:29.282` |
| Transport | TLS |

Sökningen visar att testhändelsen kan hittas centralt med värdnamn, tidsstämpel och testmeddelande. Mottagningen skedde cirka 0,413 sekunder efter händelsetiden. Det inre RFC 5424-meddelandet är bevarat i loggtexten.