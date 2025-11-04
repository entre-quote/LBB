---
title: guide-utilisation
media_order: 'home.png,liste-pages.png,login.png,niveau-0.png,pages.png,niveau0.png,niveau1.png,guide-lbb.pdf,plus-moins.jpg,onglet.png,outils.png,outils-annuler.jpg,outils-barrer.jpg,outils-citation.jpg,outils-code.jpg,outils-fullscreen.jpg,outils-gras.jpg,outils-image.jpg,outils-italique.jpg,outils-lien.jpg,outils-liste-numero.jpg,outils-liste-puce.jpg,outils-restaurer.jpg,outils-separateur.jpg,outils-titres.jpg,outils-youtube.jpg,vimeo.jpg'
published: false
routable: true
---

# Notice d'utilisation du site labullebleue.fr
Mise en ligne : septembre 2019 / Mise à jour de la notice : juin 2020 / Ajouts Stéphanie en fin de document
**Sommaire**
- Présentation Grav
  CMS / Se connecter / Interface générale / Edition des contenus / Champs de contenu / Particularités

- Gestion des pages normales
  - Création d'une page
  - Création d'un bloc 100%
  - Création d'un bloc 2 colonnes
  - Ajout d'un bloc dans une colonne
  - Édition d'un contenu existant
  - Réorganisation

- Gestion de la page d'accueil
  - Présentation
  - Les blocs
  - Les limites

- Gestion d'un événement
  - Voir gestion des pages

- Gestion de l'agenda
  - Ajout d'une entrée


## Présentation générale de Grav
**CMS**
Grav est un système de gestion de contenu sans base de données. 
Toutes les pages et contenus sont stockés dans des dossiers. Cela évite l'attaque d'une base de données et simplifie la sauvegarde.
L'administration nécessite par contre d'avoir un serveur PHP fonctionnel et à jour.
Site de référence : [https://getgrav.org/](https://getgrav.org/)
**Se connecter**
Se rendre sur l'adresse [https://labullebleue.fr/admin](https://labullebleue.fr/admin)
![](login.png)
Remplir les identifiants fournis 
__Username__ : labullebleue

**L'interface générale**
_La page d'accueil de l'administration_
![](home.png)
Dans la partie principale, un module de suivi des mises à jour, un module de statistiques assez peu détaillé et un suivi des dernières pages modifiées.
La barre de gauche est présente sur toutes les pages.
Le bouton qui va être le plus utile est 
![](pages.png)
_La liste des pages_
![](liste-pages.png)
On voit ici les différents niveau de contenu. 
En bleu au niveau 0, il s'agit des pages présentes dans le menu. Au niveau 1, il s'agit des sous-menus.
En gris, il s'agit des pages accessibles mais non visibles dans le menu.
Tout ce qui est en violet sont des blocs de contenu que nous allons détailler plus loin.
Pour afficher et cacher les blocs et sous-blocs, il faut cliquer sur le bouton "+" ou "-" à côté du nom de la page 
![](plus-moins.jpg)
Niveau 0
![](niveau0.png)
Niveau 1
![](niveau1.png)
Blocs et leurs contenus
__Illustration à ajouter avec du contenu définitif__
Pour éditer une page ou un bloc, il faut cliquer sur son nom
L'organisation Page > blocs > contenus fonctionne pour la majorité des pages. 
Il y a des spécificités pour la page d'accueil et la page d'Agenda qui seront détaillés plus loin.

_Edition des contenus_
L'affichage de l'édition des contenus est globalement la même pour tous les types de contenu.
Certaines fonctionnalités sont rajoutés pour certains types de contenus, cela sera détaillé plus tard.
![](onglet.png)
- L'onglet principal est le 1er à gauche.
C'est ici que le contenu texte et média sera ajouté.
- "Options" permet, par exemple, de spécifier des dates de mise en ligne ou désaffichage.
- L'onglet "Avancé" contient plein d'options, beaucoup ne sont pas utiles dans le cadre du site de La Bulle Bleue. 
Une des plus utiles est de changer l'ordre des différents contenus.

### Description de l'interface de saisie de contenu
![](outils.png)
__Liste des icones et leur signification :__ 
- ![](outils-annuler.jpg) Annuler la dernière opération
- ![](outils-annuler.jpg) Restaurer la dernière opération
- ![](outils-titres.jpg) Choisir un niveau de titre (chaque niveau à un style dédié de taille et de graisse). `H1` est un titre de niveau 1, etc.
- ![](outils-gras.jpg) Passer le texte sélectionné en gras
- ![](outils-italique.jpg) Passer le texte sélectionné en italique
- ![](outils-barrer.jpg) Barrer le texte sélectionné
- ![](outils-separateur.jpg) Insérer un séparateur (non actif sur ce site)
- ![](outils-lien.jpg) Insérer un lien 
- ![](outils-image.jpg) Insérer une image externe au site (exemple : http://monsite.fr/monimage.jpg)
- ![](outils-citation.jpg) Ajouter un bloc citation. Dans le cas de La Bulle Bleue, cela permet d'afficher du texte plus petit
- ![](outils-liste-puce.jpg) Ajouter un liste à puce
- ![](outils-liste-numero.jpg) Ajouter une liste ordonnée
- ![](vimeo.jpg) Ajoute une vidéo Vimeo
- ![](outils-youtube.jpg) Ajouter une vidéo YouTube

Tout à droite on peut passer de l'affichage "code" à celui de rendu (ne respecte pas le style propre au site mais donne une indication).
Il est possible aussi de mettre l'éditeur en pleine largeur pour ne pas être distrait par ce qu'il y a autour.

__Gestion des médias__

![IMAGE]()
Chaque page ou bloc a ses médias propres. Si une image doit être utilisée à 2 endroits, il faut l'insérer dans les 2 endroits.
L'ajout se fait soit par glisser/déposer soit par clique.
On peut ajouter des images ou des fichiers PDF.
```
Ce champs n'apparait qu'une fois la page enregistrée une 1ère fois.
```
L'utilisation de ces médias sera détaillée dans chaque type de page.

__Résumé de la taille des images :__
- Accueil : 840px x hauteur variable
- plein largeur : 1000px x hauteur variable
- bloc de gauche / bloc de droite (même largeur sur petit écran) : 680px x hauteur variable
- Agenda : 620px x 800px

===
## Gestion des pages normales
Il s'agit ici de gérer le contenu des pages de contenu normales, principalement pour les remplir.

### Le bouton "Ajouter"
Dans la barre d'outils principale, se trouve, sur toutes les pages, un bouton "Ajouter" 
![IMAGE]()
Ce bouton permettra de faire les actions nécessaire pour la création du contenu.
Il est composé de 2 parties : 
- le bouton "+ Ajouter"
- une flèche descendante.
La première partie permet de créer des pages pour l'agenda et les événements.
La seconde sera utile pour ajouter des blocs.

**Voici de manière plus concrète le fonctionnement de ces blocs.**

### Création d'un bloc "pleine largeur"

- Utiliser la flèche du bouton "Ajouter", choisir "Ajouter un contenu modulaire".
- Nom de la page : Il faut lui donner un nom, de préférence un permettant de savoir quel va être le contenu du bloc.
- Le nom du dossier se remplira automatiquement. Il faut seulement vérifier qu'il ne contient pas d'accent, d'espace ou de caractère spécial.

- Page : c'est la partie qui nécessite le plus d'attention. Il faut en effet choisir la page dans laquelle on veut placer le bloc. 
Pour cela il faut choisir cette page de contenu dans la liste déroulante.
L'autre option est d'éffacer au clavier le `/root` et de saisir le nom de la page. C'est là que le fait d'avoir bien nommé sa page permet de la retrouver. 
- Template modulaire : bien choisir `Pleine-largeur`.

Une fois que ce bloc est créé il faut remplir son contenu dans l'onglet "Contenu".
Le champ "titre" ne sera pas utilisé dans ce cas là. Il n'est utile que pour le retrouver dans les différentes listes de pages.
Tout le contenu sera donc dans le champs principal. 
Il est possible d'utiliser tous les boutons expliqués plus haut.

### Création d'un bloc 2 colonnes

- Utiliser la flèche du bouton "Ajouter", choisir "Ajouter un contenu modulaire".
- Nom de la page : Il faut lui donner un nom, de préférence un permettant de savoir quel va être le contenu du bloc.
- Le nom du dossier se remplira automatiquement. Il faut seulement vérifier qu'il ne contient pas d'accent, d'espace ou de caractère spécial. 
- Page : c'est la partie qui nécessite le plus d'attention. Il faut en effet choisir la page dans laquelle on veut placer le bloc. 
Pour cela il faut choisir cette page de contenu dans la liste déroulante.
L'autre option est d'éffacer au clavier le `/root` et de saisir le nom de la page. C'est là que le fait d'avoir bien nommé sa page permet de la retrouver. 
- Template modulaire : bien choisir `2-colonnes`.

Le contenu ajouté dans ce bloc ne s'affichera pas, il va falloir créer un sous-bloc appelé `Bloc-colonne`.

### En cas d'erreur ou besoin de modification

Si une fois que vous avez créer votre bloc, il n'est pas au bon endroit, pas avec le bon nom de dossier, il est possible de changer cela. 
Pour cela, il faut se rendre dans l'onglet `Avancé`. Dans la section "Paramètres" se trouve les mêmes informations que lors de la création. 
Vous pouvez ainsi changer le nom du dossier et dans la ligne "parent" revient la même liste déroulante.

### Ajout d'un bloc dans une colonne

Une fois que le bloc `2-colonnes` est créé, il est possible d'ajouter un nombre illimité de sous-bloc.

- Utiliser la flèche du bouton "Ajouter", choisir "Ajouter un contenu modulaire".
- Nom de la page : Il faut lui donner un nom, de préférence un permettant de savoir quel va être le contenu du bloc.
- Le nom du dossier se remplira automatiquement. Il faut seulement vérifier qu'il ne contient pas d'accent, d'espace ou de caractère spécial. 
- Page : c'est la partie qui nécessite le plus d'attention. Il faut en effet choisir la page dans laquelle on veut placer le bloc. 
Pour cela il faut choisir cette page de contenu dans la liste déroulante.
L'autre option est d'éffacer au clavier le `/root` et de saisir le nom de la page. C'est là que le fait d'avoir bien nommé sa page permet de la retrouver. 
- Template modulaire : bien choisir `Bloc-colonne`.

Une fois que ce bloc est créé il faut remplir son contenu dans l'onglet "Contenu".
Le champ "titre" ne sera pas utilisé dans ce cas là. Il n'est utile que pour le retrouver dans les différentes listes de pages.
Tout le contenu sera donc dans le champs principal. 
Il est possible d'utiliser tous les boutons expliqués plus haut.

### Édition d'un contenu existant
À partir de l'arborescence, il est possible d'accéder à tous les blocs et d'éditer le contenu de la même façon dont il a été rempli.

### Réorganisation
Dans l'onglet "Avancé", il y a une partie "Ordre".
Afin de changer l'ordre, il faut que tous les blocs aient le "Préfixe numérique de dossier" activé.
Il est ensuite possible de déplacer les pages placées dans "Pages triables".

## Gestion de la page d'accueil

### Présentation
Le contenu de la page d'accueil est géré dans des blocs contenus dans la page appelée "Accueil".
Le contenu présent dans la page "Accueil" en tant que tel ne sera pas affiché.

### Ajouter du contenu
- Utiliser la flèche du bouton "Ajouter", choisir "Ajouter un contenu modulaire".
- Nom de la page : Il faut lui donner un nom, de préférence un permettant de savoir quel va être le contenu du bloc.
- Le nom du dossier se remplira automatiquement. Il faut seulement vérifier qu'il ne contient pas d'accent, d'espace ou de caractère spécial. 
- Page : prendre garde à bien choisir "Accueil" dans la liste déroulante. 
- Template modulaire : bien choisir `Bloc-accueil`.

Dans la partie juste dessous, nous verrons comment remplir en fonction de ce que l'on veut afficher.

### Les blocs
Les blocs de l'accueil sont particuliers, en plus du contenu, il y a des champs supplémentaires à remplir :

* Titre : pour ces blocs, le titre s'affiche.

* Type de bloc 
  * Avec contour : bloc sur fond blanc avec contour bleu
  * Avec image : bloc avec image comme fond
  * Avec fond : bloc avec fond bleu et texte blanc

Il s'agit d'une option d'affichage déterminante dans l'affichage des contenus suivant.
Par défaut, il s'agit d'un bloc avec contour.

Les champs suivants sont facultatifs et gérés par des cases à cocher.

* Sous-titre : il s'agit du titre sous le titre du bloc
* Date : elle s'affiche au dessus du titre du bloc
* Lien vers la page : 
  * dans le cas d'un type bloc "avec image", le lien sera actif sur tout le bloc
  * pour les autres types, si le lien est rempli cela affichera le texte "Lire la suite" à la fin du bloc
* Valeur de la pastille : texte qui apparait seulement sur les blocs de type "avec image". À limiter.

## Gestion des événements

Tous les événements sont stockés en tant que sous-page de la page "Evenements". Le contenu de cette page ne s'affichera pas.

### Ajouter un événement

- Utiliser directement le  bouton "Ajouter".
- Nom de la page : le nom de l'événement.
- Le nom du dossier se remplira automatiquement. Il faut seulement vérifier qu'il ne contient pas d'accent, d'espace ou de caractère spécial. Il s'agira du nom qui apparaitra dans la barre d'adresse du site après labullebleue.fr
- Page : prendre garde à bien choisir `Evenements` dans la liste déroulante. 
- Template de page : choisir `Evenement`.
- Visible : laisser en `Auto`.

Le contenu de cette page ne s'affichera pas, il faudra ajouter des blocs soit `Pleine-largeur` ou `2-colonnes`comme expliqué ci-dessus.


### Archiver un événement 

## Gestion de l'agenda

**/!\ Avant d'ajouter une entrée dans l'agenda, il faut que l'événement soit créé.**

### Ajout d'une entrée

- Utiliser la flèche du bouton "Ajouter", choisir "Ajouter un contenu modulaire".
- Nom de la page : le nom de l'événement.
- Le nom du dossier se remplira automatiquement. Il faut seulement vérifier qu'il ne contient pas d'accent, d'espace ou de caractère spécial. 
- Page : prendre garde à bien choisir la bonne saison dans la liste déroulante. 
- Template modulaire : choisir `agenda-item`.

Comme pour les blocs de la page d'accueil, il y a des champs supplémentaires à ajouter :
* Une image de 620 pixels de largeur par 800 pixels de hauteur à mettre dans la partie "Media"
* Date : afficher la ou les dates de l'événement, s'affichera au dessus du titre
* Artiste : le/la/les artistes, s'affichera sous le titre
* Genre : s'affichera sous l'artiste
* Lien vers la page : à choisir dans la liste déroulante, dans les sous-pages d'`Evenements`
* Valeur de la pastille : champs facultatif pour mettre en avant une information

AJOUTS DE STEPHANIE CI DESSOUS
## Images et liens 
### Insérer le lien d'un pdf sur une image
Insérer le lien d'un pdf sur une image :  
d'abord insérer l'image classiquement, ça te génère 
![](ton-image.jpg)
Ensuite pour avoir l'adresse du pdf il faut l'insérer, ça te donne un truc du genre :
[ton-fichier.pdf](ton-fichier.pdf)
il faut remplacer ce qu'il y a entre crochet "[]" par le code de ton image "![](ton-image.jpg)"
Le code final c'est :
[![](ton-image.jpg)](ton-fichier.pdf)
### Résumé de la taille des images
-  Accueil : 840px x hauteur variable
- plein largeur : 1000px x hauteur variable
- bloc de gauche / bloc de droite (même largeur sur petit écran) : 680px x hauteur variable
- Agenda : 620px x 800px

### BLOC type SPECTACLE
H3 DATE ET LIEU
H1 titre spectacle
H5 GENRE 
H4 compagnie 
