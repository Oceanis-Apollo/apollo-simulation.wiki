AMSO est un module (addon) Orbiter. Désormais AMSO a été porté pour Orbiter 2016, on peut donc l'installer dans cette version du simulateur.

## Installation d'Orbiter
Pour disposer de AMSO il faut préalablement avoir installé Orbiter 2016. On suggère d'effectuer cette installation dans `%_ORBITER_2016%` (`orbiter-2016`) comme décrit dans [Installation Orbiter 2016](Installation-Orbiter-2016).  
**NOTA BENE**: A date de rédaction de cette documentation, un test de AMSO dans Orbiter 2024 a été effectué. **AMSO ne fonctionne pas dans Orbiter 2024**.  

## Installation du module AMSO
La page officielle du module AMSO est: [Apollo Mission Sim for Orbiter](https://www.acsoft.ch/AMSO/amso.html). On y trouve les liens de téléchargement du module pour Orbiter 2010-P1 mais aussi Orbiter 2016.

- [ASMO for Orbiter 2016](https://www.acsoft.ch/AMSO/2016/2016.html)
- [AMSO for Orbiter 2016 - Archives Oceanis Apollo](https://drive.google.com/file/d/1Z110oVmeyHlsPj-MMCjtmZmrXyIQdbMJ/view?usp=sharing)

On télécharge donc l'archive contenant AMSO (à ce jour `AMSO-2016-123-191221.zip`) et on extrait cette archive dans la racine d'orbiter (`%_ORBITER_2016%`).

Pour tester l'installation du module on démarre Orbiter, et on choisit un scénario AMSO.

Le document [ReadMeFirst.txt](https://www.acsoft.ch/AMSO/2016/ReadMeFirst.txt) qu'on peut trouver en ligne ainsi que dans la documentation (`%_ORBITER_2016%\Doc\AMSO\ReadMeFirst.txt`) indique un certain nombre de choses à installer en plus du seul module AMSO. Les recommandations effectuées dans ce document sont reprises dans ce qui suit.

## Textures haute résolution
AMSO fonctionne correctement uniquement avec le modèle 3D *High Resolution Moon*. Il est donc indispensable de procéder à l'étape [Installation des Textures Haute Résolution Orbiter](Installation-des-Textures-Haute-Résolution-Orbiter) comme proposé lors de l'installation d'Orbiter.

## Micro Textures
Même si ce module n'est pas impératif en complément de AMSO, il apporte beaucoup de réalisme, surtout lors des EVA qu'AMSO est seul à permettre. Il est donc préférable de procéder à l'[Installation des Micro Textures](Installation-des-Micro-Textures).

## Module SoundBridge
AMSO est cablé pour fonctionner avec Orbiter Sound, or ici nous utilisons plutôt XRSound. Pour obtenir un son conforme au module, il faut installer le module SoundBridge. Tléchargeable ici:  
- [SoundBridge 2.0 - Orbiter Forum](https://www.orbiter-forum.com/resources/soundbridge.204/)  
- [SoundBridge 2.0 - Archives Oceanis Apollo](https://drive.google.com/file/d/1dWK932FPePKL8aiHm1uBdDHfyZMMwyPg/view?usp=sharing)

Le principe de SoundBridge étant d'émuler OrbiterSound dans XRSound, il faut impérativement activer le module *OrbiterSound*  ET *XRSound* depuis le *launchpad*.

Le module AMSO contient une série de fichiers de configuration XRSound. L'archive en question est: `%_ORBITER_2016%\_ADDONS\XRSound_AMSO.zip`. Avant de l'installer on effectue un bakcup du fichier `%_ORBITER_2016%\XRSound\XRSound.cfg` en le copiant sous le nom `%_ORBITER_2016%\XRSound\XRSound.cfg.org`. Ensuite on déploie l'archive `XRSound_AMSO.zip` en racine de `%_ORBITER_2016%`.  

Une autre configuration est dispobible dans le projet. Il s'agit du fichier du répository: `XRSound\XRSound.cfg`. On suggère de déployer ce fichier dans la configuration Orbiter.

## Configuration Graphique

Pour faire fonctionner correctement AMSO, le concepteur indique que l'on doit utiliser le client graphique D3D9, version R3.13. Il déconseille l'usage d'une version ultérieure (comme R4.26). Cependant nous avons effectué les tests d'AMSO avec R3D9 version R4.26 qui ne semble pas poser problème. Si des problèmes notables venaient à apparaitre dans le temps nous corrigerions cette documentation.  
En lien avec D3D9, la configuration d'AMSO impose que dans le *launchpad* on effectue les réglages suivants:  

*Visual effects*: Cocher *Surface elevation, using*, et choisir dans le sélecteur: *linear interpolation*.  
*Visual effects*: Cocher *Max resolution level: 19*.  
*Video / Advanced*: Cocher *Enable terrain flatening*. (**en version D3D9 R4.26**)  
*Video / Advanced*: Cocher *Experimental lunar terrain interpolation*. (**en version D3D9 R3.13**)  
*Video / Advanced*: *Reflexion and custom camera settings / Reflexion mode*: sélectionner *Full scene*.  

## Setup optimal
Dans le *Launchpad* il faut vérifier un certain nombre de paramètres:  
- *Parameters / Complex flight model* activé  
- *Parameters / Limited fuel* activé  
- *Parameters / Gravity-gradient torque* désactivé  
- *Visual Effects / Particle streams* activé  
- *Visual Effects / Ambient light level* entre 15 et 30  

## Modules de Navigation
Pour effectuer la navigation Terre Lune avec AMSO il faut disposer de deux modules "classiques" de navigation:

- Interplanetary MFD (IMFD): Ce module permet de calculer les trajectoires dans le système solaire, et ainsi définir les paramètres adéquats pour effectuer le trajet Terre Lune, aller et retour. Cet utilitaire se présent sous forme d'un MFD (Multi Functionnal Display = interface d'affichage standard pour les utilitaires Orbiter, visible dans le cockpit de tous les appareils). Ce MFD est très complet et permet de nombreuses choses il est donc très utiles de consulter sa documentation. Il existe aussi un [Manuel IMFD en ligne](https://www.orbiterwiki.org/wiki/IMFD_Manual). Téléchargeable ici:
  - [Interplanetary MFD 5.7 - Orbiter Forum](https://www.orbiter-forum.com/resources/interplanetary-mfd.5500/)
  - [Interplanetary MFD 5.7 - Archives Oceanis Apollo](https://drive.google.com/file/d/1dMu_2AHwATJ1HftAMNUjayKeTm-gq0bh/view?usp=sharing)  
  Il est conseillé d'uriliser le fichier de configuration projet `Config\IMFD5.cfg` en remplacement de `%_ORBITER_2016%\Config\IMFD5.cfg` dont on aura fait le backup `%_ORBITER_2016%\Config\IMFD5.cfg.org`
- Lunar Transfer MFD (LTMFD): Ce module est spécifiquement destiné aux calculs de transferts Terre Lune, et particulièrement bien adapté aux missions Apollo. Téléchargeable ici:  
  - [LunarTransfer MFD 1.6 - Orbiter Forum](https://www.orbiter-forum.com/resources/lunartransfer-mfd-ltmfd.5501/)  
  - [LunarTransfer MFD 1.6 - Archives Oceanis Apollo](https://drive.google.com/file/d/18IH3W2lSgUGAoIQvGgBNZ48AHMMLBDC1/view?usp=sharing)  

Ne pas oublier d'activer ces modules dans le *Launchpad*.

## Customisations
Dans le projet *apollo-simulation* on trouve un certain nombre de fichiers de customisation, qui corrigent certaines approximations, ou optimisent l'emploi d'AMSO. Ces fichiers sont:
- `Config\AMSO\Moon.cfg`  
- `Config\Moon\Base\AMSO\Taurus_Littrow.cfg`  
- `Config\IMFD5.cfg`  
- `XRSound\XRSound.cfg`  
Chaque fichier doit être recopié sur un chemin identique relativement à `%_ORBITER_2016%`. Avant cela, on suggère de faire un backup des fichiers originaux en leur ajoutant l'extension `.org`.

## Nettoyage
On peut effacer le répertoire `%_ORBITER_2016%\_ADDONS`.

