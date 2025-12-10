Dans la documentation qui suit on fait référence aux variables définies dans [Setup Environment](https://github.com/Oceanis-Apollo/apollo-simulation/wiki/Setup-Environment)

Usuellement on installe Orbiter 2024 dans le répertoire projet `orbiter-2024` qui est créé (presque) vide par Git. Ce répertoire est désigné par la variable `%_ORBITER_2024%`.

Le point d'entrée pour télécharger Orbiter est la page d'accueil du projet [Open Orbiter Sim](https://openorbiter.space/).  
Le téléchargement des binaires (uniquement Windows) s'effectue depuis le [GitHub orbitersim](https://github.com/orbitersim/orbiter/releases/).

On télécharge le fichier `Orbiter-2024.zip`, puis on l'extrait en racine de `%_ORBITER_2024%`.

On teste que le logiciel fonctionne en lançant la commande: `Orbiter.exe`. 

Mais contrairement à Orbiter 2016, Orbiter 2024 vient avec les modules D3D9 et XRSound. On peut donc tout de suite tester `Orbiter_ng.exe`

Dans le *Launchpad* penser à activer le module *Sound module for Orbiter / XRSound*, et d'aller configurer dans l'onglet *Video*. Il est possible que le problème décrit dans la documentation [Installation Orbiter 2016](Installation-Orbiter-2016) à propos de DirectX Runtime dont D"D9 a besoin se produise. Il faut donc corriger de la même manière.