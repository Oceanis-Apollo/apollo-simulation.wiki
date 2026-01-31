## Sound Pack
Il existe un Sound Pack pour Apollo 8 dont on conseille l'installation. Il est disponible ici:  

- [Apollo 8 Soundpack (AMSO) - Orbiter Forum](https://www.orbiter-forum.com/resources/apollo-8-soundpack-amso.2913/)  
- [Apollo 8 Soundpack (AMSO) - Archives Oceanis Apollo](https://drive.google.com/file/d/1RtP3Uy3WOtsllj-jtUyvDclYkClnhxP5/view?usp=sharing)  

Pour installer ce module il suffit de le déployer en racine de %_ORBITER_2016%.

## Scénarios
Un certain nombre de scénarios sont disponibles depuis le launcher. Ils se trouvent dans `apollo-simulation\Apollo-08\AMSO`:  
- **Apollo-08_Launch**: 5mn30s avant le décollage.  
- **Apollo-08_GET-000-58-09**: GET 000:58:09, en orbite terrestre après le lancement.  
- **Apollo-08_GET-002-59-00**: GET 002:59:00, en orbite terrestre juste avant la TLI.  
- **Apollo-08_GET-003-31-08**: GET 003:31:08, après la séparation CSM / SIVb.  
- **Apollo-08_GET-011-02-22**: GET 011:02:22, juste après la MCC 1.  
- **Apollo-08_GET-061-27-13**: GET 061:27:13, après la MCC 2.  
- **Apollo-08_GET-069-08-02**: GET 069:08:02, juste avant la LOI 1.  
- **Apollo-08_GET-073-31-19**: GET 073:31:19, juste avant la LOI 2.  
- **Apollo-08_GET-089-32-59**: GET 089:32:59, après la TEI, au départ de la Lune.  
- **Apollo-08_GET-104-00-40**: GET 104:00:40, après la MCC 3, en approche terrestre.  

## Déroulement de la mission
Le lancement était programmé pour 1968-12-21 07:51:00 EST = 1968-12-21 12:51:00 UTC.  
Les moments importants de la mission sont:

| GET | Evènement | Notes |
| -- | -- | -- |
| 000:00:00 | Décollage | Launch pad 39-A |
| 000:11:34 | Insertion into earth parking orbit | 181.5x190.8km |
| 002:50:37 | Translunar injection ignition | 318s |
| 003:20:59 | S-IVB/Command Module separation |  |
| 011:00:00 | Midcourse correction 1 | 2,4s |
| 060:59:56 | Midcourse correction 2 | 11,8s |
| 069:08:20 | Lunar orbit insertion 1 | 111x315km, 12.29°, 246,9s |
| 073:35:07 | Lunar orbit insertion 2 | 111x111km, 12,29°, 9,6s |
| 089:19:17 | Transearth injection ignition | 203,7s |
| 103:59:54 | Midcourse correction 3 | 13,7s |
| 146:28:48 | CM/SM separation |  |
| 146:46:13 | Entry interface | 122km, -6.5° |
| 147:00:42 | Landing | 08°07.5’N, 165°01.2’W |

## Conversions carburant temps
### Pour le 3eme étage (SIVb)
Le carburant de la SIVb donne un temps de poussée de 4.7s/k de carburant.  
A l'arrivée en orbite, il reste usuellement environ 75.4k dans l'étage SIVb, soit une capacité de 337s de poussée.
  
## Pour le Module de Service (SM)  
Le carburant du module de service donne un temps de poussée de 31.3s/k de carburant.  
Le SM contenant initialement 18.4k de carburant peut pousser pendant un total de 579s.    

## Décollage
- 5mn avant le décollage (1968-12-21 12:46:00 UTC): J
- 10s avant le décollage (1968-12-21 12:50:50 UTC): K Le décollage est effectué automatiquement piloté par l'Instrument Unit de la Saturn V. On devrait être sur une orbite d'environ 181x190km d'après le plan de vol. En fait le simulateur nous place sur une orbite circulaire de 187km.

## Translunar Injection (TLI)
Le 3eme étage de Saturn V (SIVb) va être rallumé pour effectuer la poussée adéquate qui va conduire Apollo 8 au plus près de la Lune. Usuellement cette opération de calcul était conduite par le [RTCC (Real-Time Computer Complex)](http://www.de-la-terre-a-la-lune.com/apollo.php?page=technos_msc_rtcc) d'IBM à Huntsville. Le fameux ordinateur embarqué [AGS (Apollo Guidance Computer)](https://fr.wikipedia.org/wiki/Apollo_Guidance_Computer), était nourri de paramètres calculés par le RTCC et transmis par Mission Control aux astronautes. Donc en permanence l'AGS était informé de corrections nécessaires à effectuer, et appliquait les commandes adéquates au vaisseau en fonction de ces paramètres.
Le calcul de la TLI consiste donc à déterminer le paramétrage de poussée calculé par le RTCC et ensuite programmé dans l'AGC.

La TLI d'Apollo 8 a eu lieu à 002:50:37 GET.  

### Méthode LTMFD
- Mod: Heading
- FSt: TLI
- TIg: Manual
- Frm: Ecliptic
- PeT: 069:10:20 GET = horaire de LOI 1 (069:08:20 GET) + 2mn (car on symétrise les 4mn de poussée LOI 1 autour du perigée)
- PeA: 111k
- Heading: 270.0° A ce stade on ne se soucie pas de l'inclinaison orbitale à l'arrivé.
- TIg: 002:50:37 GET

EXE lance le calcul. Il ne faut pas l'effectuer trop tôt (30mn avant c'est très bien).
Si on doit modifier des paramètres pour obtenir une solution, il vaut mieux modifier les paramètres de départ (TIg) que ceux d'arrivée.

DV permet de visualiser les paramètres de correction de trajectoire, et le Burn Time (BT).  
**RAPPEL** Le carburant de la SIVb donne un temps de poussée de 4.7s/k de carburant. Il faut que le BT ne produise pas une consommation supérieure au carburant restant (BT/4.7). Sinon il faut changer les paramètres.  
EXE dans l'affichage DV lance l'autoburn.  

A gauche, il est utile d'ouvrir un autre LTMFD en programme Flight Monitor. Cela permet de visualiser la trajectoire en cours, et ses paramètres.

## Séparation CSM
A 003:20:59 GET Apollo 8 a séparé le CSM de l'étage SIVb. On procède à cette opération en appuyant sur J.  

8mn après la séparation l'étage SIVb pivote automatiquement pour prendre une trajectoire d'évitement du CSM.  
1mn plus tard, soit 9mn après la séparation, l'étage SIVb allume ses moteurs et gagne une orbite qui échappe à l'attraction terrestre. L'étage va orbiter indéfiniment autour du Soleil.

Historiquement les deux manoeuvres automatiques d'évasion de l'étage SIVb ont eu lieu à 003:40:01 GET et 004:45:01 GET. Donc, sur ce point, la simulation ne respecte pas les horaires historiques. On peut ajouter que le carburant restant dans la SIVb a été éjecté à 005:07:56. Cet étage est toujours dans l'espace actuellement (cf. [Saturn S-IVB-503N - Heavens Above](https://www.heavens-above.com/SatInfo.aspx?satid=3627&lat=0&lng=0&loc=Unspecified&alt=0&tz=UCT)).

## Barbecue Roll
Les différences de températures produites à la surface du CSM, selon qu'il est éclairé ou à l'ombre sont considérables. Et ces différences peuvent avoir des conséquences catastrophiques sur la structure, qui se dilate lorsqu'elle est chauffée, et se rétracte lorsqu'elle est froide. Pour compenser ce problème, on fait pivoter doucement le CSM sur son axe de roulis, de sorte qu'il ne présente pas toujours la même face à la lumière du Soleil. Pour cela on applique une courte poussée de roulis (RCS en mode rotation / , puis touche 6 ou 4). Cette rotation qui réchauffe tous les côtés du CSM comme un roti sur une broche a donc été surnommé "barbecue roll".  
[What is BBQ-roll? - John Rocco - Youtube](https://youtu.be/p1-tONlHrLk?si=F5PSUOoM74cdlCDA)  

## Midcourse Correction (MCC)
ATTENTION: Vérifier que les moteurs RCS sont bien en mode rotation.

Le planning des MCC pour Apollo 8, dans le plan de vol, était le suivant:

| MCC | GET |
| -- | -- |
| MCC 1 | 011:00:00 |
| MCC 2 | 061:08:51 |

### Méthode LTMFD
Pour effectuer la manoeuvre on conserve l'ensemble des paramètres de TLI. Mais on change en revanche FSt qui devient TLCC (Trans Lunar Course Correction), et TIg qu'on règle sur l'horaire de la correction.
- Mod: Heading
- FSt: TLCC
- TIg: Manual
- Frm: Ecliptic
- PeT: 069:10:20 GET
- PeA: 111k
- Heading: Lors de la MCC1 on reste sur 270°, lors de la MCC 2 on peut opter soit pour 270+12.3=282.3°, soit pour 270-12.3=257.7°.
- TIg: horaire de MCC

## Lunar Orbit Insertion 1 (LOI 1)
La LOI 1 d'Apollo 8 a eu lieu à 069:08:20 GET. 

### Méthode LTMFD
LTMFD ne permet pas de régler directement le moment de la poussée. On attend d'être à environ 2h00 du burn historique pour régler les paramètres, et obtenir un horaire de la poussée. On relance un calcul 30mn avant, et on active l'auto burn.  
- Mod: Advanced
- Att: Star Fixed (correspond à la méthode d'orientation utilisée par Apollo)
- Frm: Moon Equ
- APA: 315k
- PeA: 111k
- TrA: -20.0° (valeur recommandée pour Apollo)

C'est la première fois qu'on fait une consommation importante du carburant CSM. Mais on ne peut pas contrôler vraiment cette consommation. En revanche, on peut déterminer la quantité de carburant qu'il nous faut conserver pour terminer la mission, en se basant sur les burn time historiques.  
Il faut effectuer:  
- LOI 2 10s.  
- TEI 203s.  
- MCC 3 14s.  
- TOTAL: 227s, soit 227/31.3 = 7.25k  

On regarde le BT calculé par LTMFD. Si la quantité de carburant restant avant la LOI est inférieure à 7.25k + BT / 31.3k, c'est NO GO pour la LOI 1.  
Si la quantité de carburant restant après cette phase est proche ou inférieure à 7.25k c'est NO GO pour le reste de la mission.  

## Lunar Orbit Insertion 2 (LOI 2)
La LOI 2 d'Apollo 8 a eu lieu à 073:35:07 GET. C'est à dire environ 4h30mn après la première LOI, soit encore environ 2 orbites après LOI 1. Donc, on attend de repasser au périaxis une première fois. Puis, à mi chemin entre périaxis et apoaxis, on peut lancer le calcul de LOI 2. A environ 30mn du TIg on redemande le calcul, puis on passe en auto burn.

### Méthode LTMFD
- Mod: Advanced
- Att: Star Fixed
- Frm: Moon Equ
- APA: En théorie 111k, mais en réalité on ne peut pa descendre en dessous du PeA actuel que l'on doit donc contrôler.
- PeA: Idem évidemment.
- TrA: -20.0°

Le bilan énergétique est le suivant. Apreès la LOI 2, il reste à accomplir les manoeuvres:  
- TEI 203s.  
- MCC 3 14s.  
- TOTAL: 217s, soit 217/31.3 = 6.93k
  
On regarde le BT calculé par LTMFD. Si la quantité de carburant restant avant la LOI est inférieure à 6.93k + BT / 31.3k, c'est NO GO pour la LOI 2.  
Si la quantité de carburant restant après cette phase est proche ou inférieure à 6.93k c'est NO GO pour le reste de la mission.  


## Trans Earth Injection (TEI)
La poussée de retour vers la Terre, Trans Earth Injection (TEI), est analogue à la TLI, mais demande moins d'énergie. Pour Apollo 8, elle a eu lieu à 089:19:17 GET, soit après environ 10 orbites autour de la Lune (2 avant LOI 2, 8 après). Les 8 orbites après LOI 2, représentent un peu moins de 16h00. Donc le départ a bien lieu peu après 089:00:00 GET.  
A environ 2h00 du départ on paramètre la TEI (vers 087:00:00 GET), on prépare les paramètres de TEI.

### Méthode LTMFD
- Programme: TEI
- Mod: Reentry
- Fst: TEI
- TIg: Manual
- Frm: Ecliptic
- ReT: 146:46:13
- Hed: 45°
- ReA: 6.5° (angle de rentrée dans l'atmosphère)
- TIg: 089:19:17

Les coordonnées d'atterrissage du CM d'Apollo 8 ont été: 08°07.5’N, 165°01.2’W = 08,125°N, 165.02°W. A partir des paramètres initiaux ci dessus, on modifie légèrement TIg et Hed pour trouver la solution la moins couteuse en énergie (dVt ou BT minimal).  
Il est important de savoir que 1k de carburant correspond à peu près à 31s de poussée. On peut donc calculer le BT maximal, en gardant un peu de marge.  
Tant que le BT reste inférieur à notre capacité, on peut tenter de coller aux horaires les plus proches possibles de l'historique. En revanche, il ne faut pas espérer atterrir aux même coordonnées qu'historiquement, cependant il ne faut pas atterrir trop à l'Ouest où il fera nuit.  

## Mid Course Correction (MCC)
Au retour d'Apollo 8, une seule Mid Course Correction est prévue (MCC3) à 103:59:54 GET.

## Méthode LTMFD
On conserve l'ensemble du paramétrage TEI. Sauf que FSt devient TECC, et TIg devient 103:59:54.
- Programme: TEI
- Mod: Reentry
- FSt: TECC
- TIg: Manual
- Frm: Ecliptic
- ReT: 146:46:13
- Hed: idem
- ReA: 6.5°
- TIg: 103:59:54

## Séparation du CM et du SM  
Le module de service (SM), devenu inutile est séparé du module de commande (CM), historiquement à 146:28:48 GET, pour Apollo 8.  
Avant la manoeuvre on profite du carburant restant dans le SM. On se place en retrograde: $.  
Pour séparer on appuie sur J.  
Le module de service se place automatiquement sur une trajectoire de dégagement. Il va tomber dans l'atmosphère et se désintégrer.  

## Bibliographie
- [Apollo 8 - Wikipedia](https://fr.wikipedia.org/wiki/Apollo_8)  
- [The Apollo 8 Flight Journal - Apollo Flight Journal](https://www.nasa.gov/wp-content/uploads/static/history/afj/ap08fj/index.html)  
- [Apollo 8 Press Kit - Apollo Flight Journal](https://www.nasa.gov/wp-content/uploads/static/history/afj/ap08fj/pdf/a08-presskit.pdf) - [Archive](https://drive.proton.me/urls/N4CVFA9TPR#wyY5q7eCVU90)
- [Apollo 8 Mission Operations Report (AS-503) Post Launch Information](https://www.nasa.gov/wp-content/uploads/static/history/afj/ap08fj/pdf/a08-postlaunch-rep.pdf) - [Archive](https://drive.proton.me/urls/YAZ26K189W#ksbdToqAMtpd)  
