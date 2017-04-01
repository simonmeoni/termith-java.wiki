La désambiguïsation est une chaîne de traitements qui désambiguïse automatiquement les occurences de candidats termes présents dans les fichiers au format standOff/tei d'un corpus.
La première étape est une phase d'apprentissage consistant à construire si possible deux profils de spécificités pour chaque candidat terme du corpus : 
1. l'un des profils correspond au cas où les occurrences des candidats termes sont considéré comme terminologique par l'annotateur (en standOff les occurrences de candidats termes dans les `span` de l'élément `standOff` ont un attribut `ana` qui a une valeur égale à `DM4` ) 

2. l'un des profils correspond au cas où les occurrences des candidats termes sont considéré comme non-terminologique par l'annotateur (en standOff les occurrences de candidats termes dans les `span` de l'élément `standOff` ont un attribut `ana` qui a une valeur égale à `DM0 DM1 DM3` )

Un profil de spécificité est construit à partir des contextes autour des occurrences d'un candidat terme présent dans le corpus. La spécificité est un score qui représente l'emploie d'un mot d'un paragraphe par rapport au corpus constitué en partie de ce paragraphe. 

Les contextes d'un même candidat terme permettent ensuite de constituer une liste des pairs lemma/pos avec leur occurrences. Les occurrences permettent ensuite de calculer les spécificité des pairs lemma/pos pour ce candidat terme et ainsi de constituer le profil de spécificité d'un terme.

La seconde étape consiste à désambiguïser les termes commun qu'il y a entre le corpus d'apprentissage et d'évaluation.
Dans un premier temps et pour un fichier donné, on extrait les contextes des occurrences des candidats termes communs. 
Pour un contexte d'une occurrence de candidats termes donné d'un fichier, on fait la somme des spécificités des lemma/pos commun entre le profils de spécificité et le contexte pour chacun des profils de spécificité (terminologique et non-terminologique). 

Une occurrence de candidat termes est terminologique si la somme du profil de spécificité terminologique est supérieur au profils de spécificité non-terminologique (le candidat terme est alors marqué par la valeur 'DAOn'). Dans le cas contraire, l’occurrence de candidats termes n'est pas terminologique (le candidat terme est alors marqué par la valeur 'DAOff'). 

# Comment exécuter la désambiguïsation ?

## Exemple d’exécution
```
java -cp /termITH-all-v0.7-SNAPSHOT.jar org.atilf.cli.disambiguation.DisambiguationCLI \ 
-le chemin/vers/le/corpus/d'apprentissage \ 
-e chemin/vers/le/corpus/d'évaluation \ 
-o chemin/vers/le/résultat/de/la/chaîne
 ```
# Evaluer les résultats de la chaîne de traitements

```
java -cp /termITH-all-v0.7-SNAPSHOT.jar org.atilf.cli.disambiguation.DisambiguationScoreCLI \
-le chemin/vers/le/corpus/d'apprentissage \ 
-e chemin/vers/le/corpus/d'évaluation \ 
-o chemin/vers/le/résultat/de/la/chaîne \ 
-s chemin/pour/les/données/d'évaluation/de/la/désambiguïsation
 ``