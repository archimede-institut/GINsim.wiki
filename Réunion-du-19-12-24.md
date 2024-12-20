### Code
* Ce release sera supporté par Java 11 et Java 17 (confirmé par Laurent)
* Les "issues" seront assorties d'un label, en particulier pour indiquer le statut (à vérifier, vérifié...)
* Les nouvelles fonctionnalités devront être décrites dans la partie Discussion 
* Les bugs #6 et #7 ont été résolus ("HTG edge analysis"), Claudine doit tester
* #8 est résolu. Reste la convention de nommage des noeuds. Pas de consensus pour l'instant, à voir...
*  #17 ("Values of multi-valued (pseudo)-output components in HTG and SCC graphs"), Dominique va y retravailler
* #15  ("Saving a model with a name starting with a number"). Nous avons convenu de conserver la contrainte de nommage de fichier (commencer par une lettre ou un souligné suivi d'un caractère alphanumérique). Pour être cohérent, il faut donc refuser de sauver des fichiers dont le nom est incorrect. 
* #13 lors de la suppression de composants, une exception est lancée. Ce bug a été complété par #18 avec un comportement assez difficile à caractériser, mais qui conduit à un état où il n'est plus possible de définir des paramètres. Pedro doit regarder et tenter d'identifier le problème

### Doc
* Pedro a posté la structure de la doc sur [https://docs.google.com/document/d/1yiiPARwd5UIHFT-8gyMMa1BAUxzKrkHZseohuIhZbcU/edit?usp=sharing](https://docs.google.com/document/d/1yiiPARwd5UIHFT-8gyMMa1BAUxzKrkHZseohuIhZbcU/edit?usp=sharing)
on partira de cette structure, quitte à la modifier ultérieurement. Il doit maintenant générer le document avec le contenu actuel. Le tout sera sur GitHub
* Une réunion sera organisée pour organiser le travail sur la doc (au plus tôt fin janvier)
* Quelques points à mentionner dans la doc
** convention sur les valeurs *, v1-v2, Mx
** contraintes sur le nom des fichiers, et sur le nom des Ids

### Prochaine réunion
Le 9/01/2025 à 16:30

