Des scénarios propres au projet *Apollo Simulation* ont été créés. Ils sont versionnés dans le projet Git. Il est possible de les ajouter simplement à l'environnement de simulation.

Pour cela on se sert des variables d'environnement définies dans [Setup Environment](Setup-Environment).  
```bat
XCOPY /E /S /I /Y %_APL_SIM%\Scenarios\apollo-simulation %_ORBITER_2016%\Scenarios\apollo-simulation
XCOPY /E /S /I /Y %_APL_SIM%\Scenarios\apollo-simulation %_ORBITER_2024%\Scenarios\apollo-simulation
```