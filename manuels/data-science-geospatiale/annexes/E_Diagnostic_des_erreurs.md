# Annexe E · Diagnostic des erreurs

Lisez toujours la **dernière ligne** du message d'erreur : elle donne le type d'erreur et sa cause. Remontez ensuite à la ligne de **votre** code indiquée par une flèche.

## Erreurs Python

| Message | Ce que cela veut dire | Que faire |
| --- | --- | --- |
| `NameError: name 'x' is not defined` | la variable n'existe pas (cellule non exécutée, faute de frappe) | exécuter les cellules précédentes ; « Redémarrer et tout exécuter » |
| `SyntaxError: invalid syntax` | Python ne comprend pas la ligne | parenthèse ou guillemet manquant, `:` oublié après `if`, `for`, `def` |
| `IndentationError` | décalage incohérent | 4 espaces par niveau, jamais de tabulations mêlées |
| `TypeError: unsupported operand type(s)` | opération entre types incompatibles (texte + nombre) | convertir : `float(x)`, `str(x)` |
| `KeyError: 'nom'` | clé absente d'un dictionnaire ou colonne absente d'un DataFrame | vérifier `df.columns`, la casse et les accents |
| `IndexError: index 300 is out of bounds` | indice hors du tableau | vérifier `a.shape` |
| `ModuleNotFoundError: No module named 'rioxarray'` | module non installé | `%pip install rioxarray` puis redémarrer |
| `FileNotFoundError` | chemin faux ou fichier absent | télécharger par le code ; vérifier le dossier courant avec `os.listdir()` |

## Erreurs NumPy et pandas

| Message | Cause | Que faire |
| --- | --- | --- |
| `ValueError: operands could not be broadcast together with shapes` | deux arrays de formes différentes | afficher `.shape` des deux ; aligner les grilles |
| `RuntimeWarning: invalid value encountered in divide` | division 0 / 0 (NDVI sur des pixels vides) | masquer avant : `np.where(den > 0, num / den, np.nan)` |
| `OverflowError` ou valeurs absurdes en `uint16` | calcul dans un type entier trop petit | convertir : `a.astype("float32")` |
| `SettingWithCopyWarning` | modification d'un extrait de DataFrame | `df = df.copy()` ou `df.loc[masque, "col"] = ...` |
| `MergeError` ou lignes perdues après `merge` | clés différentes (accents, majuscules) | comparer `set(a.cle) - set(b.cle)` |

## Erreurs géospatiales

| Symptôme ou message | Cause | Que faire |
| --- | --- | --- |
| surfaces minuscules (0,7) ou énormes | aire calculée en degrés (EPSG:4326) | `to_crs(32630)` avant `.area` |
| les couches ne se superposent pas | SCR différents | `a.to_crs(b.crs)` ; `da.rio.reproject_match(autre)` |
| `CRSError` ou SCR `None` | fichier sans SCR | `g.set_crs(4326)` si l'on connaît le SCR d'origine |
| `NoDataInBounds` après `clip_box` | emprise hors du raster ou coordonnées inversées | vérifier l'ordre (minx, miny, maxx, maxy) et le SCR de l'emprise |
| image toute noire ou toute blanche | réflectances non divisées par 10 000, mauvais `vmin` / `vmax` | étirer avec les percentiles 2 et 98 |
| NDVI décalé sur les images récentes | décalage radiométrique de −1000 ignoré | ajouter le décalage avant de diviser |
| la recherche STAC ne renvoie rien | emprise, dates ou filtre de nuages trop stricts | élargir ; vérifier l'ordre (lon, lat) de la bbox |
| carte Folium grise | tuiles bloquées ou clé d'API requise | `tiles="Esri.WorldGrayCanvas"` ou `"OpenStreetMap"` |

## Erreurs de calcul et d'apprentissage

| Symptôme | Cause | Que faire |
| --- | --- | --- |
| `MemoryError` ou noyau qui redémarre | tableau trop grand pour la mémoire | lire une fenêtre, réduire la résolution, Dask avec des chunks |
| Dask très lent | chunks trop petits ou trop grands | viser 100 à 500 Mo par chunk |
| précision de 0,99 suspecte | test trop proche de l'entraînement | validation par blocs |
| `predict_proba` avec moins de colonnes que de classes | une classe absente d'un pli | échantillon équilibré, blocs plus grands |
| perte qui devient `nan` | taux d'apprentissage trop fort, données non normalisées, NaN en entrée | normaliser ; `np.nan_to_num` ; baisser `lr` |
| perte de test qui remonte | sur-apprentissage | moins d'époques, dropout, augmentation de données |
| job SLURM `PENDING` longtemps | ressources demandées trop grandes | demander moins de temps ou de cœurs ; `squeue -u $USER` |
