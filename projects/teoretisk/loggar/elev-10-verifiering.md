# Verifiering – elev-10

En testhändelse med identifieraren `verification` skapades på `elev-10`. Följande sökning kan användas på jump-servern för att hitta meddelandet centralt:

```bash
loggsök "Elev-10 verifierar"
```

Centralt loggutdrag:

```text
mottaget 2026-11-09T10:19:03.764Z TLS | 2026-11-09T10:19:03.519481+00:00 172.20.1.110 elev-10 journal[5612] 1 2026-11-09T10:19:03.519331+00:00 elev-10 verification - - [timeQuality tzKnown="1" isSynced="1" syncAccuracy="410731"] Elev-10 verifierar att manuell loggning skickas till centralserver.
```

| Uppgift | Resultat |
|---|---|
| Värdnamn | `elev-10` |
| IP-adress | `172.20.1.110` |
| Identifierare | `verification` |
| Händelsetid (UTC) | `2026-11-09 10:19:03.519331` |
| Mottagningstid (UTC) | `2026-11-09 10:19:03.764` |
| Transport | TLS |

Loggutdraget visar att testhändelsen finns centralt med värdnamn, tidsstämpel och testmeddelande. Mottagningen skedde cirka 0,245 sekunder efter händelsetiden. Det inre RFC 5424-meddelandet är bevarat i loggtexten.