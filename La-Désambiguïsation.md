La désambiguïsation est une chaîne de traitements qui désambiguïse automatiquement les candidats termes extrait par l'extraction terminologique.


# Comment exécuter la désambiguïsation ?

## Exemple d’exécution
```
java -cp /termITH-all-v0.7-SNAPSHOT.jar org.atilf.cli.disambiguation.DisambiguationCLI \ 
-le chemin/vers/le/corpus/d'apprentissage \ 
-e chemin/vers/le/corpus/d'évaluation \ 
-o chemin/vers/le/résultat/de/la/chaîne
 ```
## Les Options de l'Interface de la Ligne de Commande
- `-le`:
- `-e`:
- `-o`:
- `-d`:

# Evaluer les résultats de la chaîne de traitements

```
java -cp /termITH-all-v0.7-SNAPSHOT.jar org.atilf.cli.disambiguation.DisambiguationScoreCLI \
-le chemin/vers/le/corpus/d'apprentissage \ 
-e chemin/vers/le/corpus/d'évaluation \ 
-o chemin/vers/le/résultat/de/la/chaîne \ 
-s chemin/pour/les/données/d'évaluation
 ```

## Les Options de l'Interface de la Ligne de Commande
- `-le`:
- `-e`:
- `-o`:
- `-s`:
- `-d`: