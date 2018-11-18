# Unbuntu, Nodes.js, Express, POO et JSON, Veille techno.

## Entretiens individuels : Florent (les2), Lucas, Rachel et Joris.

sur ces entretiens, nous faisons un bilan sur votre 

[assuidité](https://www.larousse.fr/dictionnaires/francais/assiduit%C3%A9/5819)

Sachez également que vous allez avoir un test d'évaluation sur vos acquis depuis que vous avez commencé : la semaine prochaine ou la suivante. 




# Lundi 

## Premiers pas avec la ligne de commande

* [Interface système](https://fr.wikipedia.org/wiki/Interface_système)
* [Les lignes de commandes Unix](https://www.youtube.com/watch?v=Mzc7XS1LjrQ)
* [Codecademy](https://www.codecademy.com/learn/learn-the-command-line)
* [Les commandes de base de Linux](http://www.lmd.jussieu.fr/~flott/polytechnique/mec583_08/linux_vi_f77.pdf)

### Installer un programme

* Depuis un dépôt APT
Par exemple : VLC

sudo apt-get install vlc

[Documentation apt-get](https://doc.ubuntu-fr.org/apt-get)


* Depuis un paquet Debian.deb
Par exemple SublimText (ou autre éditeur de texte)

sudo dpkg -i ./Downloads/sublime-text_build-3114_amd64.de

[Documentation dpkg](https://doc.ubuntu-fr.org/dpkg)
 
### Présentation des méthodes agiles

[Comment bien travailler en Agile](https://docs.google.com/presentation/d/19lDHdIFVB5VD34tKpjO_hP8-I2s6hwz2mTw4rx802CQ/edit#slide=id.ge353e23f3_0_114)

#### Il est vivement recommandé d'appliquer ces méthodes sur vos prochains travaux de groupe

# Mardi
## Nodes.js

### Objectifs

* Comprendre ce que c'est et l'utiliser
* Découvrir des modules indispensables
* Commencer à découvrir le back avec JS

### Objectifs bonus

Créer un compte sur codingame et envoyez-le avant dimanche minuit.
Vous devez être au moins au niveau 3.

### Découverte en autonomie

[Pourquoi utiliser Nodes.js ?](https://medium.com/the-node-js-collection/why-the-hell-would-you-use-node-js-4b053b94ab8e)

Vidéo de présentation

* https://www.youtube.com/playlist?list=PLVHlCYNvnqYqjnypg2Czw4vVjTL2gB7_e
* https://www.edx.org/course/introduction-to-nodejs-4

Tutos

* https://openclassrooms.com/courses/des-applications-ultra-rapides-avec-node-js
* https://github.com/workshopper/learnyounode
* https://codeburst.io/node-js-by-example-part-1-668376cd4f96
* https://codeburst.io/understanding-and-debugging-in-nodejs-fe6d7ab2f362
* https://codeburst.io/25-node-js-tutorials-1db3b1da0260
* https://glitch.com/edit/#!/node-beginner?path=README.md:1:0
* https://blog.risingstack.com/node-hero-tutorial-getting-started-with-node-js/
* https://github.com/azat-co/practicalnode
* http://nicholasjohnson.com/node/course/exercises/

Théorie

* https://codeburst.io/all-about-node-js-you-wanted-to-know-25f3374e0be7
* https://writingjavascript.org/development-environments/
* https://blog.risingstack.com/history-of-node-js/
* https://medium.freecodecamp.org/before-you-bury-yourself-in-packages-learn-the-node-js-runtime-itself-f9031fbd8b69

# Mercredi
Côté serveur : Express

* [Tuto Express](https://www.grafikart.fr/tutoriels/express-798)
* [Express.js guide](http://expressjsguide.com/)
* [FREE Express.js cheatsheet.](https://gumroad.com/l/NQiQ/git-874E6FB4)

#### Exercice avant dimanche minuit

Chat

Créez une application permettant à plusieurs personnes de s'échanger des messages.
Pour cela, jetez un oeil à Express et Socket.io.
En plus de chaque message, afficher le nom de l'utilisateur connecté ainsi que l'heure à laquelle le message a été ajouté.
Hébergez votre site sur Heroku pour pouvoir le tester plus facilement.

# Jeudi

### Les bases de Js

* [Au cas où, on reprend du début.](http://jstherightway.org/)

### [Json](http://json.org) (Javascript Objet Notation)

### JSON, comment ça marche?

![Jason?](http://static1.comicvine.com/uploads/original/13/135089/5440740-9779688409-39705.jpg)

Non, pas lui.🙃

 JSON est une syntaxe pour sérialiser des données. En français, ça permet de stocker des données dans un fichier qui ressemble à du texte. Ainsi, fini de caler vos données en dur dans le Js (youpi!). L'indentation est facultative mais c'est mieux quand c'est lisible. Exemple : 

        {
          "name": "test",
          "description": "Ici, on teste JSON",
          "keywords": ["JSON", "test"],
          "memo": {
            "day": "23012017",
              "lieu": "salle de formation"
          }
        }

* Dans javascript, on a même un objet spécialement pour ça : JSON (hé oui). Dans celui-ci, deux méthodes principalement vont nous intéresser : 

    * JSON.parse() : transforme du JSON en éléments lisibles par javascript.
    * JSON.stringify() : convertit depuis javascript en JSON. 

#### Quelques liens pour la forme 
* [MDN](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/JSON)
* [Avec un exemple, c'est plus simple](https://www.mkyong.com/javascript/how-to-access-json-object-in-javascript/)

### Programmation Orientée Objet : 

Définition extraite de [wikipédia](https://fr.wikipedia.org/wiki/Programmation_orientée_objet) sur la POO
>Il consiste en la définition et l'interaction de briques logicielles appelées objets ; un objet représente un concept, une idée ou toute entité du monde physique, comme une voiture, une personne ou encore une page d'un livre. Il possède une structure interne et un comportement, et il sait interagir avec ses pairs. Il s'agit donc de représenter ces objets et leurs relations ; l'interaction entre les objets via leurs relations permet de concevoir et réaliser les fonctionnalités attendues, de mieux résoudre le ou les problèmes. Dès lors, l'étape de modélisation revêt une importance majeure et nécessaire pour la POO. C'est elle qui permet de transcrire les éléments du réel sous forme virtuelle.

#### Un facteur fait sa tournée...
Vous allez découvrir la notion de POO à travers un didacticiel concret se terminant par un exercice.
La question de la POO s'aborde sur deux axes : 
- La conception : rechercher une correspondance entre les objets du monde réel (sujet de l'exercice) et les objets à créer dans le programme (le  virtuel). On parle également de design, de modélisation.
- La technique : création, manipulation des objets dans le code du langage de programmation choisi.

Le facteur fait sa tournée. Comment représenter cette problématique dans du code ?
Dans un premier temps il faut chercher à identifier les **acteurs** (tout types d'acteurs : personnes, choses, concepts...) et les *actions* qui ont une place importante dans la réalisation de sa tournée c'est à dire sans lesquelles la tâche à effectuer ne pourrait être réalisable. 
Lors de sa tournée le **facteur** *dépose* **les courriers** dans des **boîtes aux lettres**.

Commençons par modéliser un des acteurs objets découverts : la boîte aux lettres
```Javascript
let bal = {}
```
Voilà on a créé un objet en Javascript ! Mais vu d'ici il ne semble pas faire grand chose...
A quoi sert notre boîte aux lettres ?
- A y déposer du courrier
- A le stocker en attendant qu'on le retire après la dure journée de formation ! 😉 
- Et évidemment à le retirer

Comment cela se représente t-il ?

```Javascript
let bal = {
    courriers: [],
    deposerCourrier: function(courrier){...},
    retirerCourrier: function(){...}
}
```
Mais vous allez dire : "ce n'est pas du Javascript ça ??" Et bien oui et non.. Nous avons utilisé un [littéral initialisateur](https://developer.mozilla.org/fr/docs/Web/JavaScript/Reference/Opérateurs/Initialisateur_objet) au format Json
Ce qu'il faut savoir c'est qu'en Javascript il y a plusieurs façons de créer un objet. Bien que nous utiliserons principalement les initialisateurs voici comment peut également s'écrire l'exemple ci-dessus.

```Javascript
let bal = new Object();
bal.courriers = [];
bal.deposerCourrier = function(courrier){...};
bal.retirerCourrier = function(){...};
```
Vous ferez votre choix entre l'une et l'autre façon d'écrire.
Comment utilise t-on un objet ? Comment accède t-on a ses propriétés ? Comment appelle t-on ses méthodes ?
```Javascript
bal.courriers
bal.deposerCourrier(courrierx)
```
[Utiliser les objets](https://developer.mozilla.org/fr/docs/Web/JavaScript/Guide/Utiliser_les_objets). 

**Premier exercice** 👍 

Compléter le code ci-dessus  pour déposer et retirer le courrier de la boîte aux lettres.
Maintenant que nous avons modélisé notre premier objet, revenons à la conception. Le facteur doit délivrer un courrier à une adresse mais ce n'est pas la boîte aux lettres qui a une adresse, c'est l'habitation. Le **facteur** *dépose* le **courrier** dans la **boîte aux lettres** d'une **habitation** sise à une adresse.
Un nouvel objet vient d'apparaître, modélisons le :
```Javascript
let habitation = {
    adresse:"Chemin des développeurs",
    bal: {
        courriers: [],
        deposerCourrier: function(courrier){...},
        retirerCourrier: function(){...}
         }
}
```
Le problème maintenant est que si nous devons modéliser les maisons d'un village, il faudrait dupliquer 200 fois ce code en changeant l'adresse. Le développeur étant un fainéant devant l'éternel il a inventé un système pour créer plus simplement les objets à partir d'un modèle.

```Javascript
function Habitation(adresse){
    this.adresse = adresse;
    this.bal = {
        courriers: [],
        deposerCourrier: function(courrier){...},
        retirerCourrier: function(){...}
    }
}
maison1 = new Habitation("Chemin des développeurs");
maison2 = new Habitation("Route de Castelnau");
[...]
```
De cette manière lorsque l'on instancie une maison à partir du modèle **Habitation** cette maison possède une boîte aux lettres.

Maintenant que vous savez tout (ou presque) sur la POO il ne vous reste plus qu'à aider le facteur à terminer sa tournée pour DIMANCHE MINUIT ! 🥇 

#### Le plein de liens
* [Introduction sur MDN](https://developer.mozilla.org/fr/docs/Web/JavaScript/Introduction_%C3%A0_JavaScript_orient%C3%A9_objet)
* [Grafikart : POO en Js](https://www.grafikart.fr/tutoriels/javascript/poo-javascript-object-466)
* [Le chapitre POO dans Eloquent Javascript](http://fr.eloquentjavascript.net/chapter8.html)
* [POO, prototype et Js](http://sebastien-dupire.info/faire-de-la-poo-avec-javascript.html)
* [Prototypage et héritage](http://blog.xebia.fr/2013/06/10/javascript-retour-aux-bases-constructeur-prototype-et-heritage/)

### Exercices pour dimanche minuit
#### Exercice 1 : chrono
Créez une classe Chrono avec :

* une méthode start()
* une méthode pause()
* une méthode stop()
* une propriété currentTime    

* Indices : 
    * [setTimeout](https://developer.mozilla.org/fr/docs/Web/API/WindowTimers/setTimeout)
    * [setInterval](https://developer.mozilla.org/fr/docs/Web/API/WindowTimers/setInterval)
* Bonus : Mesurer le temps que met le chrono pour écouler 5 min. Même chose pour 10 min. Comment réduire l'écart entre le temps affiché et le temps réel? 

# Vendredi

Un petit dernier pour la route pour dimanche minuit : 

#### Exercice : bonjour madame la marchande
Créez une classe Produit :
* nom
* prix  

Créez une classe Panier avec :
* une méthode ajoute( produit )
* une méthode retire( produit )
* une proprieté totalHT
* une proprieté totalTTC  

**Utilisation :** ajouter ce qu'il faut à ce code de base pour qu'il fonctionne.

    var baguette = new Produit( 'Baguette', 0.85); // prix HT
    var croissant = new Produit( 'Croissant', 0.80);

    var panier = new Panier();
    panier.ajoute(baguette);
    panier.ajoute(croissant);

    console.log(panier.totalHT);
    console.log(panier.totalTTC);   

**Bonus :** reprendre cet exemple en ajoutant une classe Viennoiserie qui hérite de la classe Produit en lui ajoutant l'attribut booléen _frais_. 

### Bonne semaine à toutes et tous 💯 🙂

#### Extra Bonus 

#### Exercice  
**Diaporama sans POO**

Dans un fichier texte (JSON), décrivez une liste de photos ( titre et url), puis chargez le,
et utilisez le pour faire défiler automatiquement les photos dans une img.

**Diaporama en POO**

Même chose mais en créant des objets Diaporama
```javascript
var diaporama1 = new Diaporama("photos1.txt", "idElementImg" );
```




























