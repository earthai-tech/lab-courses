# Annexe B · Aide-mémoire Python

Les commandes les plus utiles de chaque bibliothèque, dans l'ordre où le manuel les présente.

## Python (chapitre 0.1)

| Je veux… | J'écris… |
| --- | --- |
| une variable | `surface = 2138` |
| un texte avec des valeurs | `f"{surface:.0f} km²"` |
| une liste, un dictionnaire | `[10, 20, 30]` ; `{"rouge": 665, "pir": 842}` |
| une boucle | `for b in bandes:` |
| une condition | `if ndvi > 0.4:` … `else:` |
| une fonction | `def ndvi(r, p): return (p - r) / (p + r)` |
| lire une erreur | lire la **dernière** ligne du message, puis la ligne de code indiquée |

## NumPy (chapitre 0.2)

| Je veux… | J'écris… |
| --- | --- |
| un array | `np.array([...])`, `np.zeros((h, w))`, `np.arange(0, 10, 2)` |
| sa forme, son type | `a.shape`, `a.dtype` |
| une fenêtre | `a[100:200, 50:80]` |
| un masque | `m = ndvi > 0.4` ; `a[m]` ; `m.sum()` |
| remplacer selon une condition | `np.where(a > 0, a / 10000, np.nan)` |
| ignorer les NaN | `np.nanmean(a)`, `np.nanpercentile(a, [2, 98])` |
| empiler des bandes | `np.stack([b, v, r], axis=-1)` |
| agréger par blocs | `a.reshape(h // t, t, w // t, t).mean(axis=(1, 3))` |
| du hasard reproductible | `rng = np.random.default_rng(0)` ; `rng.normal(0, 1, n)` |

## pandas (chapitre 0.3)

| Je veux… | J'écris… |
| --- | --- |
| lire un CSV | `pd.read_csv("fichier.csv")` |
| regarder | `df.head()`, `df.describe()`, `df.info()` |
| une colonne, plusieurs | `df["alt"]`, `df[["alt", "bati_pct"]]` |
| filtrer | `df[df["district"] == "Lacs"]` |
| trier | `df.sort_values("alt", ascending=False)` |
| créer une colonne | `df["bati_km2"] = df["bati_pct"] / 100 * df["superficie_km2"]` |
| grouper | `df.groupby("district")["superficie_km2"].sum()` |
| joindre | `a.merge(b, on="region")` |
| les n plus grands | `df.nlargest(5, "bati_pct")` |

## Matplotlib (chapitres 0.3 et 9)

| Je veux… | J'écris… |
| --- | --- |
| une figure | `fig, ax = plt.subplots(figsize=(8, 4))` |
| une courbe, des points, des barres | `ax.plot(x, y)`, `ax.scatter(x, y)`, `ax.barh(noms, valeurs)` |
| une image | `ax.imshow(a, cmap="viridis", vmin=0, vmax=1)` puis `fig.colorbar(im, ax=ax)` |
| titres et unités | `ax.set_title(...)`, `ax.set_xlabel("altitude (m)")` |
| une palette divergente centrée | `norm=mpl.colors.TwoSlopeNorm(vmin, vcenter=0, vmax)` |
| plusieurs panneaux | `fig, axs = plt.subplots(1, 3)` ou `fig.add_gridspec(2, 3)` |
| enregistrer | `fig.savefig("figure.png", dpi=200, bbox_inches="tight")` |

## GeoPandas (chapitres 3 et 10)

| Je veux… | J'écris… |
| --- | --- |
| lire une couche | `gpd.read_file("regions.geojson")` |
| son SCR, changer de SCR | `g.crs`, `g.to_crs(32630)` |
| des surfaces en km² | `g.to_crs(32630).area / 1e6` |
| une jointure spatiale | `gpd.sjoin(points, polygones, predicate="within")` |
| une carte | `g.plot(column="taux", cmap="Reds", legend=True)` |
| alléger | `g.simplify(0.005)` |

## rioxarray et xarray (chapitres 2 à 4)

| Je veux… | J'écris… |
| --- | --- |
| ouvrir un raster (même en ligne) | `rioxarray.open_rasterio(url).squeeze(drop=True)` |
| découper | `da.rio.clip_box(minx, miny, maxx, maxy)` ; `da.rio.clip(g.geometry)` |
| reprojeter | `da.rio.reproject("EPSG:32630", resolution=30)` |
| aligner sur un autre raster | `da.rio.reproject_match(autre)` |
| réduire dans le temps | `cube.median("time")` |
| enregistrer | `da.rio.to_raster("sortie.tif")` |

## STAC et Dask (chapitres 2 et 4)

| Je veux… | J'écris… |
| --- | --- |
| ouvrir un catalogue | `Client.open("https://earth-search.aws.element84.com/v1")` |
| chercher | `cat.search(collections=["sentinel-2-l2a"], bbox=..., datetime=..., query={"eo:cloud_cover": {"lt": 20}})` |
| charger un cube | `odc.stac.load(items, bands=[...], resolution=30, chunks={"x": 1024, "y": 1024})` |
| calculer | `resultat.compute()` |

## scikit-learn et PyTorch (chapitres 6 à 8)

| Je veux… | J'écris… |
| --- | --- |
| une forêt aléatoire | `RandomForestClassifier(n_estimators=200, random_state=0)` |
| une validation par blocs | `cross_val_predict(modele, X, y, cv=GroupKFold(5), groups=blocs)` |
| des probabilités | `method="predict_proba"` |
| calibrer | `CalibratedClassifierCV(modele, method="isotonic", cv=3)` |
| une couche de convolution | `nn.Conv2d(entrees, sorties, 3, padding=1)` |
| un pas d'entraînement | `opt.zero_grad(); perte.backward(); opt.step()` |
