## Simulateurs
Il existe un nombre assez restreint de simulateurs pour les missions Apollo. A ce jour 3 sont listés ici, mais cette liste n'est peut-être pas exaustive.  
- [Orbiter + AMSO](https://www.acsoft.ch/AMSO/2016/2016.html): AMSO est un module (addon) pour le simulateur spatial Orbiter. La philosophie de ce module porte plutôt sur la navigation spatiale. Toutes les fonctionnalités du CSM ne sont pas simulées. Le pilotage est donc bien présent mais ne fait pas appel spécifiquement à toutes les commandes du CSM ou du LEM. La simulation est ici plutôt tournée vers les principes de la navigation qui conduisent à permettre la mission. On retrouve toutes les phases permettant d'aller de la Terre à la Lune et de revenir. On comprend comment fonctionne le train spatial dans son ensemble, et comment on navigue entre la planète et son satellite. On simule aussi les opérations sur le sol lunaire.
- [Orbiter + NASSP](https://github.com/orbiternassp/NASSP): NASSP est aussi un module pour le simulateur spatial Orbiter. Cette fois ci, la simulation est essentiellement portée sur le fonctionnement du CSM et du LEM. Quasiment la totalité des commandes de ces deux composants du train spatial Apollo sont simulés. Cela permet donc de comprendre le fonctionnement des systèmes Apollo. En particulier on peut détailler la totalité des procédures courantes. En particulier on découvre la gestion de l'énergie, ce qui était un sujet très important dans le CSM. Mais on a aussi accès à l'ensemble des commandes de navigation, et donc comment le CSM était orienté dans l'espace, comment les moteur fonctionnaient, etc. En revanche, les EVA ne sont quasiment pas pris en charge par NASSP. 
- [Rentry](https://reentrygame.com/): Un simulateur plus ludique qu'Orbiter. Il simule comme NASSP CSM et LEM et ne prend pas en charge les EVA. L'avantage de Rentry c'est la qualité de rendu des vaisseaux qui est excellente. On y déroule la mission en vision subjective, en subissant les vibrations, en entendant les sons la qualité de rendu est parfaite. En revanche, la notion de navigation est totalement absente on se trouve dans la situation exclusive des astronautes, mais pas du mission control. En d'autre termes on suit la checklist et les commandes du mission control. Autre inconvénient, le rendu lunaire est assez pauvre. En résumé Rentry offre un point de vue identique à NASSP hormis la navigation spatiale, mais avec un rendu plus riche.

Lequel choisir?  
Orbiter et ses modules est open source, Rentry n'est pas très cher (à ce jour 34€). La bonne idée serait donc de se munir des trois simulateurs, car ils sont relativement complémentaires. AMSO permet de comprendre le déroulement global de la mission, comment s'effectue la navigation Terre-Lune, et permet de découvrir les paysages lunaires en EVA. NASSP permet de mettre en pratique la navigation en utilisant les vraies commandes employées par les astronautes, mais dans un contexte un peu austère et sans EVA. Cependant NASSP permet de simuler n'importe quelle mission réelle ou imaginaire en effectuant toute la navigation. Rentry permet d'accéder à une simulation plus réaliste mais dont le scénario est plus contraint. On y déroule la mission en actionnant toutes les commandes conformément à la check list. Par ailleurs Rentry est plug and play, contrairement à Orbiter qui est plus complexe à configurer.

## Setup
- [Setup Environment](Setup-Environment)
- [Setup GitHub](Setup-GitHub)

## Installation
- [Installation AMSO](Installation-AMSO)
- [Installation des Scénarios](Installation-des-Scénarios)

## Missions
- [Mission Apollo 8 AMSO](Mission-Apollo-8-AMSO)
- [Mission Apollo 17 AMSO](Mission-Apollo-17-AMSO)
- [Mission Apollo Gestion de la catastrophe AMSO](Mission-Apollo-Gestion-de-la-catastrophe-AMSO)