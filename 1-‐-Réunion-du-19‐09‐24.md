Cette réunion a suivi une première rencontre durant laquelle José Villanueva a présenté GINsim à Dominique et Olivier, et 2 bugs qu'il a documentés. 

1) la première chose à faire c'est d'avoir un "release" stable. Pedro a
commencé à y travailler (en connexion avec Aurélien) et Dominique a
commencé à regarder le code.

pour cette étape, pas de changement, mais on peut sûrement régler leur
compte aux 2 bugs signalés par José
Je ferai un mail là dessus avec le modèle du tutoriel d'ici demain

2) se concentrer sur les simulations, nettoyer le code de GINsim de
façon à ce que les "updaters" de bioLQM soient appelés (qui fournissent
le ou les successeurs d'un état)

commencer par traiter le cas des mises à jour existantes, puis
considérer la possibiliter d'intéger l'interface développée pour EpiLog
qui permet la définition de classes de priorités et de taux/proba sur
les transisions.

3) nous avons aussi discuté 
- du "undo". Une possibilité serait de se concentrer sur la partie
édition du modèle et demander confirmation pour certaines modifs (par
exemple lors de la suppression d'un noeud)
- du nommage des états et phénotypes, il faudra introduire une
structure de données spécifique pour cela
- de définition de fonctions par défaut (à intégrer dans la fenêtre des
fonctions)

Finalement, on a convenu d'interagir par mail, puis se réunir à la
demande

