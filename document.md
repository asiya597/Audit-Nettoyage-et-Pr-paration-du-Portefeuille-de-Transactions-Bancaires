🗣️ Analyse de la distribution

Pour analyser la distribution de la variable score_credit_client, j’ai utilisé deux méthodes :

Un histogramme avec une courbe KDE pour visualiser la forme de la distribution
Le calcul de la skewness pour mesurer l’asymétrie



📊 Interprétation
Si la distribution est symétrique (forme de cloche) et que la skewness est proche de 0, alors la distribution est considérée comme normale
Si la distribution est asymétrique (skewness positive ou négative importante), alors elle n’est pas normale




🎯 Choix de la méthode
Lorsque la distribution est normale → utilisation du Z-score pour détecter les valeurs aberrantes
Lorsque la distribution n’est pas normale → utilisation de la méthode IQR, plus robuste aux valeurs extrêmes