1. s'assurer que TreeTagger, R et java 8 soient bien installés
2. télécharger la dernière version de termith-java disponible [ici]( https://github.com/simonmeoni/termith-java/releases)
3. installer les librairie R suivantes : `data.table` & `Rserve`
4. pour installer `Rserve` : 
    1. ouvrir un terminal et lancer la commande `$ R`
    2. dans l'interpréteur de commande R, taper la commande : `$ install.packages("Rserve")` et suivre les instructions
    3. taper ensuite la commande `$ library('Rserve')` pour charger la librairie précédemment installé
    4. taper ensuite `$ Rserve()` pour lancer le serveur R. un sous-processus est lancé en tâche de fond, le terminal peut être fermé.
5. pour installer `$ data.table`, il faut lancer une instance de R (comme ci-dessus) et lancer la commande `$ install.packages('data.table')` et suivre les instructions
