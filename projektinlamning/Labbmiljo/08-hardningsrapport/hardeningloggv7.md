# Hardening logg 2026-11-23

| elev-NN | getenforce && sudo systemctl is-active zonvakt && ps -eZ | sudo /usr/local/bin/verifiera-hardning | sudo ss -tulpen | Godkänt på tre kommandon? |
|---|---|---|---|---|
| elev-05 | SELinux: Enforcing. Zonvakt: active. | Kommandot ger utskrift på vad som 'GÄLLER' från bash-skriptet | tcp          LISTEN        0             5                          0.0.0.0:7505                    0.0.0.0:*            users:(("zonvakt",pid=1010,fd=3)) | X |
| elev-43 | SELinux: Enforcing. Zonvakt: active. | Kommandot ger utskrift på vad som 'GÄLLER' från bash-skriptet | tcp          LISTEN        0             5                          0.0.0.0:7543                    0.0.0.0:*            users:(("zonvakt",pid=991,fd=3)) | X |
| elev-10 | SELinux: Enforcing. Zonvakt: active. | Kommandot ger utskrift på vad som 'GÄLLER' från bash-skriptet | tcp          LISTEN        0             5                          0.0.0.0:7510                    0.0.0.0:*            users:(("zonvakt",pid=2851,fd=3)) | X |
| elev-35 | SELinux: Enforcing. Zonvakt: active. | Kommandot ger utskrift på vad som 'GÄLLER' från bash-skriptet | tcp  LISTEN  0  5  0.0.0.0:7535  0.0.0.0:*  users:(("zonvakt",pid=1018,fd=3)) | X |


## Kontroll av Wazuh
| elev-NN | location: *elev-NN* AND full_log: *zonvakt* |
|---|---|
| elev-05 | Genom location-kommando ser Ludvig sig själv i Wazuh |
| elev-43 | Genom location-kommando ser Jesper sig själv i Wazuh |
| elev-10 | Genom location-kommando ser Stefan sig själv i Wazuh |
| elev-35 | Genom location-kommando ser Edvin sig själv i Wazuh |


## Test zonvakt
| elev-NN | nano ~/testa-zonvakt.sh | cat  ~/zonvakt-test.log |
|---|---|---|
| elev-05 | Lagt in skript och verifierat | 2026-11-23T10:17:48+00:00 SELinux: Enforcing Test 1: Tillåten anslutning zonvakt elev-05 ok Test 2: Otillåten operation zonvakt elev-05 nekad: Permission denied |
| elev-43 | Lagt in skript och verifierat | 2026-11-23T10:10:59+00:00 SELinux: Enforcing Test 1: Tillåten anslutning zonvakt elev-43 ok Test 2: Otillåten operation zonvakt elev-43 nekad: Permission denied |
| elev-10 | Lagt in skript och verifierat | 2026-11-23T10:29:20+00:00 SELinux: Enforcing Test 1: Tillåten anslutning zonvakt elev-10 ok Test 2: Otillåten operation zonvakt elev-10 nekad: Permission denied |
| elev-35 | Lagt in skript och verifierat | 2026-11-23T10:13:03+00:00 SELinux: Enforcing Test 1: Tillåten anslutning zonvakt elev-35 ok Test 2: Otillåten operation zonvakt elev-35 nekad: Permission denied |