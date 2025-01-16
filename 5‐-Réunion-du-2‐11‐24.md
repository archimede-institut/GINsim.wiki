# Présents: Pedro Monteiro, Denis Thieffry, Domnique Benielli, Claudine,
Laurent


# Communication
* Mettre tout le monde en CC par email
* Partager github avec tout le monde dont Denis
* Réunion tous les 15 jours
* Rajouter Jose Villanueva dans les échanges: il doit envoyer une wishlist.
Claudine triera la wishlist par priorités.

# Dépôt/github
* Groupe GINsim dans github. Plusieurs projets dans GINSim, dont l’outil
GINsim. Il a été forké chez Archimède. Tout le monde y a accès.

# Problème Jar
* Mettre rapidement un jar à disposition pour tester, mais:

 Pedro: quand on compile GINsim tout seul, maven va télecharger une
release de bioLQM. Pedro veut tester une new release de bioLQM avec
annotations, en local, mais il n’arrive pas à produire un jar de bioLQM.
Quand ce sera fait on pourra compiler.

# Features / Bugs
DONE
* Bug1: les noms longs apparaissaient au lieu des identifiants. DONE.
* Bug2: fenêtre popup warning pour toute action destructive. DONE.
* Bug3: Claudine avait detecté un nouvau bug. Quand on ouvre un modèle,
le ferme, puis dans la liste des “modèles récents”, un bouton “Quit GINsim”
apparaît. DONE
* Bug4: Si on importe un model un import d’une truth table. Ca donne les
paramètres. Si on veut une fonction il faut sélectionner tous les paramètres.
Claudine n’y arrivait pas. Le bug n’y est plus. On suppose qu’il etait dans
la stable mais pas dans la unstable (dernier commit de la branche main,
qui a ete forkée sur archimede). DONE.

# WISHLIST
* WISHLIST éventuelle (Denis): pouvoir éventuellement faire apparaître
les noms. Mais peut être compliqué car la fenêtre devrait pouvoir être
retaillée. Le plus utile est de pouvoir le faire sur le graphe de régulation, et
1sur le graphe ou on définit les états initiaux. À laisser pour une prochaine
version.

# BUG EN COURS
* Bug5: Perte de l’analyse des edges (Tools/Edge Analysis), quand on fait
une réduction. Il ne devrait rien demander. Pedro doit regarder.
NOUVEAUX BUGS
* Bug6 (Denis): ouvre ficher avec GINsim. Si on le ferme il apparait dans
cette petite fenetre d’accueil. Si on ferme GINsim et qu’on le relance, il
disparait de la liste. Peut-être lié au fait que l’on ai changé de répertoire.
A regarder (Claudine).
* Bug7: pouvoir effectuer un HTG d’un HTG. Mais pas trivial. A repousser
à plus tard