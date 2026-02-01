Dans cette mission on étudie comment son gérées les situations de catastrophe.  

Le document [APOLLO EXPERIENCE REPORT - ABORT PLANNING - NASA](https://drive.proton.me/urls/XEV40VJDRW#NPzxO38JFcM0) (NASA 1972) décrit les procédures de détection automatique de pannes, mais aussi les procédures de sauvegarde qui doivent être engagées. Ce document identifie différentes phases pour lesquelles il a fallu concevoir des procédures d'urgence. Les phases identifiées sont:  
- Launch Phase  
- Translunar Injection  
- Translunar Coast  
- Lunar Orbit Insertion and Lunar Orbit
- Lunar Descent and Ascent  
- Transearth Injection and Transearth Coast

On va donc essayer d'étudier ici en détail comment on gère une situation d'urgence lors de chacune de ces phases.  

## Launch Phase
La phase de lancement est considérée comme la plus dangereuse du vol. En particulier, les dangers portent sur les 3 astronautes mais aussi éventuellement sur l'infrastructure de pas de tir et éventuellement les personnes à proximité. Par ailleurs c'est au moment du décollage qu'il y a le potentiel explosif le plus grand. Au fur et à mesure que le lanceur s'éloigne, le danger diminue, ainsi qu'à chaque séparation d'un étage.  
L'analyse d'un dysfonctionnement, et la décision d'un abandon est la conséquence du monitoring effectué par le mission control, ou l'équipage, ou l'Emergency Detection System (EDS). Une série de paramètres de vol sont surveillés: fonctionnement des moteurs, attitude (orientation) du véhicule, vitesse de modification de l'attitude (rotations essentiellement), état des appareils de contrôle de position et de guidage, accélération (les g), et pression dans les réservoirs. Tout écart de ces paramètres est toléré dans certaines limites, au delà de ces limites l'annulation est déclenchée.  
L'anullation peut être déclenchée par l'EDS, l'équipage, ou en dernier ressort le mission control.  

Durant la Launch Phase, on identifie essentiellement 4 sous phases appelées modes:  
- Mode I: On est en mode atmosphérique, ce qui implique un risque d'explosion plus important que lors du reste du vol. Il est donc indispensable de disposer d'un système permettant d'éloigner rapidement le module de commande du lanceur. Ce dispositif est la LES tower (Launch Escape Subsystem). L'annulation de la mission pendant le mode 1, produit une séparation du module de commande, et une poussée immédiate des moteurs du LES qui éloigne rapidement les astronautes, et les place dans des conditions permettant aux parachutes du module de commande de s'ouvrir et ainsi de laisser retomber le module de commande en toute sécurité.
- Mode II: Pour ce mode on se trouve à une altitude où les effets atmosphériques ne conduisent pas à un risque élevé d'explosion. Dans ce mode, une annulation conduit à l'éjection du CSM suivie d'une orientation pour lui permettre une rentrée atmosphérique correcte, puis on procède à une rentrée classique.
- Mode III: Dans ce cas la vitesse acquise nécessite une poussée rétrograde effectuée par le CSM avant rentrée dans l'atmosphère. Cette nécessité d'une poussée est la conséquence de deux causes: la nécessité de réduire la vitesse d'entrée dans l'atmosphère, mais aussi la nécessité de retomber dans une zone maritime.
- Mode IV: Si on est à moins de 2 minutes de la fin de poussée de mise en orbite, l'annulation de mission consiste à séparer le CSM, et l'utiliser pour terminer la mise en orbite. Ensuite, une fois en orbite, une solution de retour sur Terre est mise en place de façon classique.   

Le [Flight Manual d'Apollo 8, par exemple](https://drive.proton.me/urls/3EBS4NSCNG#7n3nnytxfkRY) détaille un peu plus les 4 modes.  

### Mode I
Pendant le Mode I, c'est le LES qui gère automatiquement la séquence d'urgence. Il y a trois sous modes du mode I:  
- **Mode IA**: Du Pad à 42s de vol. On est en altitude basse. Il n'est pas possible de stopper les moteurs du lanceur, car les conséquences d'un arrêt seraient plus destructrices que le problème de vol lui même. La vidéo [The 30 Seconds Saturn Five Was Not Allowed to Fail - apollo11space - Youtube](https://youtu.be/54YIANJ2pU8?si=HgAUK5xw-TZf_KEa) évoque ce point.  
  Le LES déclenche une séquence qui éjecte le CM, l'éloigne rapidement vers la mer et à une altitude suffisante (utilisation du PC motor pour produire une rotation). Les réservoirs de carburant des RCS du CM sont vidés rapidement, l'apex est éjecté et les drogues, puis les parachutes sont déployés.  
- **Mode IB**: 42s à 1mn 50s. La [Checklist CSM](https://drive.proton.me/urls/59J5C93YR4#jiApDIY9Rb5f) précise 45s à 16.5nm = 30km. On est à altitude moyenne. Mais surtout on est dans la zone Max Q (50s à 1mn40s) où une annulation et donc une éjection du CM par le LES soit très risquée. En effet, dans cette zone, il est probable que les effets de l'éjection ne détruise le Command Module, où ne fasse subir aux astronautes des contraintes physiques mortelles. Le sujet est abordé dans la vidéo [Why Saturn V Could Not Abort During Max Q - apollo11space - Youtube](https://youtu.be/acaor4kyhkc?si=nYCrn0I9rRi24gOS).
  La séquence LES du mode Ib est similaire à celle du mode Ia, sans la rotation produite par le PC motor, et l'évacuation rapide du carburant des RCS. Les canards permettent l'orientation correcte du CM et sa stabilisation.
- **Mode IC**: 1mn50s à 3mn07s. La La [Checklist CSM](https://drive.proton.me/urls/59J5C93YR4#jiApDIY9Rb5f) précise de 16.5nm = 30km à l'éjection de la tour LES. Le lanceur est à haute altitude, de sorte que la faible atmosphère ne permet pas aux canards d'orienter le CM. La checklist indique que au dessus de 32nm = 60km, l'équipage doit effectuer une correction manuelle pour placer le Command Module dans une position de retour adéquate. Le LES gère le reste.

### Mode II
Les moteurs RCS du SM sont utilisés pour éloigner le CSM du LV, sauf si le véhicule risque d'exploser ou si des on subit des taux de rotation excessifs lors de la séparation LV/CSM. Lorsque le CSM est à une distance de sécurité et stable, le CM est séparé du SM et manœuvré pour adopter une attitude de rentrée atmosphérique. Une procédure de rentrée atmosphérique normale est ensuite executée.  
La [Checklist CSM](https://drive.proton.me/urls/59J5C93YR4#jiApDIY9Rb5f) précise la manoeuvre:  
- 00:00 Séparation du CSM  
- 00:24 V82E = Donne les paramètres orbitax. L'objectif est de mesurer le temps avant la chute libre. Si ce temps est supérieur à 2mn, il faut placer le CSM en position yaw=45° gauche.  
- Ejection du CM.  

### Mode III
Il n'y a pas de définition précise du mode III. Un document indique 90km d'altitude (50nm), sinon on va considérer le passage en mode III à partir de la séparation de l'étage SII.  
Le moteur SPS est utilisé pour ralentir l'ensemble CSM (manœuvre rétrograde) afin d'atterrir à un point prédéterminé dans l'océan Atlantique. La durée de la combustion du SPS dépend du moment où l'interruption de mission est déclenchée. Une fois la manœuvre rétrograde terminée, le module de commande se sépare du module de service, adopte l'attitude de rentrée atmosphérique et suit les procédures de rentrée normales.  
La [Checklist CSM](https://drive.proton.me/urls/59J5C93YR4#jiApDIY9Rb5f) précise la manoeuvre:  
- 00:00 Séparation CSM / LV
- 00:24 
  Si l'altitude augmente: Mise en position roll=180°, pitch=194°, yaw=0° (ce qui est important c'est le pitch 194° quasi parfaitement rétrograde à 14° près).  
  - 02:05: Poussée jusqu'à vitesse verticale nulle (arrêt de la montée).
- Si le temps avant la chute libre est supérieur à 2mn, on place le CSM en position yaw=45° gauche.  
- Ejection du CM.  

### Mode IV
Le mode IV est défini différement dans certains documents. Soit 2mn avant la mise en orbite, soit une vitesse supérieure à 7315m/s (24 000pieds/s).  
Pour ce mode on ne va pas décrire la procédure en détail telle qu'elle est décrite dans la checklist.  
On commence par séparer le CSM du LV. Puis on se place de telle manière à effectuer un burn de mise en altitude stable, avec un périgée supérieur à 139km (75nm), et apogée max à 370km (200nm). Mais dans ce cas la solution prévue dépend énormément des circonstances. Une fois en orbite il est possible de calculer une trajectoire de rentrée atmosphérique.

### Valeurs nominales de rentrée
Les valeurs nominales de rentrée sont à 122km d'altitude (400 000 pieds), un angle de 6.5°, et une vitesse de 11km/s (36k pieds/s). L'objectif est de passer sous la vitesse de 7770m/s qui assure de ne pas repartir en orbite.

## Bibliographie:
- [APOLLO EXPERIENCE REPORT - ABORT PLANNING - NASA](https://drive.proton.me/urls/XEV40VJDRW#NPzxO38JFcM0)  
- [Saturn V Flight Manual SA 503](https://drive.proton.me/urls/3EBS4NSCNG#7n3nnytxfkRY)  
- [The 30 Seconds Saturn Five Was Not Allowed to Fail - apollo11space - Youtube](https://youtu.be/54YIANJ2pU8?si=HgAUK5xw-TZf_KEa)  
- [Why Saturn V Could Not Abort During Max Q - apollo11space - Youtube](https://youtu.be/acaor4kyhkc?si=nYCrn0I9rRi24gOS)  
- [APOLLO 13 CSM LAUNCH CHECKLIST - NASA](https://drive.proton.me/urls/59J5C93YR4#jiApDIY9Rb5f)  