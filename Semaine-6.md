# Ajax


### Ajax
Commençons par les notions de bases

![C'est du propre](http://scrat.hellocoton.fr/img/classic/avis-ajax-5000-je-nettoie-tout-distribues-gratuitement-13137164.jpg)

* [D'habitude, sur une page web, le fonctionnement est asynchrone :](https://fr.wikipedia.org/wiki/Client-serveur) l'utilisateur clique, les infos sont envoyées par le navigateur puis traitées par le serveur web. Des infos sont renvoyées par le serveur web et affichées par le navigateur.
* Avec Ajax, des infos sont envoyées et traitées "en direct". 
* Un exemple? Sur un formulaire classique, vous remplissez les champs, cliquez sur le bouton et recevez des infos en retour (pour savoir si vous avez bien rempli le formulaire, par exemple). Avec Ajax, les infos sont envoyées au fur et à mesure que vous remplissez les champs, sans autre intervention de l'utilisateur. 
* Pour cela, il vous faudra donc du HTML (et du CSS pour que ce soit joli), du javascript (et l'objet [XMLHttpRequest](https://openclassrooms.com/courses/dynamisez-vos-sites-web-avec-javascript/xmlhttprequest-1)), maîtriser le DOM et connaître XML.

#### XML ?!
* XML reprend le même objectif que celui qu'on a vu pour JSON : stocker des données dans un fichier. Sauf qu'il utilise pour cela une syntaxe bien précise, avec notamment des balises (comme HTML). Ca donne quelque chose comme ça (en l'indentant, ce sera tout de suite plus lisible... comme HTML) : 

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

#### Développez une appli pour gérer votre Pomodoro. 
![Screencap](https://camo.githubusercontent.com/c95df0dc2e865b83bc11ff68c99b1eb6cf032337/68747470733a2f2f7777772e657665726e6f74652e636f6d2f6c2f41414534657048486234564f3636514a75682d656b684e43647155722d7065454a6f4d422f696d6167652e706e67)
* décider de la tâche à effectuer ;
* démarrer le minuteur (25 minutes) ;
* travailler sur la tâche jusqu'à ce que le minuteur sonne et la noter comme faite ;
* prendre une courte pause (5 minutes) ;
* tous les quatre pomodori prendre une pause un peu plus longue (15-20 minutes).
* Bonus : utilisez la méthode Pomodoro pour travailler sur ce projet. 


## Mercredi

### Le scope en javascript
* [JS : the good parts](http://gnab.github.io/js-workshop/#1)
* [MDN : Scope](https://developer.mozilla.org/en-US/docs/Glossary/Scope)
* [MDN : Variable](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/var)
* [MDN : Memory Management](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Memory_Management)

##### Exercice live


     # scope1.js
     var x = "hello";

     function l(){
         console.log(x);
     }
     l();

     # Que donne "node scope1.js"?

     # scope2.js
     var x = "hello";

     function l(){
         x = "bye";
         console.log(x);
     }

     l();

     # Que donne "node scope2.js"?

     # scope3.js
     var x = "hello";

     function l(){
         x = "bye";
     }

     console.log(x);
     l();
     console.log(x);

     # Que donne "node scope3.js"?

## Jeudi
: développer un nombre
* Rédigez une fonction expandedForm qui écrive un nombre sous sa forme développée.
* **Exemple **: 

        expandedForm(12); // Should return '10 + 2*1'
        expandedForm(42); // Should return '4*10 + 2*1'
        expandedForm(70304); // Should return '7*10000 + 3*100 + 4*1'   


### JSON, comment ça marche?
![Jason?](http://static1.comicvine.com/uploads/original/13/135089/5440740-9779688409-39705.jpg)
Non, pas lui.
* JSON est une syntaxe pour sérialiser des données. En français, ça permet de stocker des données dans un fichier qui ressemble à du texte. Ainsi, fini de caler vos données en dur dans le Js (youpi!). L'indentation est facultative mais c'est mieux quand c'est lisible. Exemple : 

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

* Et pour l'instant, c'est tout ce dont vous aurez besoin.  

#### Quelques liens pour la forme 
* [MDN](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/JSON)
* [Avec un exemple, c'est plus simple](https://www.mkyong.com/javascript/how-to-access-json-object-in-javascript/)

### Mise en application
**Diaporama sans POO**

Dans un fichier texte (JSON), décrivez une liste de photos ( titre et url), puis chargez le,
et utilisez le pour faire défiler automatiquement les photos dans une img.

**Diaporama en POO**

Même chose mais en créant des objets Diaporama
```javascript
var diaporama1 = new Diaporama("photos1.txt", "idElementImg" );
```

## Vendredi
### Ergonomie & accessibilité

* [8 universal web design principles](http://conversionxl.com/8-universal-web-design-principles-you-should-to-know/)
* [Loi de Fitts](http://glossaire.infowebmaster.fr/loi-de-fitts/)

[:memo: Design principles](http://www.sylvantech.com/~talin/projects/ui_design.html)

[:newspaper: In defense of eye candy](http://alistapart.com/article/indefenseofeyecandy)

##### Trends
- 1995 - 2010 : [évolution du Web Design](https://creativemarket.com/blog/2013/05/13/evolution-of-web-design)
- [20 ans de webdesign](http://blog.hubspot.com/marketing/look-back-20-years-website-design)
- [2004-2015](http://www.templatemonster.com/infographics/web-design-trends-years-2004-2014.php)
- [2010](http://www.smashingmagazine.com/2010/05/web-design-trends-2010/)
- 2017 : [Prédiction](http://www.creativebloq.com/features/10-top-ui-trends-for-2017)

##### UI Design Guidelines

- [Apple Design guidelines](https://developer.apple.com/design/)

- [Google Material Design](https://www.google.com/design/spec/material-design/introduction.html)
	- [Google Design](https://design.google.com)

- [Microsoft : Design Universal Windows App](https://dev.windows.com/fr-fr/design)
- [Saleforce Lightning Design System](https://www.lightningdesignsystem.com) : [:newspaper: Présentation](https://medium.com/salesforce-ux/salesforce-lightning-design-system-lightning-experience-everywhere-dd15400da69#.i860zxfmh)

##### Inspiration
+ [Dribbble](https://dribbble.com) : réseau social / portfolio pour designers
+ [Behance](https://www.behance.net) : réseau social / portfolio pour designers ( racheté par Adobe )

### UI, Ergonomie, UX

[:book: 52 weeks of UX ](http://52weeksofux.com/tagged/week_1)

### Un premier tour chez OpQuast (avant la certification)

[Accessibilité checklist 1](https://checklists.opquast.com/fr/accessibility-first-step/)

[Accessibilité checklist 2](https://checklists.opquast.com/fr/accessibility-second-step/)

### Et quelques liens en bonus

* [S'améliorer avec Js](http://developer.telerik.com/featured/leveling-up-your-javascript/)
* [Un peu de veille](http://www.scoop.it/u/thao-phan-dinh)
* [Ce qu'il vous faut pour gérer les dates](https://momentjs.com)  

#### Développez votre Pomodoro.

![Screencap](https://camo.githubusercontent.com/c95df0dc2e865b83bc11ff68c99b1eb6cf032337/68747470733a2f2f7777772e657665726e6f74652e636f6d2f6c2f41414534657048486234564f3636514a75682d656b684e43647155722d7065454a6f4d422f696d6167652e706e67)
* décider de la tâche à effectuer ;
* démarrer le minuteur (25 minutes) ;
* travailler sur la tâche jusqu'à ce que le minuteur sonne et la noter comme faite ;
* prendre une courte pause (5 minutes) ;
* tous les quatre pomodori prendre une pause un peu plus longue (15-20 minutes).