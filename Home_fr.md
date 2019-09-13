# Bienvenue sur la page wiki française d'array tools!
[[images/array_tools-intro.jpg]]

### Qu'est ce qu'array tools ?
Array tools est un addon pour Blender 2.80+ pour créer des séries d'objets avec des options d'aléatoire. Mixez translation, changement d'échelle et rotation dans n'importe quelle direction.

### Pourquoi utiliser cet addon, Blender a déjà un modificateur ?
C'est vrai mais pour la rotation, le modificateur n'est pas pratique. Avez-vous déjà essayer de créer un escalier en spirale? De plus, il n'y a aucun moyen d'utiliser le changement d'échelle avec.


### Comment installer l'addon ?
(supprimer la version précédente )
* téléchargez les fichiers (download zip)
* dans Blender, allez dans éditer > préférences... > add-ons > install... et sélectionner le fichier zipppé
* cochez array_tools pour l'activer


### Comment l'utiliser ?
* Dans le mode objet, sélectionnez l'object de référence
* Sur le panneau latéral de droite, recherchez l'onglet ArrayTools
* cliquez sur le bouton start
[[images/array_tools-start.jpg]]

A partir d'ici, les utilisateurs ont plusieurs options :

[[images/array_tools-parts.jpg]]

### Augmentez (ou diminuez si le compte est supérieur à deux : original + sa copie) le nombre d'objets
[[images/array_tools-count.jpg]]

Note : la position d'un nouvel objet dépend du dernier mode utilisé (offset ou global). 

### Changez pour duplicata ou copie
[[images/array_tools-copy.jpg]]
Cochez cette case si vous voulez seulement des copies de votre objet

### Changez le décalage (offset) ou la translation globale
[[images/array_tools-tr.jpg]]

L'offset est la distance entre chaque élément.
Global est la distance entre la référence et le dernier élément.
Changez en un et l'autre se mettra à jour.

### Ajoutez un pivot
[[images/array_tools-pivot.jpg]]

Sélectionnez n'importe quel élément pour être utilisé comme pivot (éviter les copies).

### Changez le décalage (offset) ou le changement d'échelle global
[[images/array_tools-sc.jpg]]

L'offset est l'échelle de la première copie.
Global est l'échelle de la dernière copie.

### Changez le décalage (offset) ou la rotation globale
[[images/array_tools-rot.jpg]]
Utilisez un des trois boutons pour une rotation à 360°.
Offset est la rotation de la première copie.
Global est la rotation de la dernière copie.

Note : si aucun pivot n'est sélectionné, l'origine des objets est utilisé à la place.

### Ajoutez de l'aléatoire
Utilisez le mode simple pour ajouter de l'aléatoire sur tous les axes.

[[images/array_tools_op_simp.jpg]]

Ou le mode advancé.

[[images/array_tools-op-adv.jpg]]

N'oubliez pas de cliquez sur le bouton "done!" pour valider vos choix.
