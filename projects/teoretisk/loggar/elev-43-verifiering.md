# Verifiering – elev-43

Testhändelsen skapades på `elev-43` med följande kommando:

```bash
logger --rfc5424 -p user.notice -t verification "Elev-43 verifierar att manuell loggning skickas till centralserver."
```

Händelsen söktes fram centralt med:

```bash
loggsök verification
```

Sökningen gav följande resultat:

```text
mottaget 2026-11-09T09:52:50.192Z TLS | 2026-11-09T09:52:49.876987+00:00 172.20.1.143 elev-43 logger[5496] 1 2026-11-09T09:52:49.876680+00:00 elev-43 verification - - [timeQuality tzKnown="1" isSynced="1" syncAccuracy="2082485"] Elev-43 verifierar att manuell loggning skickas till centralserver.
```

| Uppgift | Resultat |
|---|---|
| Värdnamn | `elev-43` |
| IP-adress | `172.20.1.143` |
| Identifierare | `verification` |
| Händelsetid (UTC) | `2026-11-09 09:52:49.876680` |
| Mottagningstid (UTC) | `2026-11-09 09:52:50.192` |
| Transport | TLS |

Testhändelsen identifierades i sökresultatet genom taggen `verification` och meddelandet för `elev-43`. Loggutdraget visar värdnamn och tidsstämpel samt att händelsen mottagits centralt via TLS. Mottagningen skedde cirka 0,315 sekunder efter händelsetiden. Det inre RFC 5424-meddelandet är bevarat i loggtexten.