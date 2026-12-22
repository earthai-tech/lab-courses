# Annexe A · Glossaire

193 termes par ordre alphabétique, avec le terme anglais (utile pour chercher de la documentation) et le chapitre où il est expliqué. Les chapitres 0.1 à 0.3 forment la partie 0.


## A

- **A priori** (*prior*, ch. 12) : Ce que l'on sait avant les mesures (un essai de laboratoire, une loi physique), ajouté au calage d'un modèle.
- **Agrégation** (*aggregation*, ch. 10) : Regrouper des valeurs fines (pixels, communes) en unités plus grandes par une somme, une moyenne ou une classe majoritaire.
- **Amdahl (loi d')** (*Amdahl's law*, ch. 5) : Le gain maximal d'une parallélisation est limité par la part du calcul qui reste séquentielle : avec 10 % de séquentiel, on ne va jamais plus de 10 fois plus vite.
- **Analyse de sensibilité** (*sensitivity analysis*, ch. 11) : Faire varier un choix (seuil, définition, poids) pour voir s'il change la conclusion.
- **Analyse multicritère** (*multi-criteria decision analysis (MCDA)*, ch. 11) : Combinaison pondérée de facteurs normalisés entre 0 et 1 pour classer des lieux selon leur favorabilité.
- **Anscombe (quartet d')** (*Anscombe's quartet*, ch. 9) : Quatre jeux de points aux mêmes moyennes et corrélation mais de formes très différentes : il faut toujours tracer les données.
- **Apprentissage non supervisé** (*unsupervised learning*, ch. 6) : Regrouper des exemples sans étiquettes (par exemple k-moyennes) ; les groupes restent à interpréter.
- **Apprentissage supervisé** (*supervised learning*, ch. 6) : Apprendre une règle à partir d'exemples dont on connaît la réponse (l'étiquette).
- **Arbre de décision** (*decision tree*, ch. 6) : Modèle qui enchaîne des questions de seuil (« NDVI > 0,45 ? ») jusqu'à une feuille qui donne la classe.
- **Array (tableau)** (*array*, ch. 0.2) : Objet NumPy qui range des nombres de même type dans une grille à 1, 2 ou 3 dimensions ; une image est un array.
- **Asset (STAC)** (*asset*, ch. 2) : Un fichier rattaché à un item STAC : une bande, un aperçu, des métadonnées.
- **Augmentation de données** (*data augmentation*, ch. 7) : Créer de nouveaux exemples d'entraînement par rotation, retournement ou bruit, pour réduire le sur-apprentissage.
- **Autocorrélation spatiale** (*spatial autocorrelation*, ch. 6) : Des lieux proches se ressemblent davantage que des lieux éloignés (Tobler) ; cela fausse la validation au hasard.
- **Axe tronqué** (*truncated axis*, ch. 9) : Axe qui ne commence pas à zéro ; interdit pour des barres, car il exagère les écarts.

## B

- **Bande spectrale** (*spectral band*, ch. 0.2) : Mesure de la réflectance dans un intervalle de longueurs d'onde (bleu, rouge, proche infrarouge…).
- **BatchNorm** (*batch normalization*, ch. 7) : Couche qui normalise les activations d'un réseau pendant l'entraînement pour le stabiliser.
- **Big Data** (*big data*, ch. 1) : Données trop volumineuses, rapides ou variées pour être traitées par les outils habituels d'un seul ordinateur.
- **Bloc (validation par)** (*block cross-validation*, ch. 6) : Découper la zone en carrés et mettre des blocs entiers en test, pour que les pixels de test soient loin de l'entraînement.
- **Booléen** (*boolean*, ch. 0.1) : Valeur vraie ou fausse (`True`, `False`) ; un masque est un tableau de booléens.
- **Boucle** (*loop*, ch. 0.1) : Instruction `for` qui répète un bloc de code pour chaque élément d'une liste.
- **Brier (score de)** (*Brier score*, ch. 8) : Moyenne des carrés des écarts entre probabilités annoncées et réalité (0 ou 1) ; plus il est bas, mieux c'est.

## C

- **Calcul distribué** (*distributed computing*, ch. 5) : Répartir un calcul sur plusieurs cœurs ou plusieurs machines qui travaillent en même temps.
- **Calibration** (*calibration*, ch. 8) : Un modèle est calibré quand « 80 % de confiance » veut dire « juste 8 fois sur 10 ».
- **Camembert** (*pie chart*, ch. 9) : Graphique en secteurs ; les angles se lisent mal, on lui préfère des barres triées.
- **Carte choroplèthe** (*choropleth map*, ch. 10) : Carte où chaque unité est colorée selon une valeur ; on y montre des taux, pas des effectifs.
- **Carte de confiance** (*confidence map*, ch. 8) : Carte de la plus grande probabilité de chaque pixel, publiée à côté de la carte des classes.
- **Catalogue STAC** (*STAC catalog*, ch. 2) : Service web qui permet de chercher des images par lieu, date et propriétés (nuages…).
- **Cellule** (*cell*, ch. 0.1) : Bloc d'un notebook : du code à exécuter ou du texte en Markdown.
- **Chunk (morceau)** (*chunk*, ch. 4) : Partie d'un grand tableau que Dask charge et traite séparément.
- **Clarté perçue (L*)** (*lightness*, ch. 9) : Composante de l'espace CIELAB qui mesure la clarté vue par l'œil ; une bonne palette séquentielle la fait monter régulièrement.
- **Classe** (*class*, ch. 6) : Catégorie à prédire (arbres, bâti, eau…).
- **Classification** (*classification*, ch. 6) : Attribuer une classe à chaque pixel ou objet.
- **Cloud (nuage informatique)** (*cloud computing*, ch. 2) : Stockage et calcul loués sur des serveurs distants ; les images y sont lues sans être téléchargées entières.
- **Codage visuel** (*visual encoding*, ch. 9) : Façon dont une valeur devient un signe : position, longueur, angle, surface, couleur.
- **COG** (*Cloud-Optimized GeoTIFF*, ch. 2) : GeoTIFF organisé en tuiles avec des aperçus, dont on peut lire une seule fenêtre par Internet.
- **Colab** (*Google Colab*, ch. 0.1) : Service gratuit qui exécute des notebooks Jupyter dans le navigateur, sur un serveur de Google.
- **Colonne** (*column*, ch. 0.3) : Variable d'un tableau pandas ; chaque colonne a un nom et un type.
- **Composite médian** (*median composite*, ch. 4) : Image dont chaque pixel est la médiane de plusieurs dates ; elle efface la plupart des nuages.
- **Confiance** (*confidence*, ch. 8) : La plus grande des probabilités prédites pour un pixel.
- **Convolution** (*convolution*, ch. 7) : Petit filtre qui glisse sur l'image et combine chaque pixel avec ses voisins.
- **Corrélation** (*correlation*, ch. 0.3) : Nombre entre −1 et 1 qui mesure à quel point deux variables varient ensemble de façon linéaire.
- **Couche (carte)** (*layer*, ch. 10) : Jeu de données affiché ou masqué sur une carte interactive.
- **Couche (réseau)** (*layer*, ch. 7) : Étape d'un réseau de neurones qui transforme ses entrées (convolution, activation, regroupement).
- **Cube de données** (*data cube*, ch. 4) : Tableau à plusieurs dimensions (temps, bande, y, x) qui range une série d'images alignées.
- **Cœur (processeur)** (*core*, ch. 5) : Unité de calcul d'un processeur ; un nœud de calcul en a souvent des dizaines.

## D

- **Daltonisme** (*colour vision deficiency*, ch. 9) : Difficulté à distinguer certaines couleurs, le plus souvent le rouge et le vert (environ 8 % des hommes).
- **Dask** (*Dask*, ch. 4) : Bibliothèque Python qui découpe les calculs en morceaux et les exécute en parallèle, au besoin hors mémoire.
- **DataFrame** (*DataFrame*, ch. 0.3) : Tableau pandas : des lignes (index) et des colonnes nommées.
- **Décalage radiométrique** (*radiometric offset*, ch. 4) : Valeur à soustraire aux réflectances Sentinel-2 depuis 2022 (−1000) avant de les diviser par 10 000.
- **Diagramme de fiabilité** (*reliability diagram*, ch. 8) : Précision observée contre confiance annoncée, par tranches ; un modèle calibré suit la diagonale.
- **Dictionnaire** (*dictionary*, ch. 0.1) : Objet Python qui associe des clés à des valeurs : `{"bleu": 490}`.
- **Discrétisation** (*classification (mapping)*, ch. 10) : Découpage d'une variable continue en classes de couleur : intervalles égaux, quantiles, seuils naturels.
- **Données d'entraînement** (*training data*, ch. 6) : Exemples utilisés pour apprendre le modèle.
- **Données de test** (*test data*, ch. 6) : Exemples mis de côté pour mesurer la qualité du modèle ; il ne les a jamais vus.
- **Dropout** (*dropout*, ch. 7) : Mettre au hasard des neurones à zéro pendant l'entraînement pour limiter le sur-apprentissage.
- **dtype** (*data type*, ch. 0.2) : Type des nombres d'un array : `uint16`, `float32`… ; il fixe la mémoire et la précision.

## E

- **ECE** (*expected calibration error*, ch. 8) : Écart moyen, pondéré par le nombre de pixels, entre confiance et précision par tranches ; 0 = parfait.
- **Échantillonnage** (*sampling*, ch. 6) : Choix des pixels d'apprentissage ; un échantillon équilibré prend autant de pixels par classe.
- **Effectif** (*count*, ch. 10) : Quantité absolue (km², habitants) ; sur une carte, à montrer par des symboles proportionnels.
- **Encodeur, décodeur** (*encoder, decoder*, ch. 7) : Les deux moitiés d'un U-Net : l'encodeur réduit l'image en caractéristiques, le décodeur la ré-agrandit.
- **Entropie croisée** (*cross-entropy*, ch. 7) : Perte usuelle en classification : elle punit une forte probabilité donnée à la mauvaise classe.
- **Époque** (*epoch*, ch. 7) : Un passage complet sur tous les exemples d'entraînement.
- **EPSG** (*EPSG code*, ch. 3) : Numéro qui désigne un système de coordonnées : 4326 (latitude, longitude), 32630 (UTM 30 N).
- **Erreur systématique** (*bias*, ch. 13) : Erreur qui va toujours dans le même sens (un MNT trop haut de 1 m) ; elle ne se compense pas.
- **Étiquette** (*label*, ch. 6) : La bonne réponse connue d'un exemple (la classe d'un pixel).
- **Extrapolation** (*extrapolation*, ch. 12) : Prévoir au-delà des données disponibles (dans le temps, l'espace ou les valeurs).

## F

- **F1 (score)** (*F1 score*, ch. 6) : Moyenne harmonique du rappel et de la précision d'une classe.
- **Facteur de mensonge** (*lie factor*, ch. 9) : Rapport entre l'effet montré par une figure et l'effet réel ; une figure honnête a un facteur proche de 1.
- **Fenêtre (lecture)** (*window*, ch. 2) : Rectangle de pixels lu dans un grand raster sans charger le reste.
- **Fiabilité** (*reliability*, ch. 8) : Accord entre la confiance annoncée et la fréquence observée des bonnes réponses.
- **Folium** (*Folium*, ch. 10) : Bibliothèque Python qui écrit des cartes web interactives avec Leaflet.
- **Fonction** (*function*, ch. 0.1) : Bloc de code nommé, défini par `def`, qui reçoit des arguments et renvoie un résultat.
- **Forêt aléatoire** (*random forest*, ch. 6) : Ensemble de centaines d'arbres de décision appris sur des tirages différents ; ils votent.
- **Format de fichier** (*file format*, ch. 2) : Façon d'organiser des données dans un fichier : GeoTIFF, COG, NetCDF, Zarr, GeoJSON, Parquet.

## G

- **GeoDataFrame** (*GeoDataFrame*, ch. 3) : Tableau GeoPandas avec une colonne `geometry` (points, lignes, polygones) et un SCR.
- **GeoJSON** (*GeoJSON*, ch. 3) : Format texte pour des objets vectoriels ; lisible partout, mais lourd pour de grands jeux.
- **Géométrie** (*geometry*, ch. 3) : Forme d'un objet vectoriel : point, ligne ou polygone.
- **GeoPandas** (*GeoPandas*, ch. 3) : Extension de pandas pour les données vectorielles.
- **GeoParquet** (*GeoParquet*, ch. 2) : Format en colonnes, compressé, pour de grands jeux vectoriels.
- **GeoTIFF** (*GeoTIFF*, ch. 2) : Image TIFF qui porte sa position géographique et son SCR.
- **GHSL** (*Global Human Settlement Layer*, ch. 11) : Produits du JRC sur le bâti et la population mondiale, tous les 5 ans depuis 1975.
- **Gradient boosting** (*gradient boosting*, ch. 8) : Modèle d'arbres construits l'un après l'autre, chacun corrigeant les erreurs des précédents ; souvent trop sûr de lui.
- **Graine aléatoire** (*random seed*, ch. 13) : Nombre qui fixe le hasard d'un calcul pour obtenir le même résultat à chaque exécution.
- **Graphe de tâches** (*task graph*, ch. 4) : Liste des opérations que Dask doit faire, avec leurs dépendances, avant de calculer.
- **Groupby** (*groupby*, ch. 0.3) : Opération pandas qui regroupe les lignes par valeur d'une colonne puis calcule un résumé par groupe.
- **Gustafson (loi de)** (*Gustafson's law*, ch. 5) : Avec plus de cœurs, on traite un problème plus grand dans le même temps ; le gain croît avec la taille.

## H

- **Hansen (Global Forest Change)** (*Global Forest Change*, ch. 11) : Cartes mondiales à 30 m du couvert arboré en 2000 et de l'année de perte depuis 2001.
- **HPC** (*high-performance computing*, ch. 5) : Calcul haute performance sur un supercalculateur : des centaines de cœurs reliés par un réseau rapide.
- **Hyperparamètre** (*hyperparameter*, ch. 6) : Réglage choisi avant l'apprentissage (nombre d'arbres, taille du patch, λ).

## I

- **Incertitude** (*uncertainty*, ch. 8) : Ce que l'on ne sait pas d'un résultat, exprimé par une fourchette, une probabilité ou une carte.
- **Index** (*index*, ch. 0.3) : Étiquettes des lignes d'un tableau pandas (noms de régions, dates).
- **Indexation** (*indexing*, ch. 0.2) : Accès à une partie d'un array : `image[100:200, 50:80]`.
- **Indicateur** (*indicator*, ch. 11) : Nombre calculé, avec une unité, une date, une emprise et une définition, qui répond à la question.
- **Indice spectral** (*spectral index*, ch. 0.2) : Combinaison de bandes qui fait ressortir un phénomène : NDVI, NDWI, NDBI.
- **Interpolation** (*interpolation*, ch. 12) : Prévoir entre des données connues.
- **IoU, mIoU** (*intersection over union*, ch. 7) : Pour une classe, pixels prédits et vrais divisés par pixels prédits ou vrais ; le mIoU est la moyenne sur les classes.
- **Isotonique (régression)** (*isotonic regression*, ch. 8) : Fonction croissante en escalier, apprise pour corriger les probabilités d'un modèle.
- **Item (STAC)** (*item*, ch. 2) : Une scène dans un catalogue STAC : sa date, son emprise, ses propriétés et ses fichiers.

## J

- **Jaccard (indice de)** (*Jaccard index*, ch. 11) : Taille de l'intersection de deux ensembles divisée par celle de leur union ; 1 = identiques.
- **Job (SLURM)** (*job*, ch. 5) : Calcul soumis à la file d'attente d'un supercalculateur avec ses ressources (cœurs, mémoire, durée).
- **Job array** (*job array*, ch. 5) : Un même script lancé des dizaines de fois avec un numéro différent (une tuile par tâche).
- **Jointure** (*join, merge*, ch. 0.3) : Associer deux tableaux par une colonne commune (`merge`).
- **Jointure spatiale** (*spatial join*, ch. 3) : Associer deux couches vectorielles selon leur position (un point dans un polygone).
- **Jupyter** (*Jupyter*, ch. 0.1) : Environnement de notebooks qui mêlent code, résultats, figures et texte.

## L

- **Lazy (calcul paresseux)** (*lazy evaluation*, ch. 4) : Dask note les opérations sans les faire ; le calcul part seulement à `.compute()`.
- **Leaflet** (*Leaflet*, ch. 10) : Bibliothèque JavaScript de cartes web, utilisée par Folium.
- **Liste** (*list*, ch. 0.1) : Suite ordonnée d'objets Python : `[1, 2, 3]`.

## M

- **MapReduce** (*MapReduce*, ch. 5) : Calcul en deux temps : chaque morceau est traité séparément (map), puis les résultats sont combinés (reduce).
- **Masque** (*mask*, ch. 0.2) : Tableau de booléens qui sélectionne des pixels (`ndvi > 0.4`).
- **Matplotlib** (*Matplotlib*, ch. 0.3) : Bibliothèque Python de graphiques et d'images.
- **Matrice de confusion** (*confusion matrix*, ch. 6) : Tableau qui croise classes vraies et prédites ; la diagonale compte les bonnes réponses.
- **MAUP** (*modifiable areal unit problem*, ch. 10) : Le résultat d'une analyse par zones dépend de la taille et de la forme des zones.
- **Médiane** (*median*, ch. 0.3) : Valeur qui sépare un jeu en deux moitiés ; peu sensible aux valeurs extrêmes et aux nuages.
- **Métadonnées** (*metadata*, ch. 2) : Données sur les données : date, capteur, SCR, résolution, nuages.
- **MNT, MNS** (*DTM, DSM*, ch. 3) : Modèle numérique de terrain (le sol) ou de surface (toits et arbres compris) ; le Copernicus DEM est un MNS.
- **Monte-Carlo** (*Monte Carlo simulation*, ch. 13) : Estimer une incertitude en recalculant un résultat des centaines de fois avec des données perturbées.
- **Moyenne pondérée** (*weighted mean*, ch. 11) : Moyenne où chaque valeur compte selon son poids.

## N

- **NaN** (*Not a Number*, ch. 0.2) : Valeur « manquante » d'un tableau de nombres à virgule ; `np.nanmean` l'ignore.
- **NDBI** (*Normalized Difference Built-up Index*, ch. 6) : (SWIR1 − PIR) / (SWIR1 + PIR) ; élevé sur le bâti et les sols nus.
- **NDVI** (*Normalized Difference Vegetation Index*, ch. 0.2) : (PIR − rouge) / (PIR + rouge) ; élevé sur la végétation dense, négatif sur l'eau.
- **NDWI** (*Normalized Difference Water Index*, ch. 6) : (vert − PIR) / (vert + PIR) ; positif sur l'eau libre.
- **Neurone artificiel** (*artificial neuron*, ch. 7) : Somme pondérée de ses entrées, plus un biais, passée dans une fonction non linéaire (ReLU).
- **Normalisation** (*normalization*, ch. 7) : Ramener des variables à une même échelle (moyenne 0 et écart-type 1, ou entre 0 et 1).
- **Notebook** (*notebook*, ch. 0.1) : Document Jupyter (`.ipynb`) fait de cellules de code et de texte.
- **NumPy** (*NumPy*, ch. 0.2) : Bibliothèque Python de calcul sur des tableaux de nombres.
- **Nœud de calcul** (*compute node*, ch. 5) : Une machine d'un supercalculateur, avec ses cœurs et sa mémoire.

## O

- **Occupation du sol** (*land cover*, ch. 6) : Ce qui couvre le sol : arbres, cultures, bâti, eau…
- **odc-stac** (*odc-stac*, ch. 4) : Bibliothèque qui charge des items STAC en un cube xarray aligné sur une grille.
- **Optimiseur** (*optimizer*, ch. 7) : Algorithme (Adam, SGD) qui corrige les poids d'un réseau pour faire baisser la perte.
- **Overfitting** (*overfitting*, ch. 7) : Voir sur-apprentissage.

## P

- **Palette divergente** (*diverging colormap*, ch. 9) : Deux couleurs de part et d'autre d'un centre qui a un sens (0, moyenne).
- **Palette qualitative** (*qualitative colormap*, ch. 9) : Couleurs distinctes, sans ordre, pour des catégories.
- **Palette séquentielle** (*sequential colormap*, ch. 9) : Couleurs de clarté croissante pour une valeur qui va de faible à fort.
- **pandas** (*pandas*, ch. 0.3) : Bibliothèque Python de tableaux de données (DataFrame, Series).
- **Parallélisme** (*parallelism*, ch. 5) : Faire plusieurs calculs en même temps sur plusieurs cœurs.
- **Patch** (*patch*, ch. 7) : Petit carré d'image autour d'un pixel, donné en entrée à un CNN.
- **Pente** (*slope*, ch. 3) : Inclinaison du terrain, calculée à partir des différences d'altitude entre voisins.
- **Permutation (importance par)** (*permutation importance*, ch. 6) : Baisse de précision quand on mélange une variable : mesure de son utilité.
- **Perte** (*loss*, ch. 7) : Nombre qui mesure l'écart entre prédictions et réponses ; l'apprentissage cherche à le faire baisser.
- **Pixel** (*pixel*, ch. 0.2) : Plus petit élément d'une image ; à 10 m, un pixel couvre 100 m².
- **Pli (validation croisée)** (*fold*, ch. 6) : Une des parts de la validation croisée ; chaque pli sert une fois de test.
- **Précision (classe)** (*precision*, ch. 6) : Parmi les pixels prédits d'une classe, la part qui l'est vraiment.
- **Précision globale** (*overall accuracy*, ch. 6) : Part des pixels de test bien classés.
- **Probabilité prédite** (*predicted probability*, ch. 8) : Score entre 0 et 1 donné par le modèle à chaque classe (`predict_proba`).
- **Projection** (*map projection*, ch. 3) : Transformation de la Terre courbe vers un plan ; elle déforme distances, surfaces ou angles.
- **PyTorch** (*PyTorch*, ch. 7) : Bibliothèque Python d'apprentissage profond.

## Q

- **Quantile** (*quantile*, ch. 10) : Valeur sous laquelle se trouve une part donnée des données (la médiane est le quantile 0,5).

## R

- **Rappel** (*recall*, ch. 6) : Parmi les pixels vraiment d'une classe, la part retrouvée par le modèle.
- **Raster** (*raster*, ch. 3) : Donnée en grille de pixels (image, MNT).
- **Rééchantillonnage** (*resampling*, ch. 3) : Changer la taille ou la grille des pixels (plus proche voisin, bilinéaire, mode).
- **Réflectance** (*reflectance*, ch. 0.2) : Part de la lumière réfléchie par la surface, entre 0 et 1 ; Sentinel-2 la stocke × 10 000.
- **Régularisation** (*regularization*, ch. 12) : Terme ajouté à la perte pour préférer des solutions plausibles (petits poids, a priori).
- **ReLU** (*rectified linear unit*, ch. 7) : Fonction d'activation max(0, x).
- **Reproductibilité** (*reproducibility*, ch. 13) : Capacité d'une autre personne à obtenir les mêmes résultats avec le même code et les mêmes données.
- **Réseau de neurones convolutif** (*convolutional neural network (CNN)*, ch. 7) : Réseau qui apprend lui-même ses filtres de convolution pour reconnaître des formes et des textures.
- **Résolution spatiale** (*spatial resolution*, ch. 1) : Taille au sol d'un pixel (10 m, 30 m, 60 m).
- **Rétropropagation** (*backpropagation*, ch. 7) : Calcul, couche par couche, de l'effet de chaque poids sur la perte.
- **rioxarray** (*rioxarray*, ch. 3) : Extension de xarray qui lit, découpe et reprojette des rasters géoréférencés.
- **RMSE** (*root mean square error*, ch. 12) : Racine de la moyenne des carrés des erreurs, dans l'unité de la variable.

## S

- **SCL** (*scene classification layer*, ch. 4) : Couche Sentinel-2 qui classe chaque pixel (nuage, ombre, végétation, eau…) ; sert de masque.
- **SCR** (*coordinate reference system (CRS)*, ch. 3) : Système de coordonnées qui dit où se trouve chaque point sur la Terre.
- **Segmentation sémantique** (*semantic segmentation*, ch. 7) : Prédire une classe pour chaque pixel d'une tuile d'un coup (U-Net).
- **Sentinel-2** (*Sentinel-2*, ch. 1) : Satellites optiques européens : 13 bandes, 10 à 60 m, une image tous les 5 jours.
- **Series** (*Series*, ch. 0.3) : Colonne pandas : des valeurs et leur index.
- **Seuil** (*threshold*, ch. 11) : Valeur qui sépare deux catégories (5 m d'altitude, 30 % de couvert).
- **Seuils naturels** (*natural breaks (Fisher-Jenks)*, ch. 10) : Discrétisation qui forme des classes aussi homogènes que possible.
- **Simplification (géométries)** (*simplification*, ch. 10) : Réduire le nombre de sommets d'un polygone pour alléger un fichier.
- **SLURM** (*SLURM*, ch. 5) : Gestionnaire de files d'attente des supercalculateurs (`sbatch`, `squeue`, `sinfo`).
- **STAC** (*SpatioTemporal Asset Catalog*, ch. 2) : Norme pour décrire et chercher des images géospatiales sur le web.
- **Statistiques zonales** (*zonal statistics*, ch. 3) : Résumé d'un raster (moyenne, max) à l'intérieur de chaque polygone.
- **Supercalculateur** (*supercomputer*, ch. 5) : Ensemble de nœuds de calcul reliés par un réseau rapide, partagé entre utilisateurs.
- **Sur-apprentissage** (*overfitting*, ch. 7) : Le modèle apprend par cœur l'entraînement et se trompe sur de nouvelles données.
- **Symbole proportionnel** (*proportional symbol*, ch. 10) : Cercle dont la surface est proportionnelle à un effectif.

## T

- **Tableau de bord** (*dashboard*, ch. 10) : Quelques vues coordonnées sur une page pour répondre à une question.
- **Taux** (*rate*, ch. 10) : Quantité rapportée à une base (%, par km²) ; c'est ce qu'on cartographie en choroplèthe.
- **Taux de croissance annuel moyen** (*compound annual growth rate*, ch. 11) : (fin / début)^(1/n) − 1 sur n années.
- **Télédétection** (*remote sensing*, ch. 1) : Mesure à distance de la surface terrestre, par satellite, avion ou drone.
- **Tenseur** (*tensor*, ch. 7) : Tableau à plusieurs dimensions utilisé par PyTorch (comme un array NumPy).
- **Tobler (première loi de)** (*Tobler's first law*, ch. 6) : « Tout est lié à tout, mais les choses proches sont plus liées que les choses lointaines. »
- **TPI** (*topographic position index*, ch. 11) : Altitude d'un pixel moins la moyenne de son voisinage : négatif dans les vallées, positif sur les crêtes.
- **Tuile (fond de carte)** (*map tile*, ch. 10) : Petite image de fond de carte chargée selon le zoom.
- **Tuile (image)** (*tile*, ch. 2) : Morceau d'une grande image ou d'un MNT (par exemple 1° × 1°).
- **Type** (*type*, ch. 0.1) : Nature d'une valeur Python : entier, nombre à virgule, texte, booléen.

## U

- **U-Net** (*U-Net*, ch. 7) : Réseau en forme de U (encodeur, décodeur et connexions de saut) qui prédit une classe par pixel.
- **UTM** (*Universal Transverse Mercator*, ch. 3) : Projection en zones de 6° de longitude, en mètres ; la Côte d'Ivoire est en zones 29 N et 30 N.

## V

- **Validation croisée** (*cross-validation*, ch. 6) : Répéter entraînement et test sur plusieurs plis pour mesurer la qualité d'un modèle.
- **Validation temporelle** (*temporal validation*, ch. 12) : Apprendre sur le passé et tester sur la période suivante.
- **Variable** (*variable*, ch. 0.1) : En Python, un nom qui désigne une valeur ; en statistique, une caractéristique mesurée.
- **Vecteur** (*vector data*, ch. 3) : Données faites de points, de lignes et de polygones.
- **Vectorisation (calcul)** (*vectorization*, ch. 0.2) : Calculer sur tout un array d'un coup, sans boucle Python ; beaucoup plus rapide.

## W

- **WorldCover** (*ESA WorldCover*, ch. 6) : Carte mondiale de l'occupation du sol à 10 m (2020, 2021), en 11 classes.

## X

- **xarray** (*xarray*, ch. 4) : Bibliothèque de tableaux à dimensions nommées (temps, bande, y, x).

## Z

- **Zarr** (*Zarr*, ch. 2) : Format en morceaux pour de grands cubes de données, lisible en parallèle dans le cloud.
