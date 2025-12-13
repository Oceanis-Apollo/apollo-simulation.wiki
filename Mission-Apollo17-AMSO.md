Le lancement était programmé pour 1972-12-07 02:53:00 UTC. Une interruption du compte à rebours à 30s du décollage a provoqué une décalage du lancement. Apollo 17 part à 1972-12-07 05:33:00.
Le moments importants de la mission sont:
- Décollage: 000:00:00 GET
- Earth orbit insertion: 000:11:53 GET
- Translunar injection : 003:12:37 GET  
- S-IVB/command and service module separation: 003:42:29 GET  
- Translunar docking: 003:56:45 GET  
- Spacecraft ejection: 004:45:00 GET
- First midcourse correction: 035:30:00 GET  
- Scientific instrument module door jettison: 081:32:40 GET  
- Lunar orbit insertion: 086:14:23 GET 
- S-IVB lunar impact: 086:59:43 GET  
- Descent orbit insertion: 090:01:37 GET 
- Lunar module undocking and separation: 107:47:56 GET  
- Circularization maneuver: 109:17:29 GET  
- Lunar module descent orbit insertion: 109:22:42 GET  
- Powered descent initiation: 110:09:53 GET  
- Lurar landing: 110:21:57 GET  
- Start first extravehicular activity: 114:21:49 GET  
- End first extravehicular activity: 121:33:42 GET  
- Start second extravehicular activity: 137:55:06 GET 
- End second extravehicular activity: 145:32:02 GET  
- Start third extravehicular activity: 160:52:48 GET  
- End third extravehicular activity: 168:07:56 GET  
- Orbital trim maneuver: 178:54:02 GET  
- Plane change: 179:53:54 GET 
- Lunar ascent: 185:21:37 GET 
- Lunar module vernier adjustment maneuver: 185:32:12 GET  
- Terminal phase initiation: 186:15:58 GET  
- Docking: 187:37:15 GET  
- Lunar module jettison: 191:18:31 GET  
- Separation maneuver: 191:23:31 GET  
- Lunar module deorbit firing: 192:58:14 GET  
- Lunar module impact: 193:17:21 GET  
- Transearth injection: 234:02:09 GET  
- Start transearth extravehicular activity: 254:54:40 GET  
- End transearth extravehicular activity: 256:00:24 GET  
- Second midcourse correction: 298:38:01 GET  
- Command module/service module separation: 301:23:49 GET  
- Entry interface (400 000 feet): 301:38:38 GET  
- Begin blackout: 301:38:55 GET  
- End blackout: 301:42:15 GET  
- Drogue deployment: 301:46:18 GET  
- Landing: 301:51:59 GET  

Le scénario `scenarios\Apollo-17\AMSO\Apollo 17.scn` démarre à 1972-12-07 05:27:30 UTC = 41658.227431 MJD

Paramètres de navigation AMSO initialisés dans le scénario:  
- MJDLOI: Moment de la Lunar Orbit Insertion: 1972-12-10 19:47:21 UTC = 41661.824560 MJD
- MJDLDG: Moment de l'atterrissage sur la Lune: 1972-12-11 19:55:00 UTC = 41662.829861 MJD
- MJDSPL: Moment de l'amerissage au retour sur Terre: 1972-12-19 19:25:00 UTC = 41670.809039 MJD
- SPLLON: Longitude d'amerissage: -166.11
- SPLLAT: Latitude d'amerissage: -17.88

## Décollage
- 5mn avant le décollage (1972-12-07 05:28:00 UTC): J
- 10s avant le décollage (1972-12-07 05:32:50 UTC): K
Le décollage est effectué automatiquement piloté par l'Instrument Unit de la Saturn V. On devrait être en orbite à une altitude voisine de 173km d'après le plan de vol. En réalité le simulateur nous place à 166.7km (altitude pour toutes les missions à partir d'Apollo 15, 187.7km pour les précédentes).

## TLI
Activer IMFD (Interplanetary) à gauche et à droite.  SEL - Interplanetary

A Gauche:  
MNU - Course  
Tranfsfert Programs: Transfert Intercept - SET  
Target Object Required, Select the Target - TGT - 'Moon'  
Realtime -> Off-Axis  
MOD - Offset Disabled -> Velocity Frame (Vel. Frame)  
Rad = 8M

## Bibliographie
- [Mission Documents - Apollo 17 Flight Journal](https://apollojournals.org/afj/ap17fj/a17-documents.html)  
- [AMSO IMFD Tutorial v2 - Orbiter Forum](https://orbiter-forum.com/threads/amso-imfd-tutorial-v2.8748/#post-168870): Tutoriel d'utilisation d'IMFD pour AMSO.  
- [Apollo 11 avec AMSO - Pappy's Hangar](http://francophone.dansteph.com/?download=90)  
- [IMFD Manual - OrbiterWiki](https://www.orbiterwiki.org/wiki/IMFD_Manual): Manuel en ligne IMFD. NOTA: Le Manuel officiel se trouve aussi en local (`%_ORBITER_2016%\Doc\InterplanetaryMFD\Manual53.pdf`). 

