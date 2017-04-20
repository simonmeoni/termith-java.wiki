L'extraction terminologique prend en entrée un corpus tei/xml. Cette procédure utilise la librairie java [termsuite](https://github.com/termsuite/termsuite-core) afin d'extraire les termes du corpus.
L'extraction terminologique est constitué à plusieurs sous-phases de traitements : 
- extraction du texte brute de l'élément `text` des fichiers tei/xml
- tokenisation du texte et analyse morphosyntaxique réalisé avec treetagger
- sérialisation de l'analyse morphosyntaxique au format json de termsuite pour chacun des fichiers tei/xml. Cette étape est néccéssaire pour utiliser l'extraction terminologique de termsuite.
- extraction terminologique à l'aide de termsuite, génération d'une terminologie au format json et tbx
- report des résultats de l'analyse morphosyntaxique, de l'extraction terminologique et de la tokenisation pour chacun des fichiers au format standOff. 

L'analyse morphosyntaxique et terminologique ainsi que la tokenisation est ensuite exporter au format tei/standOff.
# Workflow de la chaîne de traitements

![schéma de la chaîne de traitements](termith.png)

# Comment Exécuter l'Extraction Terminologique ?
## Exemple d’exécution
```java
java -jar termITH-all-v0.7-SNAPSHOT.jar -i /chemin/vers/le/corpus -o /chemin/vers/le/résultat/de/la/chaîne -l fr -tt chemin/vers/treetagger
```
## Les Options de l'Interface de la Ligne de Commande
- `-i` **chemin/vers/le/corpus** (*option obligatoire*): chemin vers le corpus à enrichir
- `-o` **chemin/vers/le/résultat/de/la/chaîne** (*option obligatoire*): chemin vers le résultat de la chaîne
- `-l` **langage** (*option obligatoire*): cette option permet de choisir la langue du corpus. Les langues disponibles sont le français (*fr*) ou l'anglais (*en*).
- `-tt` **chemin/vers/treetagger** (*option obligatoire*): chemin vers l'installation de treetagger
