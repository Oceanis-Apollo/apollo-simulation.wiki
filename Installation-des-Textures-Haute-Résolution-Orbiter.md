Orbiter (2016 ou 2024) vient avec des modèles planétaires par défaut assez limités où les reliefs et textures sont limités. Des fichiers plus détaillés ont été créés à partir de données d'observation provenant des diverses agences spatiales. En particulier pour la Lune, les données proviennent essentiellement de la mission [LRO (Lunar Reconnaissance Orbiter)](https://science.nasa.gov/mission/lro/). 

Dans le cadre de simulations des missions Apollo, on conseille très vivement d'installer les textures haute résolution de la Lune, mais aussi de la Terre. Elles sont en particulier indispensable dans le cadre des EVA simulées dans Orbiter AMSO.

## Téléchargement des fichiers
Les fichiers à télécharger sont relativement lourds. 15Gb pour la Lune, et 33Gb pour la Terre. Pour les trouver on peut se rendre ici:
- [Orbiter 2016 High-Resolution Texture Packs - Orbiter Forum](https://www.orbiter-forum.com/resources/orbiter-2016-high-resolution-texture-packs.5676/)  
On peut se contenter du téléchargement des deux fichiers Moon Surf.tree et Elev.tree, mais on conseille aussi de télécharger Label.tree. Le téléchargement des fichiers Earth est moins indispensable, mais ajoutent au réalisme de la simulation.  
On conseille vivement l'archivage de ces fichiers en backup.

## Installation des fichiers
Le principe d'installation des fichiers haute résolution consiste à remplacer les fichiers déjà présents dans Orbiter. Par exemple dans le cas de la Lune on dispose par défaut, après installation d'Orbiter, des fichiers suivants:  
- `%_ORBITER_2016%\Textures\Moon\Archive\Elev.tree`  
- `%_ORBITER_2016%\Textures\Moon\Archive\Surf.tree`  
La bonne pratique consiste à renommer ces fichiers ainsi (lores signifie basse résolution):  
- `%_ORBITER_2016%\Textures\Moon\Archive\Elev.tree.lores`  
- `%_ORBITER_2016%\Textures\Moon\Archive\Surf.tree.lores`  
Ensuite on recopie tous les fichiers *Moon* téléchargés dans le répertoire `%_ORBITER_2016%\Textures\Moon\Archive\`.  

On procède ainsi pour tous les fichiers `.tree` dans les répertoires `%_ORBITER_2016%\Textures\Moon\Archive\` et `%_ORBITER_2016%\Textures\Earth\Archive\`.