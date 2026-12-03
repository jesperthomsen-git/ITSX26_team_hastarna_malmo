# F4 – avvikelse vid verifiering

Förväntat: TCP-anslutning från elev-35 till 10.40.4.10:80 upprättas.
Faktiskt: timeout både i testskriptet och vid separat felsökning.

Underlag:
- Routen väljer eth2 med källadress 10.40.4.42 via 10.40.4.1.
- F4-regelns accept-räknare visar 5 paket.
- Fångsten visar tre utgående SYN-paket till 10.40.4.10:80 utan synligt svar.

Bedömning:
Den lokala utgående F4-regeln tillåter trafiken och paket lämnar servern.
Flödets funktion är inte verifierad. Målserverns adress, inkommande
brandvägg, HTTP-tjänst och returväg behöver kontrolleras.
Regeln har inte breddats för att försöka lösa avvikelsen.
