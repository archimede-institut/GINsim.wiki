# Compte rendu de la réunion GINsim
Présents : DB, CC, PM, LT
Date : 25/10/2024

## Communication

• outil de communication prioritaire : les e-mails ;
• communication mail/zoom, car la personne la plus habilitée à intervenir
sur le code est : Pedro.
• Dominique peut communiquer directement avec Pedro de temps en temps.
Bug 1 :
• Olivier fait des propositions de rajout de bouton : mauvaise idée. On
n’affiche jamais le nom long.

Bug 2 : problème avec la réduction

• Si j’applique la réduction avant la simulation : OK.
• En revanche, lors d’une simulation, quand on construit HTG après réduc-
tion, le HTG semble correct, mais quand on demande l’analyse des arcs,
ça ne marche pas.
• On ne devrait pas avoir la possibilité de changer le mode de mise à jour
dans un second temps. On devrait conserver le même mode de mise à jour
que lors de la simulation.
Pedro va regarder le problème aujourd’hui et nous envoyer un e-mail. Dominique
suggère de faire un zoom avec Pedro pour travailler sur ce problème.

BUG 3 :
Quand on supprime un nœud, un avertissement s’affiche : les fonctions des
cibles deviennent incorrectes. Faire un pop-up : indiquer que les fonctions seront
incorrectes, continuer ou annuler.

BUG 4 :
Idem quand on supprime une interaction.

BUG 5 :
Dans GINsim, certains warnings apparaissent dans la console, mais pas dans la
GUI. Lorsque l’on a un modèle multivalué et que l’on veut inverser un modèle, un
warning apparaît uniquement dans la console. Il existe deux types de messages :
« warn » (jaune) et « err » (rouge). S’il fait l’inversion sur un modèle multivalué,
un warning apparaît, indiquant que le modèle a été booléanisé.
1

## Java 11 ou 17
Pour la prochaine version, plutôt Java 11 (sorti en 2018). Java 17, sorti en 2021,
est peut-être trop récent pour la prochaine release. Laurent : regarder la version
de Java sur les vieux ordinateurs (mac).
Pour annoter les bugs
Dominique envoie les invitations à son dépôt Github. Nous ferons des issues
report
Mini-versions
Dès qu’un bug est corrigé, commiter, tag le commit, puis release du jar. À
notifier à tous les autres (incluant Denis Theiffry et José Villanueva) pour tester.
2