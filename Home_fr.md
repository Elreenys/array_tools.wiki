# Bienvenue sur la page wiki française d'array tools!

![](images/array_tools-intro.jpg)

# Sommaire :

#### [Introduction](#-introduction)  
> - Qu'est-ce qu'array tools ?  
> - Pourquoi utiliser cet addon, Blender a déjà un modificateur ?
#### [1- Installation](#1--installation)
#### [2 - Comment l'utiliser ?](#2--comment-l'utiliser-?)  
> - Ajoutez ou enlevez  des éléments
> - Changez pour duplicata ou copie
> - Mixez les tranformations
#### [3 - Translation](#3--translation)
#### [4 - Changement d'échelle](#4--changement-d'échelle)
#### [5 - Rotation](#5--rotation)  
> - Ajoutez un pivot
#### [6 - Options](#6--options)
##### [6.1 Les rangées](##6.1--les-rangées)  
> - Variation
##### [6.2 L'aléatoire](##6.2--l'aléatoire)
#### [7 - Exemples](#7--exemples)
#### [8 - Dépannage](#8--Dépannage)

---
# Introduction
## Qu'est ce qu'array tools ?
Array tools est un addon pour Blender 2.80+ pour créer des séries d'objets avec des options d'aléatoire. Mixez translation, changement d'échelle et rotation dans n'importe quelle direction.

## Pourquoi utiliser cet addon, Blender a déjà un modificateur ?
C'est vrai mais pour la rotation, le modificateur n'est pas pratique. Avez-vous déjà essayer de créer un escalier en spirale?
De plus, il n'y a aucun moyen d'utiliser le chanement d'échelle avec.

---
# 1- Installation
(supprimez toute version précédente)
* téléchargez les fichiers (download zip)
* dans Blender, allez dans éditer > préférences... > add-ons > install... et sélectionnez le fichier zippé
* cochez array_tools pour l'activer

---
# 2- Comment l'utiliser ?
* Dans le mode objet, sélectionnez l'objet de référence.
* Sur le panneau latéral de droite, recherchez l'onglet ArrayTools

L'addon ressemble à l'image ci-dessous au tout début.

![](images/array_start.jpg)

_Note : l'onglet apparaîtra uniquement en mode objet et avec un objet de sélectionné._

* cliquez sur le bouton start

A partir d'ici, les utilisateurs ont de nombreuses options.

![](images/array_parts.jpg)
**Avertissement : veuillez ne pas utiliser l'annulation (undo) lorsque vous jouez avec les paramètres.**

## Ajoutez ou enlevez  des éléments ![](images/array_tools-count.jpg)

Augmentez (ou diminuez si le compte est supérieur à deux : original + sa copie) le nombre d'objets.

>Si vous avez besoin de 10 copies, cliquez sur la flèche de droite ou cliquez et tapez 11 dans "count". Comme vous l'aurez remarqué, la référence compte comme un élément.

Note : la position du nouvel objet dépends du dernier mode utilisé (décalage ou global).

## Changez pour duplicata ou copie ![](images/array_tools-copy.jpg)

Par défaut, une copie est une réplique ou une copie liée. Cochez cette case si vous voulez seulement des copies de votre objet.

## Mixez les tranformations
A n'importe quel moment, les valeurs des transformations peuvent être modifiées.

---
# 3- Translation
## Modifiez le décalage (offset) ou la  translation globale
La translation est la transformation par défaut. Choisissez entre décalage ou translation global selon vos besoins.

L'offset est la distance entre chaque élément. Tandis que global est la distance entre la référence et le dernier élément.
Chaque fois que l'un des deux est modifié, l'autre est mis à jour.

![](images/array_tools-tr.jpg)

>Exemples:  
>Au début, le compte est à 2 : la référence et une copie. Ce qui veut dire que l'offset et la translation globale représente la même distance.
>
>Avec un autre exemple, changez l'offset sur l'axe x à 3 mètres et ajoutez un élément (count passe à 3). La nouvelle copie est donc à 3 mètres  de la première sur l'axe x. Global se met à jour à 6 mètres sur l'axe x.
>
>Encore un exemple, changez le x global à 10 mètres et ajoutez un autre élément (count est à 4). Le dernier élément créé est à 10 mètres de sa référence. Et l'offset est mis à jour.

_Note : la distance globale peut être utile lors de la création d'escaliers lorsque vous connaissez la longueur et la hauteur._

---
# 4- Changement d'échelle
## Modifiez le décalage ou le changement d'échelle global  
Tout comme la translation, vous avez le choix entre le décalage ou le changement d'échelle global.

![](images/array_tools-sc.jpg)

l'offset est l'échelle de la première copie et global, l'échelle de la dernière.
La valeur par défaut est 100 %, contrairement  à Bender qui lui est à 1.
En dessous de 100 % l'objet sera plus petit et plus grand au dessus.

>Ca signifie que si l'offset sur x est à 80 % et qu'il y a 3 copies (count est donc à 4 n'oubliez pas). L'échelle sur x de la première copie sera à 80 %, la seconde à 60 % et la dernière à 40 %. Puisque la dernière est à 40 %, l'échelle globale sur x sera également à 40 %.


_Notez qu'avec de nombreuses copies, l'échelle peut être négative._

---
# 5- Rotation
## Modifiez le décalage ou la rotation globale
Dans la partie rotation, l'offset correspond à l'angle formé par l'origine de l'objet référence, le pivot et l'origine de la première copie.

![](images/array_tools-rot.jpg)

Tandis que la rotation globale est l'angle formé par l'origine de l'objet référence, le pivot et la dernière copie.

Utilisez un des trois boutons pour une rotation à 360°.

## Ajoutez un pivot
![](images/array_tools-pivot.jpg)

L'utilisateur peut ajouter un pivot. S'il ne le fait pas, c'est l'origine de la référence qui sera utilisé à la place (évitez les copies comme pivot).

---
# 6- Options
Les options contiennent les rangées et l'aléatoire.
## 6.1- Les rangées
Les options des rangées ressemble à ça.

![](images/array_rows.jpg)

Le compte (count) est le même que celui tout en haut de l'addon et donne le nombre d'objets en _colonne_ et la rangée (row) indique le nombre d'éléments en _ligne_.

Translation, changement d'échelle et rotation peuvent être mélangés comme les autres transformations mais celles-ci n'affectent que les rangées.

Dans le bas, le total et le nombre d'éléments de la rangée courante sont affichés.

### Variation
![](images/array_variation.jpg)

La variation est une partie spéciale des options des rangées puisqu'il vous donne la possibilité de varier le nombre d'élements dans une rangée entre -5 à +5 éléments.

Comme une illustration est toujours préférable à une longue explication, voici un exemple de variation de -1.

![](images/array_variation_left.jpg)

_Note : soyez prudent avec la variation, le nombre d'objets croit très vite._

Puisque les rangées n'ont pas toutes la même taille, vous pouvez changer leur alignement : à gauche (left), au centre (center) et à droite (right).

Voici le même exemple mais avec un alignement au centre.

![](images/array_variation_center.jpg)

Et avec l'alignement à droite.

![](images/array_variation_right.jpg)

## 6.2- L'aléatoire
### Ajoutez de l'aléatoire
Deux modes sont disponibles en aléatoire.

- un mode simple pour tous les axes.

![](images/array_random_simp.jpg)

Cochez les cases pour ajouter translation, échelle, et / ou rotation et changez les valeurs. Puis modifiez la graine (seed).

- un mode avancé pour plus de précision.

![](images/array_random_adv.jpg)

Utilisez les boutons remplir (fill) pour remplir les champs avec des valeurs aléatoires. N'oubliez pas de cocher les transformations à inclure dans l'aléatoire.

## A la fin
Lorsque tous les réglages sont prêts, cliquez sur le bouton "done!" pour confirmer ou annuler vos choix avec le bouton "cancel".


Amusez-vous !

---
# 7- Exemples
Comme conlusion voici quelques exemples de ce que vous pouvez créer. (tous les exemples ont été réalisé avec la scène par défaut de Blender)

![](images/array_example1.jpg)
![](images/array_example2.jpg)
![](images/array_example3.jpg)
![](images/array_example4.jpg)
![](images/array_example5.jpg)
![](images/array_example6.jpg)
![](images/array_example7.jpg)

---
# 8- Dépannage
#### L'onglet a disparu, que faire ?
Cliquez simplement sur n'importe quel objet de la scène. Le nom de l'objet de référence est stocké au moment où vous avez cliqué sur le bouton start. Alors pas d'inquiétude, continuez à vous amuser avec l'addon.

#### J'ai trouvé une erreur, où puis-je la reporter ?
Vous pouvez reporter [ici](http://github.com/Elreenys/array_tools/issues) ou laissez un commentaire sur le site de [blenderartists.](https://blenderartists.org/t/array-tools-all-in-one-for-translation-scale-and-rotation-array/1170295/70)
