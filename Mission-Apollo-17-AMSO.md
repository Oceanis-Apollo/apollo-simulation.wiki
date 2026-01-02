## Sound Pack
Il existe un Sound Pack pour Apollo 17 dont on conseille l'installation. Il est disponible ici:
- [Apollo 17 AMSO Soundpack - Orbiter Forum](https://www.orbiter-forum.com/resources/apollo-17-amso-soundpack.319/)  
- [Apollo 17 AMSO Soundpack - Archives Oceanis Apollo](https://drive.google.com/file/d/1h5dNHKwKtc6j2DwCH8ooLzs8e0hpdINm/view?usp=sharing)  

Pour installer ce module il suffit de le déployer en racine de `%_ORBITER_2016%`.

## Problème IMFD ?
De multiples tests lors de la LOI, avec différentes configurations, et différents scénarios (y compris ceux fournis dans AMSO), montrent que l'entrée en orbite n'est pas faite correctement. Au lieu d'avoir un ApA de 315k, il est plutôt de 315M. Après de longues recherches la confirmation du problème est ici [AMSO for Orbiter 2016 released - Orbiter Forum](https://www.orbiter-forum.com/threads/amso-for-orbiter-2016-released.37600/post-561261).  
A première vue, il semble que le dV soit correct, mais c'est le BT qui est incorrect. Et l'intuition qui vient, c'est que la masse utilisée pour le calcul de la durée de poussée est erronée.  
En larguant préalablement le LEM le problème disparait. Donc on peut supposer que le poids du LEM est "oublié" par IMFD.  
En résumé: Il ne faut pas faire confiance à IMFD pour toutes les phases de vol où CSM et LEM sont ensemble. En ce qui concerne la TLI, ca semble fonctionner.

## Déroulement de la mission
Le lancement était programmé pour 1972-12-07 02:53:00 UTC. Une interruption du compte à rebours à 30s du décollage a provoqué une décalage du lancement. Apollo 17 part à 1972-12-07 05:33:00 UTC.
Les moments importants de la mission sont (NOTA: les orbites et temps de poussée sont ceux du plan de vol):

| GET | Evènement | Notes |  
| --- | --------- | ----- |  
| **000:00:00** | Décollage | Launch pad 39-A |   
| **000:11:53** | Earth orbit insertion | 167x167km | 
| **003:12:37** | Translunar injection | 346s |
| **003:42:29** | S-IVB/command and service module separation ||
| **003:56:45** | Translunar docking ||
| **004:45:00** | Spacecraft ejection ||
| **035:30:00** | First midcourse correction ||
| **081:32:40** | Scientific instrument module door jettison ||
| **086:14:23** | Lunar orbit insertion | 95x317km, 395.4s |
| **086:59:43** | S-IVB lunar impact ||
| **090:01:37** | Descent orbit insertion 1 | 28x109km, 22.9s, rev.3 |
| **107:47:56** | Lunar module undocking and separation | rev.12 |
| **109:17:29** | Circularization maneuver | 113x113km, 4s, rev.12 |
| **109:22:42** | Lunar module descent orbit insertion 2 | 13x111km, 26,9s, rev.13 |
| **110:09:53** | Powered descent initiation | rev.13 |
| **110:21:57** | Lurar landing | 20°09'55"N 30°45'57"E |
| **114:21:49** | Start first extravehicular activity ||
| **121:33:42** | End first extravehicular activity ||
| **137:55:06** | Start second extravehicular activity ||
| **145:32:02** | End second extravehicular activity ||
| **160:52:48** | Start third extravehicular activity ||
| **168:07:56** | End third extravehicular activity ||
| **178:54:02** | Orbital trim maneuver ||
| **179:53:54** | Plane change | 18.7s, rev.48 |
| **185:21:37** | Lunar ascent | 142,2s, rev.51 |
| **185:32:12** | Lunar module vernier adjustment maneuver ||
| **186:15:58** | Terminal phase initiation | rev.52 |
| **187:37:15** | Docking ||
| **191:18:31** | Lunar module jettison ||
| **191:23:31** | Separation maneuver ||
| **192:58:14** | Lunar module deorbit firing ||
| **193:17:21** | Lunar module impact ||
| **234:02:09** | Transearth injection | rev.75 |
| **254:54:40** | Start transearth extravehicular activity ||
| **256:00:24** | End transearth extravehicular activity ||
| **298:38:01** | Second midcourse correction ||
| **301:23:49** | Command module/service module separation ||
| **301:38:38** | Entry interface (400 000 feet) ||
| **301:38:55** | Begin blackout ||
| **301:42:15** | End blackout ||
| **301:46:18** | Drogue deployment ||
| **301:51:59** | Landing ||    

**NOTE IMPORTANTE** Les GET énnoncés ci dessus sont les GET réels. A cause du décalage de 2h40 subi au décollage, la correspondance en GET et les horaires UTC étaient erronées. En d'autres termes si on suivait le planning en GET tel qu'il était rédigé dans les documents de vol, le planning au sol était retardé de 2h40. Donc, le mission control a décidé qu'à 065:00:00 GET les horloges de bord soient avancées à 067:40:00. De cette manière le planning prévu était à nouveau synchronisé sur les horaires GET.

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
Le décollage est effectué automatiquement piloté par l'Instrument Unit de la Saturn V. On devrait être en orbite à une altitude voisine de 173km d'après le plan de vol. 170km en conditions historiques. En réalité le simulateur nous place à 166.7km (altitude pour toutes les missions à partir d'Apollo 15, 187.7km pour les précédentes).

## Translunar Injection (TLI)
C'est probablement la manoeuvre la plus complexe à programmer. Il faut ici déterminer la trajectoire que doit suivre le train spatial pour se mettre en route vers la Lune. Le 3eme étage de Saturn V (SIVb) va être rallumé pour effectuer la poussée adéquate qui va conduire Apollo au plus près de la Lune. Usuellement cette opération de calcul était conduite par le [RTCC (Real-Time Computer Complex)](http://www.de-la-terre-a-la-lune.com/apollo.php?page=technos_msc_rtcc) d'IBM à Huntsville. Le fameux ordinateur embarqué [AGS (Apollo Guidance Computer)](https://fr.wikipedia.org/wiki/Apollo_Guidance_Computer), était nourri de paramètres calculés par le RTCC et transmis par Mission Control aux astronautes. Donc en permanence l'AGS était informé de corrections nécessaires à effectuer, et appliquait les commandes adéquates au vaisseau en fonction de ces paramètres.  
Le calcul de la TLI consiste donc à déterminer le paramétrage de poussée calculé par le RTCC et ensuite programmé dans l'AGC.  

Pour info, le BT pour la TLI prévue pour Apollo 17 dans le plan de vol était de 5mn45,7s soit 345,7s, et la poussée a en fait duré 351s. C'est supérieur à ce que la simulation peut donner. On dispose en effet de 340s de carburant environ.

### Méthode IMFD
**NOTA BENE:** Compte tenu des incertitudes concernant IMFD lorsque CSM et LEM sont ensemble, on peut avoir des doutes sur la situation de la TLI où SIVb CSM et LEM sont ensemble. Mais la méthode ci dessous a été testée et a fonctionné. Cela dit le poids du LEM dans l'ensemble, ne doit pas influencer beaucoup dans une telle poussée.

Activer IMFD (Interplanetary) à gauche et à droite.  SEL - Interplanetary

A Gauche:  
- MNU - MOD: Global Configuration
- Mission Timer -> GET
- Landing Target -> Taurus Littrow
- MNU - Course  
- Tranfsfert Programs: Target Intercept - SET  
- Target Object Required, Select the Target - TGT - 'Moon'  
- Realtime -> Off-Axis  
- MOD - Operation modes:  Offset Disabled -> Velocity Frame (Vel. Frame)  
- ??? Rad = 8M
- MOD (pour voir la carte)

Sur l'IMFD de gauche on a donc initié IMFD en programme *Target Interception* à destination de la Lune. L'IMFD effectue donc par défaut un calcul allant de l'orbite actuelle visant le centre de la Lune. Le mode de poussée choisi est *Off-Axis* qui est un mode de calcul particulièrement approprié aux injections translunaires et aux missions Apollo en particulier. Il consiste à calculer un vecteur de poussée sur les trois dimensions tangentielle à la trajectoire du vaisseau, et en particulier de compenser un éventuel décalage dans le cas où les orbites de départ et d'arrivée ne sont pas parfaitement alignées. Ensuite l'offset a été activé. Cela permet, au lieu de viser le centre de la Lune, de s'en écarter d'un vecteur dont on fixe le paramètre en coordonnées sphériques (latitude, longutude, et rayon). On a fixé ici un rayon de 8M (8.10^6m = 8000km).

A Droite:   
- MNU - PG - '0'  
- MAP - TGT - 'Moon'  
- MOD (jusqu'à avoir l'écran *Map-config*)  
- Time Limit -> 600k  
- MOD (écran *Map*)  
- Désactiver Azo  
- Activer Dsp (All)    
- Activer Int  
- Activer Plan (Course-Plan)  
- REF - 'Moon'  
- CNT - 'r-moon'  

L'IMFD de droite est partagé avec celui de gauche; Cela signifie qu'ils travaillent tous deux sur le même calcul. Ce qu'on a programmé à droite c'est une vue *Map*, donc une carte. Le référentiel de cette carte est la Lune. Le paramètre time limit borne le calcul de trajectoire à 600 000s dans le futur (soit environ 7 jours), largement de quoi faire l'aller vers la Lune. On a centré la carte sur la Lune dont on voit la trajectoire, mais surtout la trajectoire calculée subissant l'influence lunaire.
A Gauche
- BV (on lit le Burn Time BT en secondes)

L'étage SIVb qui va effectuer la poussée dispose d'environ 340s de carburant. Il faut donc trouver une trajectoire bien en dessous de cette valeur de BT. NOTA: le temps de poussée (BT) est lié au dV qui représente la variation de vitesse que doit fournir la poussée. Donc faire diminuer BT revient à diminuer dV. C'est ce paramètre qu'on va surveiller.  
Pour ça on peut jouer sur TeJ (Time of Ejection), soit l'heure à laquelle est effectuée la poussée TLI. Un bon point de départ est de le fixer à **003:12:37 GET** pour respecter la situation historique.  
On peut aussi intervenir sur TIn (Time of Injection), qui est l'heure de la LOI (Lunar Orbit Insertion). Sa valeur historique est **086:14:23 GET**, on lui ajoute 3mn (millieu de la poussée d'environ 6mn) pour matérialiser que le périapsis doit se trouver au symétrique entre le début et la fin de poussée.  
On la difficulté consiste à jouer sur les paramètres d'Offset Lon, Lat et Rad, en surveillant l'évolution de TIn, PeA, et EqI **à droite**.

En résumé, les valeurs nominales sont:
- TeJ = 003:12:37 GET  
- TIn = 086:14:23 GET + 3mn = 086:17:23 GET
Tatonner avec les paramètres suivants
- Rad 8M régler pour PeA à droite entre 100k et 150k, 120k c'est bien.
- Lat régler pour EqI à droite le plus proche possible de 179°
- Lon pour que TIn soit le plus proche de 086:17:23

Et il faut faire en sorte d'être à moins de 340s de BT. Vérifier les paramètres à 30mn de la TLI au maximum.

A gauche:
- AB
On active ainsi l'autoburn, comme si l'AGC allait prendre le relais.

### Méthode LTMFD
Le problème de calcul à résoudre est le même, en revanche l'emploi du MFD est plus simple.  
On passe en programme TLI et on paramètre comme ceci:  
- Mod: Surface  
- FSt: TLI  
- TIg: Manual  
- Frm: Ecliptic  
- Tgt: Taurus Littrow (on peut utiliser + / - pour choisir dans une liste)  
- PeT: 086:17:23 GET  
- PeA: 96k (altitude historique)  
- TIg: 003:12:37 GET  
- EXE lance le calcul. Il ne faut pas l'effectuer trop tôt (10 à 15mn avant c'est très bien).  
- DV permet de visualiser les paramètres de correction de trajectoire.  
- EXE une fois le calcul effectué lance l'autoburn.  

A gauche, il est utile d'ouvrir un autre LTMFD en programme *Flight Monitor*. Cela permet de visualiser la trajectoire en cours, et ses paramètres.

## Séparation CSM
A 003:42:29 GET le CSM d'Apollo 17 s'est séparé de l'étage SIVb. On procéde à cette séparation en appuyant sur la touche J

Mais ensuite, il faut procéder à une manoeuvre de pilotage du CSM pour accoster au LEM. Les commandes sont:
- Zoom: W, X
- Bascule translation / rotation: /
- Translation (CTRL=réglage fin)
  - Avant: 6
  - Arrière: 9
  - Montée: 2
  - Descente: 8
  - Gauche: 1
  - Droite: 3
- Rotation (CTRL=réglage fin)
  - Tangage haut: 2
  - Tangage bas: 8
  - Roulis gauche: 4
  - Roulis droite: 6
  - Lacet gauche: 1
  - Lacet droite: 3
  - Arret: 5

Pour effectuer l'accostage de manière traditionnelle, il faut se mettre en vue cockpit virtuel (F1, F8). Et se placer au dessus du siège du commandant. Là il y a un réticule avec lequel on doit viser un repère en forme de T sur le LEM.

On peut éventuellement choisir la facilité et utiliser  le MDF Docking, dans lequel, lorsque la séparation CSM / Saturn est effective, il faut choisir TGT *AS-512_Stage3, dock 1*, et se baser sur les instruments.

## Ejection du Lanceur SVIb
Le CSM Apollo 17 docké au LEM sont restés accrochés à l'étage SIVb jusqu'à 004:45:00 GET. C'est donc à cet instant qu'on choisit de décrocher l'ensemble CSM + LEM de ce qu'il reste du lanceur. On conduit cette opération en appuyant sur J.

## Manoeuvre d'évasion du SIVb
AMSO produit seul, sans qu'il soit nécessaire d'agir, la manoeuvre d'évasion de l'étage SIVb qui doit s'écraser à la surface de la Lune. On peut guetter la courte poussée qui a lieu quelques minutes après la séparation. Une rotation a lieu 8mn après la séparation, puis 1mn après c'est la poussée.

On peut faire l'exercice de configurer IMFD dans le vaisseau AS-512_Stage3 pour observer sa trajectoire. On constate qu'il doit percuter la Lune

## Midcourse Correction (MCC)
**ATTENTION:** Vérifier que les moteurs RCS sont bien en mode rotation.  

Le planning des MCC pour Apollo 17, dans le plan de vol, était le suivant:
| MCC | GET |
|-----|-----|
| MCC 1| 008:45:00 |
| MCC 2| 035:30:00 |
| MCC 3| 066:55:00 |
| MCC 4| 083:55:00 |

A 035:30:00 GET, Apollo 17 a procédé à une seule midcourse correction (la MCC 2), et une poussée de 1,6s. Cela consiste, en fonction de la position effective d'Apollo, de recalculer la trajectoire, en afinant les paramètres. En effectuant une brève poussée de correction le vaisseau affine ainsi son approche.

On suggère de ne pas respecter la situation historique, mais plutôt de procéder à toutes les MCC du programme. Si en revanche le BT indique 0s, cela signifie que la poussée en question n'est pas nécessaire.

### Méthode IMFD
La procédure est identique à celle employée pour la TLI, à une seule différence, le mode n'est plus *off-axis*, on doit utiliser *realtime*. Tout le reste est effectué de la même manière.

Solution trouvée pour les scénarios livrés: 
- Lon -8.50°  
- Lat 0.00°  
- Rad 12.41M  
- TIn 86:17:49  
- PeA 121.6k  
- EqI 174.50  
- BT 12.68s (pas terrible! Usuellement une MCC dure moins d'une seconde)  
Pour améliorer les temps de burn peut_être aurait fallu réussir une meilleure TLI, ou faire la MCC 1.

### Méthode LTMFD
On est encore en programme TLI et on paramètre comme ceci:  
- Mod: Surface
- FSt: TLCC
- TIg: Manual
- Frm: Ecliptic
- Tgt: Taurus Littrow (on peut utiliser + / - pour choisir dans une liste)
- PeT: 086:17:23 GET
- PeA: 96k (altitude historique)
- TIg: Dépend du moment de la MCC

## Jettison SIM bay Pannel
A 081:32:40 GET, Apollo 17 a procédé à l'éjection du panneau de la SIM bay. La [SIM (Scientific Instrument Module) bay](http://www.de-la-terre-a-la-lune.com/apollo.php?page=technos_cm_sim_bay) est un compartiment du CSM, et plus précisément du Service Module, qui contient des instruments scientifiques, deux caméras et un micro satellite.  
Pour procéder à cette éjection utiliser la touche K pour faire apparaitre le menu *Jettison SIM bay pannel*. Eventuellement on peut changer l'entrée de menu avec les touches GAUCHE et DROITE (< >). Puis la touche HAUT (^) valide le menu, et produit l'éjection.  
NOTA: Les actions ultérieures *Deploy Magnetometers* et *Deploy Subsatellite* ne sont pas à accomplir, car ces équipements qui étaient présents sur Apollo 15 et 16, étaient absents sur Apollo 17. (cf. [Apollo 17 Press-kit page 56 et suivantes](https://www.nasa.gov/wp-content/uploads/static/apollo50th/pdf/A17_PressKit.pdf) - [archive](https://drive.proton.me/urls/HHC5FAA3RW#SEy4xa5rhfps)).    

## Lunar Orbit Insertion (LOI)  
IMFD montre des défaillances pour cette étape. On ne peut pas l'utiliser.  

Alors on utilise cette fois LunarTransferMFD. On choisit le programme *LOI*, mode *Advanced*, ApA 315k, PeA 120k. EXE pour lancer le calcul. DV pour visualiser les corrections. Et EXE pour lancer l'AutoBurn.  
ATTENTION: Il faut ne faut pas effectuer le calcul trop tôt. C'est bien de procéder environ 10-15mn (max 30mn) avant le burn.  

La LOI historique a eu lieu à 086:14:23 GET. Mais avec LTMFD on ne peut pas régler ce paramètre. On choisit le programme *LOI*.  
- Mod: Advanced  
- Att: Star Fixed    
- Frm: Ecliptic (?)    
- APA: 315k  
- PeA: 96k  
- TrA: 0.0 (?)  

A droite on peut activer le LTMFD programme *Flight Monitor* pour visualiser le résultat de LOI.

Le burn doit arriver environ 150s avant le passage au Periaxis de la trajectoire actuelle (celle avant la LOI). Or le temps qui nous sépare de se passage au Periaxis est donné en secondes par le paramètre PeT. Donc en fonction de l'avance qu'on veut pour le calcul on le fait quand PeT vaut:  
- 30mn d'avance: PeT=1800s (on ne tient pas compte des 150s de décalage)
- 15mn d'avance: PeT=1050s
- 10mn d'avance: PeT=750s

## S-IVB lunar impact
Historiquement, l'étage SIVb d'Apollo 17 a percuté la Lune à 086:59:43 GET. Cependant, la trajectoire appliquée automatiquement à cet étage par AMSO juste après l'extraction du LEM, ne respecte pas cet horaire. Cependant, il est possible de suivre la trajectoire de la SIVb. Pour cela on change de vaisseau et on ouvre LTMFD, programme *Flight Monitor*. On peut alors visualiser la trajectoire de ce composant de la Saturn V et voir à quel moment elle va percuter la Lune. On peut lire "Impact" et IpT est le moment prévu de l'impact donné en secondes et en GET. On peut donc noter ce GET pour revenir à la SIVb si on veut assiter à l'impact.

## Descent orbit insertion (DOI 1)
Cette fois ci on laisse tomber les MFD et on utilise un des programmes de l'AFC du CSM.  

Vers 089:30:00 GET on engage le programme P17 en appuyant sur K, puis en choisissant *Engage DOI*. HAUT pour activer. Le progamme affiche un compte à rebours pour le next burn.

## Alignement du plan
Vers 104:48:00 GET (3h00 avant le départ du LEM). Appuyer sur K pour obtenir le programme *Check Orbit>base alignment*. Ce programme indique à quelle distance notre orbite passe du point prévu d'atterrissage. En précisant que le max admissible est 20km.  

Si on dépasse les 20km:  
Appuyer sur K pour obtenir le programme P18 *Engage Orbit>base alignment*. Ce programme programme une poussée pour aligner notre orbite sur la cible d'atterrissage.

## Séparation LEM CSM
A partir de maintenant, pour passer du CSM au LEM c'est la touche , (virgule). En fait c'est M sur un clavier QWERTY.

D'abord il faut entrer dans le LEM (,).  
Ensuite on le met en route: J.  
IMPORTANT: On reste dans le LEM pour commander le décrochage.  
Historiquement effectuée à 107:47:56 GET. Il faut appuyer sur CTRL+D.  


## Manoeuvre de circularisation du CSM
On retourne dans le CSM.  
A 108:45:00 GET, soit environ 30mn avant l'heure de la manoeuvre de circularisation prévue à 109:17:29 GET. On appui sur K en on enclanche le programme p19 *Engage parking orbit circularization*.

## LEM Descent orbit insertion (DOI 2)
On retourne dans le LM si c'est pas déjà fait: , .
Comme cette manoeuvre se déroule peu de temps (5mn) après la manoeuvre de circularisation du CSM. Dès que le programme précédent du CSM a été engagé, on retourne dans le LEM. Et on engage le programme p17 *DOI*.

## Power Descent Insertion (PDI)
Dés lors que la manoeuvre précédente, DOI 2, est terminée on commence la dernière manoeuvre, qui consiste à freiner et aller atterrir.  
On est dans le LEM, K nous donne une série de programmes:
- Time to PDI: Temps avant le début de la manoeuvre.   
- Check PDI Condidtions: GO / NO GO.  
- Engage PDI: Si PDI condition sont GO on peut engager le programme P63.  
- Engage DOI: Non approprié.  
- Engage Orbit>base alignment: Si PDI conditions no go il faut réaligner.  
- Engage parking orbit circularization: Manoeuvre de secours.  

Lorsqu'on arrive dans la phase finale, un point vert au sol matérialise le point où le LM va atterrir. On peut déplacer ce point avec les flêches, ceci afin d'éviter d'atterrir dans un cratère.

## EVA 1
Le premier EVA a historiquement eu lieu de 114:21:49 GET à 121:33:42 GET. Les opérations à conduire lors de cet EVA sont:

Pour démarrer l'EVA, tout d'abord on vérifie qu'on est bien dans le LEM (passage LEM CSM touche ,). Puis la touche K provoque la sortie du CDR (bandes rouges sur les bras les jambes et le casque) à l'extérieur. A partir de cet instant on bascule d'un astronaute à l'autre avec la touche ,.  
Donc pour faire sortir le LMP, on fait , puis K.

Si on s'oriente sur le LEM en le regardant par au dessus. Et on considère le pied où de trouve l'échelle comme étant à 12h. Les autres pieds du LEM se trouvent à 3h, 6h, et 9h.  
Le LRV se trouve entre les pieds 9h et 12h.  
Le MESA se trouve entre les pieds 12h et 3h.  

Pour déployer le LRV il faut se placer à proximité du LEM et appuyer sur K.  

Pour sortir le matériel du MESA il faut se mettre à proximité du LEM et appuyer su J.  
La simulation donne accès successivement aux dispositifs suivants:
- Le drapeau.  
- L'expérimentation de mesure du vent solaire (d'après la documentation AMSO), mais absent sur Apollo 17. On va dire qu'il s'agit du Lunar Atmospheric Composition Experiment (LACE).  
- Magnétomètre de la surface lunaire (d'après la documentation AMSO), mais absent sur Apollo 17. On considère que c'est l'expérience Heat Flow Experiment (HFE)  
- Le téléscope UV. On va en faire l'expérience Lunar Surface Gravimeter (LSG).  
- La station ALSEP, i;e. le poste central et le Générateur thermoélectrique à radioisotope (RTG).  
- Le sismomètre passif (LSPEP) qui lui était bien présent sur Apollo 17.  
- La foreuse.  

NOTE: On ne déploie donc pas l'expérience SEP dans notre simulation.

Les plans de disposition des éléments sont disponibles dans le [Press Kit Apollo 17](https://apollojournals.org/afj/ap17fj/pdf/a17_press-kit.pdf), pages: 32k pour les activités à proximité du LEM, 37b pour le déploiement ALSEP.

Si on veut rejouer la mission au plus près, il faut essayer de tenir le planning prévisionnel suivant:  
- 114:20:00 GET Dépressurisation, début d'EVA 1.  
- 114:35:00 GET Sortie du CDR.  
- 114:38:00 GET Sortie du LMP.  
- 114:41:00 GET CDR et LMP déploient le LRV.  
- 115:00:00 GET CDR teste le LRV et se gare à proximité du LM à 2h00 (cf. carte).  
- 115:05:00 GET LMP A côté de MESA.  
- 115:33:00 GET LMP plante le drapeau.  
- 115:47:00 GET CDR et LMP dépacent tout le matériel, sauf la foreuse à 12h du LM à 100m environ.  
- 117:59:00 GET Déploiement ALSEP terminé.  
- 118:26:00 GET CDR et LMP embarquent sur le LRV destination station 1.  
- 119:07:00 GET Arrivée Station 1 (camera target pré réglée à cette position).  
- 119:53:00 GET Départ de la station 1, retour vers le LM.  
- 120:40:00 GET Arrivée à proximité du LM.  
- 121:04:00 GET LMP rentre dans le LM.  
- 121:16:00 GET CDR rentre dans le LM.  
- 121:20:00 GET Repressurisation fin EVA 1.

## EVA 2
L'EVA 2 s'est historiquement déroulé de 137:55:06 GET à 145:32:02 GET.  
La planning prévisionnel était:  
- 137:55:00 GET Dépressurisation, début d'EVA 2.  
- 138:11:00 GET Sortie du CDR.  
- 138:14:00 GET Sortie du LMP.  
- 138:35:00 GET LMP marche jusqu'au SEP pour l'activer.  
- 138:47:00 GET Départ LRV en direction de la Station 2.  
- 139:53:00 GET Arrivée à la Station 2.  
- 141:44:00 GET Départ LRV en direction de la Station 3.  
- 141:13:00 GET Arrivée à la Station 3.  
- 141:58:00 GET Départ LRV en direction de la Station 4.  
- 142:17:00 GET Arrivée à la Station 4.  
- 142:58:00 GET Départ LRV en direction de la Station 5.  
- 143:31:00 GET Arrivée à la Station 5.  
- 143:01:00 GET Départ LRV en direction du LM.  
- 143:11:00 GET Arrivée à proximité du LM.  
- 144:42:00 GET LMP rentre dans le LM.  
- 144:51:00 GET CDR rentre dans le LM.  
- 144:55:00 GET Repressurisation fin EVA 2.  

## EVA 3
L'EVA 2 s'est historiquement déroulé de 160:52:48 GET à 168:07:56 GET.  
- 160:50:00 GET Dépressurisation, début d'EVA 2.  
- 161:05:00 GET Sortie du CDR.  
- 161:09:00 GET Sortie du LMP.  
- 161:25:00 GET LMP marche jusqu'au SEP pour l'activer.
- 161:35:00 GET CDR en LRV jusqu'au SEP pour embarquer LMP, départ vers Station 6.
- 162:02:00 GET Arrivée à la Station 6.  
- 163:49:00 GET Départ LRV en direction de la Station 7.  
- 164:00:00 GET Arrivée à la Station 7.  
- 164:47:00 GET Départ LRV en direction de la Station 8.  
- 165:00:00 GET Arrivée à la Station 8.  
- 165:47:00 GET Départ LRV en direction de la Station 9.  
- 166:03:00 GET Arrivée à la Station 9.  
- 166:33:00 GET Départ LRV en direction de la Station 10.  
- 166:57:00 GET Arrivée à la Station 10.  
- 167:33:00 GET Départ LRV en direction du LM.  
- 168:09:00 GET LMP marche jusqu'au SEP pour récupérer la sonde à neutrons.
- 168:31:00 GET CDR gare le LRV à distance du LM.  
- 168:42:00 GET LMP rentre dans le LM.  
- 168:48:00 GET CDR rentre dans le LM.  
- 168:50:00 GET Repressurisation fin EVA 2.  

## CSM Plane Change
A 179:53:54 GET, historiquement, le CSM avait ajusté son plan d'orbite pour passer au dessus de la base de Taurus Littrow. Une heure avant cet horaire, on passe dans le CSM et on procède à la manoeuvre d'alignement.  
K Check orbit>base alignment  

## Décollage LM  
Effectué historiquement à 185:21:37 GET.  
Trois heures avant l'horaire historique de décollage (environ 182:00:00 GET) On passe dans le LM  
J  
K  
time to ASCENT  
Check ASCENT conditions  
Engage ASCENT countdown  
P ?> RUN  
Pendant la montée TRL+L sur les deux vaisseaux pour allumer les lumières de position.  
P34> RUN  

Pour le retour des astronautes dans le CSM, se placer dans le LM: J désactive le LM.

## Ejection du LM  
L'éjection du LM Apollo 17 a eu lieu à 191:18:31 GET.  
J 2 fois (question: Definitive UNDOCK?)  
Quelques instants plus tard le LM allume son moteur principal et freine pour aller s'écraser sur la Lune.  


## Trans Earth Injection (TEI)
Le trajet retour, est produit pas une trajectoire produite pas une poussée dite Trans Earth Injection (TEI). La procédure est simlaire à la TLI de l'aller. Mais cette fois çi, quitter la faible gravité de la Lune, et retrouver celle plus importante de la Terre, nécessite moins d'énergie.  
La TEI a eu lieu historiquement à 234:02:09 GET  

### Méthode LTMFD
Pour effectuer le calcul de poussée, on utilise LTMFD.  
- Programme: TEI  
- Mod: Reentry
- Fst: TEI  
- TIg: Auto  
- Frm: Ecliptic  
- ReA: 6° (angle de rentrée dans l'atmosphère)  
- ReT: 301:38:38
En tatonnant avec TIg autour de 234:00:00 et Hed. On cherche une solution dont le BT est minimal est inférieur à 180s (dVt minimal inférieur à 1000).

## Mid Course Corrections
Le planning des MCC était le suivant:  
| MCC | GET |
| --- | --- |
| MCC 5 | 253:40:00 |
| MCC 6 | 282:18:00 |
| MCC 7 | 301:18:00 |

Pour les MCC on garde ReT, Hed, ReA, on fixe TIg à l'horaire de la MCC, FSt: TECC.

## Séparation du CM et du SM
Le module de service (SM), devenu inutile est séparé du module de commande (CM), historiquement à 301:23:49 GET, soit environ 5mn après la dernière correction.  
Avant la manoeuvre on profite du carburant restant dans le SM. On se place en retrograde: $.  
Pour séparer on appuie sur J.  
Le module de service se place automatiquement sur une trajectoire de dégagement.  

## Rentrée atmosphérique
Elle doit survenir aux alentours de 301:38:38 GET puisque c'est ce qu'on a réglé comme trajectoire.  
On se place bien en retrograde avant l'entrée dans l'atmosphère (vers 200km d'altitude). Et on laisse tomber.  
Les MFD interessants sont Surface, Orbit, et Map. Surface donne en particulier deux paramètres à suivre: altitude et DNP (pression dynamique) qui ne doit pas dépasser 250kPa, sinon le module de commande est détruit.  

## Bibliographie
- [Apollo 17 - Space Facts](https://www.spacefacts.de/mission/english/apollo-17.htm)  
- [Mission Documents - Apollo 17 Flight Journal](https://apollojournals.org/afj/ap17fj/a17-documents.html)  
- [AMSO IMFD Tutorial v2 - Orbiter Forum](https://orbiter-forum.com/threads/amso-imfd-tutorial-v2.8748/#post-168870) - [archive](https://drive.proton.me/urls/6ZC652BA00#rwcyNdjOloAR): Tutoriel d'utilisation d'IMFD pour AMSO.  
- [Apollo 11 avec AMSO - Pappy's Hangar](http://francophone.dansteph.com/?download=90) - [archive](https://drive.proton.me/urls/RWNTZKV2M4#GIqXx0t0Z9zi): Tutoriel AMSO prenant Apollo 11 comme exemple didactique.  
- [IMFD Manual - OrbiterWiki](https://www.orbiterwiki.org/wiki/IMFD_Manual): Manuel en ligne IMFD. NOTA: Le Manuel officiel se trouve aussi en local (`%_ORBITER_2016%\Doc\InterplanetaryMFD\Manual53.pdf`).  
- [Apollo - IBM](https://www.apollopresskits.com/hubfs/Apollo%20Press%20Kits/IBM.pdf): Comment IBM Huntsville calculait en temps réel les trajectoires Apollo.  
- [LA SIM BAY - De la Terre à la Lune](http://www.de-la-terre-a-la-lune.com/apollo.php?page=technos_cm_sim_bay)  
- [On the Moon with Apollo 17 - NASA](https://www.nasa.gov/wp-content/uploads/static/history/alsj/a17/EP-101-OCR.pdf) - [archive](https://drive.proton.me/urls/MHKD0K9XP0#FfApRzqljoBf): Ce document a été rédigé par le directeur des missions scientifiques de la NASA en octobre 1972. Il détaille l'ensemble des expériences conduites lors de la mission Apollo 17. C'est un programme détaillé des expériences conduites lors de la mission.  
- [Science in Orbit During Apollo - National Air and Space Museum](https://airandspace.si.edu/stories/editorial/science-orbit-during-apollo)  
- [Coordinates and Maps of the Apollo 17 Landing Site](https://agupubs.onlinelibrary.wiley.com/doi/epdf/10.1029/2018EA000408) - [archive](https://drive.proton.me/urls/7FVAR1EFGR#ztM7KOYikjtP)
