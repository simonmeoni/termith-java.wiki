# le format tei

les corpus d'entrée des deux chaînes de traitements doivent être au format tei/xml.

Les deux chaînes de traitements effectue l'ensemble de leur opérations sur le full-text et non sur les méta-données d'un fichier tei : l'éléments text des fichiers doivent donc contenir du texte structuré. Dans le cas contraire, les fichiers seront simplement ignorés.

Il est fortement conseillé de valider ces fichiers avec à l'aide de ce schéma relax-ng : url.

### pré-requis supplémentaire pour la désambiguisation

Pour ce qui est de la désambiguisation, les fichiers xml/tei doivent être tokénisés et contenir des balises d'annotations standOff de morphosyntaxe et de termes comme dans l'exemple ci-dessous :

De plus, Le corpus d'apprentissage doit être annoté manuellement : la balise standOff des termes doit contenir l'attribut `ana`.
L'attribut `ana` peut prendre 4 valeurs différentes : `DM0`,`DM1`,`DM3`,`DM4`. La signification de ces valeurs est décrit dans la section suivante.

Enfin, L'ensemble des termes du corpus d'apprentissage et d'évaluation non-annoté doivent contenir l'attribut `ana` ayant pour valeur `noDM`  
### annotation standoff

- `DM0`:
- `DM1`:
- `DM2`:
- `DM4`:
