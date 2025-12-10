Dans la documentation qui suit on fait référence aux variables définies dans [Setup Environment](https://github.com/Oceanis-Apollo/apollo-simulation/wiki/Setup-Environment)

Usuellement on installe Orbiter 2024 dans le répertoire projet `orbiter-2024` qui est créé (presque) vide par Git. Ce répertoire est désigné par la variable `%_ORBITER_2024%`.

Le point d'entrée pour télécharger Orbiter est la page d'accueil du projet [Open Orbiter Sim](https://openorbiter.space/).  
Le téléchargement des binaires (uniquement Windows) s'effectue depuis le [GitHub orbitersim](https://github.com/orbitersim/orbiter/releases/).

On télécharge le fichier `Orbiter-2024.zip`, puis on l'extrait en racine de `%_ORBITER_2024%`.

On teste que le logiciel fonctionne en lançant la commande:
```bat
%_ORBITER_2024%\Orbiter.exe
```