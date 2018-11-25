Cette semaine nous allons commencer les entretiens individuels.

Nous verrons : 

Valentin, Florent D, Anthony, Islème, Amandine, Mathieu L, Lucas, Nassim 
Benjamin, Ronan, Haifa, Rachel, Anthony, Cris, Samir et Cris. (Pas forcément dans l'ordre).

## Lundi

Configuration des groupes : 
* Samir, Mélody, Joris, Florent M et Mathieu P (Groupe 1)
* Thomas, Cris, Amandine, Florent D et Nassim (Groupe 2)
* Serge, Célia, Valentin, Benjamin et Mathieu L (Groupe 3)
* Matthieu D, Ronan, Haifa, Axel et Anthony (Groupe 4)
* Lucas, Rachel, Islème, Qais (Groupe 5)

# Ajax

Commençons par les notions de bases

![C'est du propre](http://scrat.hellocoton.fr/img/classic/avis-ajax-5000-je-nettoie-tout-distribues-gratuitement-13137164.jpg)

* [D'habitude, sur une page web, le fonctionnement est asynchrone :](https://fr.wikipedia.org/wiki/Client-serveur) l'utilisateur clique, les infos sont envoyées par le navigateur puis traitées par le serveur web. Des infos sont renvoyées par le serveur web et affichées par le navigateur.
* Avec Ajax, des infos sont envoyées et traitées "en direct". 
* Un exemple? Sur un formulaire classique, vous remplissez les champs, cliquez sur le bouton et recevez des infos en retour (pour savoir si vous avez bien rempli le formulaire, par exemple). Avec Ajax, les infos sont envoyées au fur et à mesure que vous remplissez les champs, sans autre intervention de l'utilisateur. 
* Pour cela, il vous faudra donc du HTML (et du CSS pour que ce soit joli), du javascript (et l'objet [XMLHttpRequest](https://openclassrooms.com/courses/dynamisez-vos-sites-web-avec-javascript/xmlhttprequest-1)), maîtriser le DOM et connaître XML.

#### XML ?!

* XML reprend le même objectif que celui qu'on a vu pour JSON : stocker des données dans un fichier. Sauf qu'il utilise pour cela une syntaxe bien précise, avec notamment des balises (comme HTML). Ca donne quelque chose comme ça (en l'indentant, ce sera tout de suite plus lisible...) : 

      `<?xml version="1.0"?>`
       `<contact-info>`
       `<name>Tanmay Patil</name>`
       `<company>TutorialsPoint</company>`
       `<phone>(011) 123-4567</phone>`
      `</contact-info>`

#### OK mais comment ça marche? 
* [JSON/AJAX/jQuery](http://www.alsacreations.com/article/lire/1161-json-ajax-jquery-jsonp-getjson.html)
* [La doc qui va bien](http://api.jquery.com/jquery.ajax/)

#### Des liens pour mieux comprendre
* [La page wikipedia](https://fr.wikipedia.org/wiki/Ajax_(informatique))
* [Soudain, tout devient plus clair](https://developer.mozilla.org/fr/docs/AJAX/Premiers_pas)
* [XML sur Openclassroom](https://openclassrooms.com/courses/structurez-vos-donnees-avec-xml/qu-est-ce-que-le-xml)
* [XML en détail](https://www.w3.org/XML/)
* [Une petite présentation d'Ajax](http://boulogne.simplon.co/wp-content/uploads/2016/02/Tutoriel-JQuery-Ajax-Introduction.pdf)

#### Exercice

##### Le formulaire client
Créer  un fichier JSON  contenant  des  informations  sur  un client (nom, prénom, âge, profession, email, téléphone etc...) 
Créer une liste déroulante avec les noms des clients de la base et  lorsque  que  vous  sélectionnez  un  client,  l'ensemble de ses  informations apparaissent plus bas avec AJAX.
 
# Persistance des données avec Node.JS

## Mardi et mercredi

### Projet
Ce projet va vous permettre d'explorer la sauvegarde de données depuis une application écrite en javascript, exécutée par nodeJs et ce en utilisant 2 bases de données différentes. 

Chaque groupe sera composé d'un scrum master (pour rappel il n'est pas question de chef de projet)

Si besoin relire le lien que je vous ai mis la semaine dernière pour le bon déroulement des itérations et sur le rôle important d'utiliser cette méthode pour les projets de groupe. 

Vous avez à votre disposition, pour ceux qui veulent du visuel, post-it et stylos (nous enlèverons si besoin les tableaux au mur), et pour ceux qui préfèrent gérer via Trello le peuvent aussi. Décision à prendre en groupe bien évidemment.

### Par groupe : voir la configuration plus haut
Groupe 1 : Mysql
Groupe 2 : MongoDb
Groupe 3 : Mysql
Groupe 4 : MongoDB
Groupe 5 : MongoDB

## Réalisations attendues

Réaliser un applicatif node qui permet de gérer un blog :

* Ajouter/supprimer un post pour un utilisateur, 
* Ajouter/supprimer un commentaire sur un post.
* Afficher la liste des posts d’un utilisateur.

## Prérequis
* Node dernière version installée avec npx/npm/yarn 
* Des instances de serveur Mysql et MongoDb
* Une interface graphique utilisateur pour chaque BDD ou avec vos petits doigts en ligne de commande.

## Objectifs
* Acquérir le savoir pour interagir avec une BDD depuis un serveur Node. 
* Renforcer la connaissance des systèmes de persistances disponibles en travaillant sur Mysql, et MongoDb.

## Contexte
Une application doit être capable de fournir le dernier état connu du système après un redémarrage.

## Intention
Etre capable de persister des données depuis un applicatif Node.

## Critères de réussite
* Le projet est bien présent dans un repo github dont le lien est fourni par l’apprenant. 
* Les différents commits réalisés correspondent bien aux différentes étapes du projet. 
* Le README comporte le quick start du projet qui détaille l'installation et la prise en main de l’applicatif.
* Je peux ajouter et supprimer un post.
* Je peux ajouter un commentaire sur un post.
* Je peux voir la liste des posts d’un utlisateur.
* Les modèles de conception des bases sont présents dans le github.
* Le Kaban réflète bien le déroulement du projet
* Le journal de bord est bien incrémenté chaque jour.

#### Quelques ressources tutos et autres

[Débuter avec Mongodb](https://zestedesavoir.com/tutoriels/312/debuter-avec-mongodb-pour-node-js/)

[Accès mysql avec node](http://www.developper-jeux-video.com/acces-mysql-nodejs/)

[Un récap sur Nodejs](https://doc.ubuntu-fr.org/nodejs)

_Conseil :_ Prenez le temps d'explorer les sites officiels, de comprendre comment ils sont organisés et où trouver la bonne information. Pourquoi ? Parce que c'est souvent La meilleure source d'information.

* [npmjs.com](https://www.npmjs.com/) pour trouver les librairies nodejs dont vous allez avoir besoin.
* [la doc de npm](https://docs.npmjs.com/) pour bien comprendre comment bien utiliser npm.
* [mongodb.com](https://www.mongodb.com/) le site officiel de mongodb. Vous y trouverez tout ce qu'il faut pour prendre en main mongo à condition de savoir chercher 
* [la doc officielle mysql](https://dev.mysql.com/doc/refman/5.7/en/)
* [sql data manipulation syntax](https://dev.mysql.com/doc/refman/5.7/en/sql-syntax-data-manipulation.html)

## Mercredi

## Jeudi

### Développer un nombre
* Rédigez une fonction expandedForm qui écrive un nombre sous sa forme développée.
* **Exemple **: 

        expandedForm(12); // Should return '10 + 2*1'
        expandedForm(42); // Should return '4*10 + 2*1'
        expandedForm(70304); // Should return '7*10000 + 3*100 + 4*1'

```
J'ai un chat et un chien que j'ai eu en même temps ils s'appellent : kitten et Puppy.
C'était il y a quelques humanYears.
Retourner leur âge respectif tel que : [humanYears,catYears,dogYears] 

_NOTES:_

humanYears >= 1

*Equivalence des années pour le chat :*

* 15 années de chat pour la première année humaine
* +9 années de chat pour la seconde année humaine
* +4 année de chat pour chaque année humaine suivante.

*Equivalence des années pour le chien :*

* 15 années chien pour la première année humaine
* +9 années chien pour la seconde année humaine
* +5 années chien pour chaque année humaine suivante.
``` 
```
J'ai un chat et un chien qui s'appellent Kitten et Puppy.

J'ai oublié à quel moment je les ai eus mais je connais leurs âges respectifs 
en année de chat et en année de chien.

Trouver depuis combien de temps je possède Kitten et Putty. A retourner sous forme de liste [ownedCat, ownedDog]

NOTES:
Voir les équivalences utilisées sur l'exercice précédent.
Les résultats doivent être arrondis.
```

## Vendredi

#### Développez votre Pomodoro.

![Screencap](https://camo.githubusercontent.com/c95df0dc2e865b83bc11ff68c99b1eb6cf032337/68747470733a2f2f7777772e657665726e6f74652e636f6d2f6c2f41414534657048486234564f3636514a75682d656b684e43647155722d7065454a6f4d422f696d6167652e706e67)
* décider de la tâche à effectuer ;
* démarrer le minuteur (25 minutes) ;
* travailler sur la tâche jusqu'à ce que le minuteur sonne et la noter comme faite ;
* prendre une courte pause (5 minutes) ;
* tous les quatre pomodori prendre une pause un peu plus longue (15-20 minutes).

### Quelques liens

* [S'améliorer avec Js](http://developer.telerik.com/featured/leveling-up-your-javascript/)
* [Un peu de veille](http://www.scoop.it/u/thao-phan-dinh)
* [Ce qu'il vous faut pour gérer les dates](https://momentjs.com)  



## Récap des exercices à rendre dimanche avant minuit : 

* Le blog
* Le formulaire client
* Développez un nombre
* Les deux exos sur les chats et chiens
* Le pomodoro

### Lundi chaque groupe présentera aux autres leur travail réalisé.

Bonne semaine à toutes et tous.