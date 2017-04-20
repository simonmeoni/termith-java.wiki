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

# exemple de fichiers de sortie
```xml
<?xml version="1.0" encoding="UTF-8"?>
<TEI xmlns:ns="http://standoff.proposal" xmlns="http://www.tei-c.org/ns/1.0">
  <!-- exemple de teiHeader valide -->
  <teiHeader>
    <fileDesc>
      <titleStmt>
        <title/>
      </titleStmt>
      <publicationStmt>
        <publisher/>
      </publicationStmt>
      <sourceDesc>
        <p/>
      </sourceDesc>
    </fileDesc>
  </teiHeader>
  <!-- un exemple d'annotation morpho-syntaxique -->
  <ns:standOff type="wordForms">
    <teiHeader>
      <fileDesc>
        <titleStmt>
          <title/>
        </titleStmt>
        <publicationStmt>
          <publisher/>
        </publicationStmt>
        <sourceDesc>
          <p/>
        </sourceDesc>
      </fileDesc>
    </teiHeader>
    <ns:listAnnotation>
      <!-- les éléments span correspondent à l'analyse morpho-syntaxique réalisé 
       pour chaque token par la chaîne d'extraction terminologique : 
      cette opération est réalisé au préalable avant la phase d'analyse terminologique. 
      l'attribut target correspond à l'xml:id du token présent dans l'élément text du fichier --> 
      <span target="#t1">
        <fs>
         <!-- l'élément ci-dessous correspond à la forme lemmatisé du token concerné -->
          <f name="lemma">
            <string>un</string>
          </f>
         <!-- l'élément ci-dessous correspond à l'étiquette syntaxique attribuer à ce token -->
          <f name="pos">
            <symbol value="DET:ART"/>
          </f>
        </fs>
      </span>
      <span target="#t2">
        <fs>
          <f name="lemma">
            <string>moulage</string>
          </f>
          <f name="pos">
            <symbol value="NOM"/>
          </f>
        </fs>
      </span>
      <span target="#t3">
        <fs>
          <f name="lemma">
            <string>de</string>
          </f>
          <f name="pos">
            <symbol value="PRP"/>
          </f>
        </fs>
      </span>
      <span target="#t4">
        <fs>
          <f name="lemma">
            <string>le</string>
          </f>
          <f name="pos">
            <symbol value="DET:ART"/>
          </f>
        </fs>
      </span>
      <span target="#t5">
        <fs>
          <f name="lemma">
            <string>stèle</string>
          </f>
          <f name="pos">
            <symbol value="NOM"/>
          </f>
        </fs>
      </span>
      <span target="#t6">
        <fs>
          <f name="lemma">
            <string>figuré</string>
          </f>
          <f name="pos">
            <symbol value="ADJ"/>
          </f>
        </fs>
      </span>
    </ns:listAnnotation>
  </ns:standOff>
  <!-- un exemple d'extraction terminologique -->
  <ns:standOff type="candidatsTermes">
    <teiHeader>
      <fileDesc>
        <titleStmt>
          <title/>
        </titleStmt>
        <publicationStmt>
          <publisher/>
        </publicationStmt>
        <sourceDesc>
          <p/>
        </sourceDesc>
      </fileDesc>
    </teiHeader>
    <ns:listAnnotation>
      <interpGrp>
        <interp xml:id="DM1">Occurrence du candidat terme validée seulement au niveau syntaxique</interp>
        <interp xml:id="DM2">Occurrence du candidat terme validée au niveau scientifique et syntaxique</interp>
        <interp xml:id="DM3">Occurrence du candidat terme validée au niveau disciplinaire, scientifique et syntaxique</interp>
        <interp xml:id="DM4">Occurrence du candidat terme validée sur tous les niveaux d'annotation. Elle est validée au niveau terminologique</interp>
        <interp xml:id="DM0">Occurrence du candidat terme rejetée dès le niveau syntaxique</interp>
      </interpGrp>
      <interpGrp>
        <interp xml:id="DAOn">Occurrence du candidat terme validée au niveau terminologique selon le système de désambiguïsation utilisé</interp>
        <interp xml:id="DAOff">Occurrence du candidat terme non valide par le système de désambiguïsation</interp>
      </interpGrp>
     <!-- les élément span correspondent au occurrence de terme extraite. 
     L'attribut target correspond au tokens du texte qui compose cette occurrence de terme.
     L'attribut corresp correspond à l'id d'une entrée terminologique présente dans la terminologie 
     généré par la chaîne de traitements. 
     l'attribut ana a pour valeur l'ensemble des annotations lié à ce termes -->
      <span target="#t2" corresp="#TS2.0-entry-5082">
        <fs>
          <f name="inflexionWord">
            <string>moulage</string>
          </f>
        </fs>
      </span>
      <span target="#t5" corresp="#TS2.0-entry-5991">
        <fs>
          <f name="inflexionWord">
            <string>stèle</string>
          </f>
        </fs>
      </span>
    </ns:listAnnotation>
  </ns:standOff>
  <!-- un exemple de contenu de l'élément text tokenisé -->
  <text>
    <front/>
    <body>
      <p>
        <!-- avant tout traitement, le texte de l'élément text du fichier est tokénisé.
        chaque token est englobé par un élément w qui pour attribut un xml:id.
        les valeurs d'attribut sont préfixé par t et ordonné par ordre croissant 
        selon son emplacement dans le texte. 
        Cette nomenclature est utilisé lors de la désambiguisation et doit être respecté. -->
        <w xml:id="t1">Un</w>
        <w xml:id="t2">moulage</w>
        <w xml:id="t3">de</w>
        <w xml:id="t4">la</w>
        <w xml:id="t5">stèle</w>
        <w xml:id="t6">figurée</w>
      </p>
    </body>
    <back/>
  </text>
</TEI>
```
