# le format tei

les corpus d'entrée des deux chaînes de traitements doivent être au format tei/xml **valide**.

Les deux chaînes de traitements effectuent l'ensemble de leur opérations sur le full-text et non sur les méta-données d'un fichier tei : l’élément `text|  des fichiers doivent donc contenir du texte structuré. Dans le cas contraire où certains fichiers du corpus ont des balises text vides, ils seront ignorés par les chaînes de traitements.

Il est fortement conseillé de valider l'ensemble des fichiers du corpus avant tout traitements. Le schéma du format xml/standOff/tei utilisé par termith est disponible à l'adresse suivante : <https://github.com/laurentromary/stdfSpec/blob/AnnArbor/testStandOffWithTBX/standOffWithTBX.rnc>.

### pré-requis supplémentaire pour la désambiguisation

Pour ce qui est de la désambiguisation, les fichiers xml/tei doivent être tokenisés et contenir des balises d'annotations standOff de morphosyntaxe et de termes comme dans l'exemple ci-dessous :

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
      <span target="#t2" corresp="#TS2.0-entry-5082" ana="noDM">
        <fs>
          <f name="inflexionWord">
            <string>moulage</string>
          </f>
        </fs>
      </span>
      <span target="#t5" corresp="#TS2.0-entry-5991" ana="DM1">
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

De plus, Le corpus d'apprentissage doit être annoté manuellement : la balise standOff des termes doit contenir l'attribut `ana`.
L'attribut `ana` peut prendre 4 valeurs différentes : `DM0`,`DM1`,`DM3`,`DM4`. La signification de ces valeurs est décrit dans la section suivante.

Enfin, L'ensemble des termes du corpus d'apprentissage et d'évaluation non-annotés doivent contenir l'attribut `ana` ayant pour valeur `noDM`  
### annotation des occurrences des candidats termes dans les balises standOff

- `DM0`: Occurrence du candidat terme rejetée dès le niveau syntaxique
- `DM1`: Occurrence du candidat terme validée seulement au niveau syntaxique
- `DM2`: Occurrence du candidat terme validée au niveau scientifique et syntaxique
- `DM4`:Occurrence du candidat terme validée sur tous les niveaux d'annotation. Elle est validée au niveau terminologique
- `noDM`: l'occurrence n'est pas annoté manuellement

- `DAOff`: l’occurrence n'est pas considéré comme une occurrence de terme par la désambiguïsation automatique
- `DAOn`: l’occurrence est considéré comme une occurrence de terme par la désambiguïsation automatique
- `noDA`: l'occurrence n'a pas été annoté par la désambiguïsation automatique
## format d'entrée / sortie des chaînes de traitements

|                               | entrée       | sortie                                      |
|-------------------------------|--------------|---------------------------------------------|
| **extraction terminologique** | xml/tei      | tei/standOff                                | 
| **désambiguisation**          | tei/standOff | tei/standOff avec annotations automatiques  | 
