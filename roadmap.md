# Tests et Robustesse

## À l'échelle d'un exercice

* Tests d'un exercice sandbox pour Python \
  (on vérifie que la solution hardcodée par le prof et placé dans la zone de réponse élève à pour grade 100 si on la jouait)
  
* Tests des QCM dans leur template associé \
  (on vérifie que le remplissage du formulaire avec les bonnes
  réponses donne le grade de 100 à chaque question)
  
* Tests des exos à énoncé aléatoire connaissant leur solution \
  (on test la chaine exo --> build --> grader --> 100/100 pour 3 graines aléatoires) \
  (sauf si les graines sont imposées dans une liste finie)

* API de tests pour tous les exercices connaissant leur solution \
  (que dois coder le prof/programmeur dans son template pour bénéficier d'une moulinette de tests automatiques ?) \
  (Choses à spécifier ici !)
  
* Bot vérifiant des champs définit et non définit d'un exo \
  (Il s'agit de faire **une vérification après le builder** de toutes les clés dans le dictionnaire de l'exercice) \
  (mise en place de boites de dialogue : Votre exercice n'est pas tagué par des notions, voulez-vous continuez ?)
  
* Mise en place de vérification de clés : 
  - clés définit par héritage avec les templates 
  - clés définit après building
  - clés définit après le grading \
  Par exemple : \
  ```required_key_after_build=seed&soluce&size&nb_answer_good``` \
  (Un script simule ensuite la construction/notation de l'exo et vérifie que le dictionnaire à été spécifié sur les clés voulues)
  
## À l'échelle d'un dépot enseignant (actuel) ou d'un répertoire home utilisateur (futur)
  
* Automatisation complète de la chaîne de tests : 
  - Collecte automatique des exercices \
  (on renseigne juste un directory et ça va chercher pour les fichiers du types *.pl)
  - Lecture des méthodes de tests exo par exo \
  (en cherchant dans leur templates les champs autorisant des tests automatiques)
  - Vérification des clés sur les exos ayant des clés exigées "required_key...."
  - Résumé et statistiques (timing) sur un repo entiers d'exos (sur un répertoire entier)
  
* Définition de la rétro-compatibilité pour PL : (rien à coder mais des exigences à décider...)
  - Quels tests doivent passer sur master après chaque merge ?
  - Quels tests doivent passer sur master à chaque release ?

# LTI
## Remontée des notes

1. Remontée des notes d'une activité (automatique ou bouton ?)



# Wims
## Exécution d'exercice Wims

1. Chargement d'exercice wims non paramétré
2. Chargement d'exercice wims paramétré
3. Récupération des notes de wims

# Activités, stratégies et décorateurs

## Spécifications de l'information

* Pratiquement pas de code ici, juste des décisions et des simulations
  qui confirme que la modélisation retenue semble la bonne

* Spécifications sur un exercice \
  (exige-t-on des auteurs des tags? des tags avec niveau de tag optionnel? des tags avec une précision sur 10 du niveau dans le tag?)
  
* Que sauvegarde-t-on par soumission ? \
  (Choses à spécifier ici !!!) \
  (id\_exo, id\_utilisateur, tps) --> grade \
  (Il semblerait sympa de garder à minima pour chaque utilisateur la note obtenue pour chaque exo qu'il a tenté avec le timestamp du clic sur la soumission de la réponse à l'exo) \
  (prévoir que cette table puissent être extensible pour les didacticiens ?) \
  (Vérifier que l'information consignée est suffisante pour ventiller l'intégralité des cas d'utilisation pressentis...)

* Quels sont les responsabilités porter par une activité ? \
  (Faire la liste de ce qui DOIT être fourni par enseignant éditeur) \
  (Proposer une liste d'extra information que l'enseignant pourrait spécifier en plus si il les connaît)
  - Une activité connaît ses contenus (liste d'exos pl, liste de pltp, ...) \
    (Comment l'utilisateur renseigne-t-il ça ?) \
    (Création automatique d'une activité à partir d'une notion : \
    génération automatique d'un pltp avec un dépot + une liste de tag)
  - Une activité organise son contenu \
    * Exercice seul emballé dans une activité
    * Le pltp avec sa fonction next entre chaque exos
    * Next d'une stratégie remise à niveau (définition des objectifs chiffrés)
    * Next d'une stratégie révision (liste de notions à ventiller)
  - Une activité propose un tableau de bord utilisateur élève pour visualiser son évolution dans sa promotion.
  - Une activité spécifie comment construire une note globale par utilisateur à partir des différentes notes obtenues sur chaque élément de son contenu
	
## Mise en oeuvre des activités/stratégie évolués
	
* Peaufinage de l'activité TP avec les perches pour en prévoir l'extensibilité \
  (On contrôle la compatibilité de l'existant avec la roadmap) \
  (On met en place de quoi étendre l'existant vers les nouvelles fonctionnalités) \
  (il y a peut-être presque rien à faire ici... ça dépendra de la modélisation choisie pour les activités)
  
* Calcul de la maîtrise d'un utilisateur sur un tag \
  (requête bdd + script qui note l'historique du comportement d'un élève sur une notion donné)
  
* Programmation d'un next pour le travail en autonomie \
  (script qui prend en argument une collection d'exos + un utilisateur + une liste de tags --> retourne un exercice non fait ou mal réussi le plus adapté à la progression de l'utilisateur)

* Encodage des objectifs d'une activité en autonomie 
  - Remise à niveau ou bien stratégie de révision 
  ```
  objectifs==
  input_output 2
  function 3
  variable 4
  type 2
  ...
  ==
  ```
  
* Mise en place des stratégies en autonomie

* Support pour la customisation des tableaux de bord

* Support pour la customisation des indicateurs pédagogiques
  - Possibilités pour les enseignants de renseigner des badges \
    (fonction1(historique de l'utilisateur) --> boolean : badge du bon programmeur Python) \
    (fonction2(historique de l'utilisateur) --> boolean : badge dieu de la récursivité)
  - Possibilités pour les enseignants de définir des alertes profs et élèves \
    (fonction1(historique d'une promo) --> mail au prof : les élèves XXX et YYY sont en difficulté) \
    (fonction2(historique de l'utilisateur) --> boolean : mail élève vous êtes en difficulté, contacter votre enseignant)

## Mise en oeuvre des décorateurs
	
* Décorateurs sur exo (exo seul)
  - temps limité
  - nombre de tentatives limité
  - disponibilité réduite (de 14h00 à 16h00 tel jour...)
	
* Décorateurs sur pltp (liste d'exos)
  - temps limité sur l'ensemble des exos
  - nombre de tentatives limité sur l'ensemble des exos
  - obligation de valider pour passer \
    (vert sur les exos précédents pour accéder a l'exo suivant)
  - interdire de revenir en arrière \
    (car l'exo suivant donne la solution du précédant)
  - disponibilité réduite (de 14h00 à 16h00 tel jour...)
    
* Décorateurs sur activité (liste de pltp)
  - méthode de notation spécifié par l'auteur de l'activité (API à penser...)
  - notation des QCM \
    (les réponses fausses enlèvent des points ou pas ?) \
    (interface pas trop difficile pour automatiser la correction)

* Décorateurs sur stratégie
  - Customisation de la nouveauté \
    (exercice sur nouvelles notions <----> renforcement sur notions déjà connues)