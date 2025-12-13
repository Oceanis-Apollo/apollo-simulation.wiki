Dans la documentation qui suit on fait référence aux variables définies dans [Setup Environment](https://github.com/Oceanis-Apollo/apollo-simulation/wiki/Setup-Environment)

## Core
Orbiter n'est plus maintenu par son créateur (Martin Scweiger) qui en a ouvert le code. La dernière version qu'il a produit est Orbiter 2016. C'est à ce jour la version la plus accomplie et stable. Pour information l'historique des versions peut être trouvé dans [Orbiter - ObiterWiki](https://www.orbiterwiki.org/wiki/Orbiter). Il existe diverses archives dans lesquelles on peut trouver Orbiter 2016.  
La version en question est: **Orbiter 2016 v.160828**  
- [Orbiter 2016 - Orbiter Forum](https://www.orbiter-forum.com/resources/categories/2016.16/)
- [Dan's Orbiter Page](http://orbiter.dansteph.com/forum/index.php?page=welcome)
- [Orbiter 2016 - Archives Oceanis Apollo](https://drive.google.com/file/d/1vNEAyotkHiO8IoBsQghzabfd2WHjCz-j/view?usp=sharing)

Notons qu'il existe aussi une version dite **Orbiter Beta r90** qui dans certains cas exotiques peut s'avérer utile. Nous la citons ici pour information.
- [Orbiter 2016 Beta r90 - Orbiter Forum](https://www.orbiter-forum.com/resources/orbiter-beta-r90.954/)  
- [Orbiter 2016 Beta r90 - Archives Oceanis Apollo](https://drive.google.com/file/d/11D1c3_3v0RShALCvdD0nmrFBE67HKdH7/view?usp=sharing)  

On utilise la version ZIP d'Orbiter 2016.

L'installation consiste usuellement à désarchiver Orbiter 2016 dans le répertoire projet `orbiter-2016` qui vient (presque) vide du repository Git. Ce répertoire est désigné par la variable d'environnement `%_ORBITER_2016%`. On peut évidement choisir tout autre emplacement si on y tient.

On teste que le logiciel fonctionne en lançant `orbiter.exe` (pas `Orbiter_ng.exe`).
Il est possible qu'il soit nécessaire de modifier les paramètres *Video* dans le *Launchpad*. On veut juste vérifier qu'une image s'affiche lorsqu'on lance un scénario.

**NOTE:** C'est une bonne pratique de cocher *Scenarios / Start paused* dans le launchpad.

## Client Graphique D3D9
Le client graphique D3D9 améliore grandement le rendu dans Orbiter. Il convient donc de l'installer.

Là encore le site d'origine du développeur de ce client a disparu. Il faut donc trouver des archives:

La dernière version disponible est la R4.26:
- [D3D9 for Orbiter 2016 R4.26 - Orbiter Forum](https://www.orbiter-forum.com/resources/d3d9-for-orbiter-2016.5493/)
- [D3D9 for Orbiter 2016 R4.26 - Archives Oceanis Apollo](https://drive.google.com/file/d/1WHDWNgs8RPAg9Q-TZXKdyoFSh0CD-CNy/view?usp=sharing)

Une autre version est disponible (fournie dans AMSO pour Orbiter 2016), la R3.13:
- [D3D9 for Orbiter 2016 R3.13 - Archives Oceanis Apollo](https://drive.google.com/file/d/1dh6EOEx2w3GWvpKlvKdMM8ty-2BFptjC/view?usp=sharing)

Pour Orbiter 2016 Beta, il faut utiliser la version Beta30.7:
- [D3D9ClientBeta30.7-forBETA r90(r1436) - Tuttovola.org](https://www.tuttovola.org/index.php?action=downloads;sa=view;down=1150)
- [D3D9ClientBeta30.7-forBETA r90(r1436) - Archives Oceanis Apollo](https://drive.google.com/file/d/11Q2QiawvXnm4vpW9HNoBQqk6H8mE3M4r/view?usp=sharing)

Ce client est un module qu'on installe en dézippant l'archive en racine de `%_ORBITER_2016%`.

Une fois le client installé, on le teste en lançant `Orbiter_ng.exe`. Dans le *Launchpad*, il faut aller dans *Modules* activer *Graphic engines / D3D9Client*. Il faut aussi passer par *Video* pour y vérifier les paramètres.  
En particulier en mode *Full Screen*, le sélecteur *Full Screen Mode* est par défaut positionné à la valeur *True Full Screen (no alt-tab)*. Cette valeur est très restrictive. Tout changement d'écran (alt tab ou changement de bureau virtuel) produit un arrêt et un message d'erreur. On suggère plutôt de choisir *Full Screen Window*.  
Ce n'est pas bloquant, mais c'est une bonne pratique: il faut créer les liens symboliques dont D3D9 a besoin. Pour cela on va dans *Video / Advanced*. Dans la fenêtre obtenue on trouve un bouton *Create symbolic links* sur lequel il faut cliquer une fois.

Si ca ne fonctionne pas il est possible que le problème *DirectX Runtime* évoqué dans la documentation `%_ORBITER_2016%\Doc\D3D9Client.pdf` soit en cause. Dans ce cas, il faut suivre le lien donné dans la documentation: [DirectX End-User Runtimes - Microsoft Download Center](https://www.microsoft.com/en-us/download/details.aspx?id=8109).  
On exécute le fichier `.exe` téléchargé. Ce dernier demande un répertoire temporaire dans lequel il désarchive une quantité de fichiers. Parmi ces fichiers se trouve `DXSETUP.exe` qu'on exécute, ce qui conduit à l'installation de DirectX. Une fois cette installation terminée, on peut se débarasser de l'espace temporaire de désarchivage, ainsi que le fichier d'archives auto-extractibles.  
Une fois cette correction effectuée, on refait le test.

## XRSound
Dans Orbiter 2016 le son n'est pas natif, il est produit par un module. Il en existe plusieurs (deux pour ce que j'en sais: XRSound et OrbiterSound). Désormais, la majorité tend à utiliser XRSound.

On peut télécharger XRSound depuis sa source officielle:  
- [XRSound - Altea Aerospace](https://www.alteaaerospace.com/index-3.html)  
- [XRSound Official 2.0 - Orbiter Forum](https://www.orbiter-forum.com/resources/xrsound-official.5455/)
- [XRSound Official 2.0 - Archives Oceanis Apollo](https://drive.google.com/file/d/1_MMYk80zode-gMEa1V8XZa2yvG8eepd-/view?usp=sharing)

On dézippe le module en racine de `%_ORBITER_2016%`.  

Pour tester il faut activer le module *Modules* et *Sound module for Orbiter / XRSound*. Puis lancer un scénario. Le module fait entendre la phrase "Welcome on board commander..." au démarrage de tout scénario.

## Installations complémentaires
Il existe un certain nombre d'installations facultatives qui permettent d'améliorer la simulation ou simplifier l'usage.
- [Installation des Textures Haute Résolution Orbiter](Installation-des-Textures-Haute-Résolution-Orbiter): Orbiter vient avec des modèles planétaires par défaut assez simplistes. Des fichiers plus détaillés ont été produits, utilisant les données d'observation des diverses sondes qui ont orbité autour des principaux objets du système solaire. Il est **FORTEMENT RECOMMANDE** de procéder à leur installation.  
- [Installation des Micro Textures](Installation-des-Micro-Textures): Même si on a installé les textures haute résolution, le sol planétaire reste relativement plat et uniforme. Le module Micro Textures ajoute des textures procédurales qui donnent du relief à la surface sous forme de terre, de sable, et de cailloux. Ce n'est pas indispensable, mais c'est indispensable si on veut avoir du réalisme.