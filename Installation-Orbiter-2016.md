Dans la documentation qui suit on fait référence aux variables définies dans [Setup Environment](https://github.com/Oceanis-Apollo/apollo-simulation/wiki/Setup-Environment)

Orbiter n'est plus maintenu par son créateur (Martin Scweiger) qui en a ouvert le code. La dernière version qu'il a produit est Orbiter 2016. C'est à ce jour la version la pls accomplie et stable. Pour information l'historique des versions peut être trouvé dans [Orbiter - ObiterWiki](https://www.orbiterwiki.org/wiki/Orbiter). Il existe diverses archives dans lesquelles on peut trouver Orbiter 2016.
- [Orbiter 2016 - Orbiter Forum](https://www.orbiter-forum.com/resources/categories/2016.16/)
- [Dan's Orbiter Page](http://orbiter.dansteph.com/forum/index.php?page=welcome)

Usuellement on installe Orbiter 2016 dans le répertoire projet `orbiter-2016` qui est créé (presque) vide par Git. Ce répertoire est désigné par la variable `%_ORBITER_2016%`.

Le point d'entrée pour télécharger Orbiter est la page d'accueil du projet [Open Orbiter Sim](https://openorbiter.space/).  
Le téléchargement des binaires (uniquement Windows) s'effectue depuis le [GitHub orbitersim](https://github.com/orbitersim/orbiter/releases/).

On télécharge le fichier `Orbiter-2024.zip`, puis on l'extrait en racine de `%_ORBITER_2024%`.

On teste que le logiciel fonctionne en lançant la commande:
```bat
%_ORBITER_2024%\Orbiter.exe
```