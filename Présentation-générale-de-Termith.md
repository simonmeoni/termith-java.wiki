# Objectif
Termith est une application écrit en java qui est constitué de deux chaînes de traitements :  

## chaîne d'extraction terminologique
le but est d'extraire la terminologie d'un corpus au format tei/xml et de reporter l'ensemble de ces résultats en enrichissant les fichiers en entrée. l'enrichissement consiste à annoter les fichiers d'entrée au format tei/standOff.

## la chaîne de désambiguisation automatique
le principe est de désambiguiser automatiquement les occurrences de termes se trouvant dans un corpus au format tei/xml/standOff. En d'autres termes, il s'agit de décider si une occurences de termes présente dans un fichier est un terme valide ou non-valide. La désambiguisation est basée sur un algorithme probabiliste de calcul de spécificité.

Cette méthode à besoin d'un corpus d'apprentissage annoté manuellement : il permet de créer un ensemble de profile lexicale pour les entrée terminologique du corpus.
A l'aide de l'apprentissage réalisé, le corpus d'évaluation sera désambiguisé   