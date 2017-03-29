L'extraction terminologique prend en entrée un corpus tei/xml. Cette procédure utilise la librairie java [termsuite](https://github.com/termsuite/termsuite-core) afin d'extraire les termes du corpus. Termsuite utilise son propre système d'annotation, il est nécessaire d'effectuer un pré-traitement qui consiste à sérialiser le corpus tei/xml au format json de termsuite. Le pré-traitement consiste à tokeniser le contenu textuel du format et étiqueter les tokens à l'aide d'un étiqueteur morpho-syntaxique.

L'analyse morpho-syntaxique et terminologique ainsi que la tokenisation est ensuite exporter au format tei/standOff.
 
# Comment Exécuter l'Extraction Terminologique ?


## Les Options de l'Interface de la Ligne de Commande
- `-i`:
- `-o`:
- `-l`:
- `-d`:
- `-tt`: