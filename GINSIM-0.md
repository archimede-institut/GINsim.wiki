# Réunion du 23-09-24


## Consignes d'installation  (Predro)

*Tutorial*
J'envoie le lien de l'article d'accès libre de GINsim 3.0 où dans la section 3 le lecteur peut suivre la construction d'un modèle.
https://www.frontiersin.org/journals/physiology/articles/10.3389/fphys.2018.00646/full

*Compilation*
Pour compiler les 3 projets Java et faire tourner GINsim, j'ai tout refait à nouveau.
En plus, parce que j'avais tout encore avec la branche "master" et github à changé tous les projets pour "main".
Voici mes steps:

MDDlib: version: 0.4.1
Pour faire le clone de github:

`
$ git clone [git@github.com:colomoto/mddlib.git](mailto:git@github.com:colomoto/mddlib.git)
$ cd mddlib
`

J'ai eu besoin de redéfinir le JAVA_HOME

`
$ export JAVA_HOME=/usr/lib/jvm/default
`

Et pour installer le .jar dans mon ./m2/repository/ local (pour les dépendances de biolqm):

`
$ mvn package install
`

j'ai eu un erreur:
gpg: no default secret key: No secret key
gpg: signing failed: No secret key
parce que mon gpg était expiré.
`
$ gpg --generate-key
$ mvn install
`

bioLQM: version: 0.8-SNAPSHOT
`
$ git clone [git@github.com:colomoto/biolqm.git](mailto:git@github.com:colomoto/biolqm.git)
généré le package .jar sans problemes (vue que MDDlib est déjà installé)

`
$ mvn package
`

et l'installation de bioLQM lui même

`
$ mvn install
`

GINsim: version: 3.0.0b-SNAPSHOT

`
$ git clone [git@github.com:GINsim/GINsim-dev.git](mailto:git@github.com:GINsim/GINsim-dev.git)`

Pour générer le package .jar sans problemes (vue que MDDlib + bioLQM est déjà installé)

`
$ mvn package`

Pour cela maven cherche plusieurs dépendances (le MetaInfServices, Jython, etc...)
A ce point là, je n'ai pas besoin de l'installer dans le .m2/repository, parce que GINsim n'est pas une librairie, et je peux le faire tourner en lançant la GUI:

`
$ java -jar target/GINsim-3.0.0b-SNAPSHOT.jar
`

Est-ce que de votre côté, vous avez eu d'autres problèmes?

*Environment*
à l'époque j'utilisé Eclipse pour le développement de ces outils. J'ai aussi VSCode installé si besoin. Et j'utilise normalement neovim.
Dans une première phase, je peux essayer d'avoir exactement le même environnement.
Pour le JAVA j'ai cela:
$ java -version
openjdk version "22.0.2" 2024-07-16
OpenJDK Runtime Environment (build 22.0.2+9)

*Etapes* un peu au style micro-management
Je pense que pour la première étape, on devrait faire le merge de annotations dans GINsim.
@Claudine / @Denis: Peut-être qu'il serait mieux que je le fasse ?

deuxième étape, tester le merge:
- tests junit
- Claudine+Denis testent quelques modèles avec le nouveau jar
si tout se passe bien, on fait une release GINsim 3.1 (par exemple)
ça vous va ?

troisième étape, je pense qu' on pourra commencer à regarder les updates modes.
En pièce jointe le PDF et le .dia (pour éditer si besoin) sur les update modes de bioLQM.
Dans bioLQM tous les updaters sont dans ./src/main/java/org/colomoto/biolqm/tool/simulation/

`
$ tree ./src/main/java/org/colomoto/biolqm/tool/simulation/  `

├── BaseUpdater.java  \
├── deterministic    \
│   ├── BlockSequentialUpdater.java   \
│   ├── DeterministicPriorityUpdater.java   \
│   ├── DeterministicSimulation.java   \
│   ├── DeterministicUpdater.java   \
│   ├── package-info.java   \
│   ├── SequentialUpdater.java   \
│   ├── SynchronousUpdater.java   \
│   ├── TraceService.java   \
│   └── TraceTask.java   \
├── grouping   \
│   ├── ModelGrouping.java   \
│   └── SplittingType.java   \
├── InitialStateFactory.java   \
├── LogicalModelUpdater.java   \
├── multiplesuccessor   \
│   ├── AbstractMultipleSuccessorUpdater.java   \
│   ├── AsynchronousUpdater.java   \
│   ├── CompleteUpdater.java   \
│   ├── MultipleSuccessorSimulation.java   \
│   ├── MultipleSuccessorsUpdater.java   \
│   ├── package-info.java   \
│   ├── PriorityUpdater.java   \
│   └── SimulationStrategy.java   \
├── package-info.java   \
├── random   \
│   ├── AbstractRandomUpdater.java   \
│   ├── package-info.java   \
│   ├── RandomUpdater.java   \
│   ├── RandomUpdaterWithRates.java   \
│   ├── RandomUpdaterWrapper.java   \
│   ├── RandomWalkService.java   \
│   ├── RandomWalkSimulation.java   \
│   └── RandomWalkTask.java   \
└── UpdaterFactory.java   \


le widget qu'on a parlé dans la réunion est ici:
./src/main/java/org/colomoto/biolqm/widgets/PriorityClassPanel.java
sera un futur potentiel d'intégration dans GINsim.

Dans GINsim, les update modes sont dans ./src/main/java/org/ginsim/service/tool/reg2dyn/

``
$ tree ./src/main/java/org/ginsim/service/tool/reg2dyn/``

├── helpers   \
│   ├── HTGSimulationHelper.java   \
│   ├── SimulationHelper.java   \
│   └── STGSimulationHelper.java   \
├── htg   \
│   ├── HTGSimulation.java   \
│   ├── HTGSimulationQueueItem.java   \
│   ├── HTGSimulationQueueSCC.java   \
│   ├── HTGSimulationQueueState.java   \
│   └── TarjanSimulation.java   \
├── limitedsimulation   \
│   ├── LimitedSimulation.java   \
│   ├── LimitedSimulationService.java   \
│   ├── OutgoingNodesHandlingStrategy.java   \
│   ├── SimulationConstraint.java   \
│   ├── StatesToHierarchicalEditTab.java   \
│   ├── StatesToHierarchicalMappingManager.java   \
│   └── STGLimitedSimulationHelper.java   \
├── priorityclass   \
│   ├── PriorityClass.java   \
│   ├── PrioritySetAddMode.java   \
│   ├── PrioritySetDefinition.java   \
│   ├── PrioritySetList.java   \
│   └── UpdaterDefinitionStore.java   \
├── Reg2DynService.java   \
├── Simulation.java   \
├── SimulationParameterList.java   \
├── SimulationParameters.java   \
├── SimulationParametersManager.java   \
├── SimulationParametersParser.java   \
├── SimulationQueuedState.java   \
└── updater   \
    ├── BaseSimulationUpdater.java   \
    ├── DeterministicSimulationUpdater.java   \
    ├── GenericSimulationUpdater.java   \
    ├── SimulationUpdater.java   \
    ├── SynchronousSimulationUpdater.java   \
    ├── UpdaterDefinitionAsynchronous.java   \
    ├── UpdaterDefinitionComplete.java   \
    ├── UpdaterDefinition.java   \
    ├── UpdaterDefinitionSequential.java   \
    └── UpdaterDefinitionSynchronous.java   \



Il y a un mélange entre la simulation et la génération des successeurs d'un état.
Je pense qu'il faut commencer par ici.

1. Faire les "simulations" existentes dans GINsim dépendre du calcul des sucesseurs de bioLQM
  (je pense que c'est possible sans toucher à la GUI)
2. Remplacer la GUI des classes de priorité (en mantenant la combobox pour choisir le update mode):
  . utiliser la GUI de bioLQM
  . remplacer la structure des données de GINsim que représente une classe de priorité par celle dans bioLQM