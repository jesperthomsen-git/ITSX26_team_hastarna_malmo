# ITSX26_team_hastarna_malmo
Intro:
Uppdragsgivaren är ett mellanstort svenskt företag med drift i molnet och krav på att kunna visa vem som gjort vad i efterhand. I dag är internnätet platt, alla servrar når varandra och loggarna ligger kvar lokalt på respektive maskin. Teamet får i uppdrag att segmentera miljön enligt Zero Trust-principer, sätta upp central loggning med säkerhetsövervakning och dokumentera lösningen så att uppdragsgivarens egen driftpersonal kan ta över den.

--------------------------------------------

## projektstruktur

Projektstrukturen ser ut som följande

<pre>
ITSX26_team_hastarna_malmo/
├── README.md
├── .gitignore
├── 01-adressplan.md
├── 02-trafikbaslinje.md
├── 03-tillitsregler.md
├── Teamöverrenskommelse.md
├── adressplan.md
├── ai-usage-template.md
├── ai-usage.md
├── SDP/
├── apps/
├── docs/
│    ├── edvin/
│    ├── jesper/
│    ├── ludvig/
│    ├── stefan/
│    └── old-docs/ #legacy filer för äldre dokument som inte längre används.
├── evidence/
├── policy/
├── projects/
│   ├── praktisk/              # Implementation, konfigurationer och verifieringar.
│   └── teoretisk/             # Analyser, resonemang och underlag.
├── scripts/
│
└── projektinlamning/          # För projektets inlämning
    ├── README.md              # Innehållsförteckning
    ├── 01-adressplan.md
    ├── 02-zonmodell.md
    ├── 03-regelverk.md
    ├── 04-testprotokoll.md
    ├── 05-loggstrategi.md
    ├── 06-detektioner.md
    ├── 07-playbooks.md
    ├── 08-hardningsrapport.md
    ├── 09-incidentrapport/
    │   ├── README.md
    │   ├── tidslinje.md
    │   ├── skillnadstabell.md
    │   ├── korrelationstabell.md
    │   ├── ai-domar.md
    │   └── andringsforslag.md
    ├── 10-beslutsunderlag.md
    └── 11-metodbilaga.md
</pre>

--------------------------------------------

## Projekt sammanfattning

Grupparbetet skapar en segmenterad miljö som bygger upp projektet med milstolpar baserat på veckoindelning
