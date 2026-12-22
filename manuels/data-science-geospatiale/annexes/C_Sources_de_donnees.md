# Annexe C · Sources de données

Toutes les données du manuel sont gratuites. Vérifiez la licence avant de republier une carte : la plupart demandent seulement de **citer la source**.

| Source | Contenu | Résolution | Dates | Licence | Accès |
| --- | --- | --- | --- | --- | --- |
| **Sentinel-2 L2A** (ESA, Copernicus) | réflectance de surface, 13 bandes, couche SCL | 10, 20, 60 m | depuis 2015-2017, tous les 5 jours | libre (citer « Copernicus Sentinel data ») | catalogue STAC Earth Search (AWS), Copernicus Data Space, Microsoft Planetary Computer |
| **Copernicus DEM GLO-30 / GLO-90** | modèle numérique de **surface** | 30 m / 90 m | acquisitions TanDEM-X 2011-2015 | libre, citer © DLR, Airbus, ESA | COG sur AWS : `copernicus-dem-30m`, `copernicus-dem-90m` |
| **ESA WorldCover** | occupation du sol, 11 classes | 10 m | 2020, 2021 | CC BY 4.0 | COG sur AWS : `esa-worldcover` |
| **Hansen Global Forest Change** (Univ. du Maryland) | couvert arboré 2000, perte annuelle, gain | 30 m | 2000-2024 (v1.12) | CC BY 4.0 | tuiles 10° × 10° sur Google Cloud Storage ; Global Forest Watch |
| **GHSL** (Commission européenne, JRC) | surface bâtie, population, degré d'urbanisation | 10 m à 1 km | 1975-2030, tous les 5 ans | libre, citer le JRC | site du JRC (jeodpp.jrc.ec.europa.eu) |
| **CHIRPS** (UCSB) | pluie journalière à mensuelle | 0,05° (≈ 5,5 km) | depuis 1981 | domaine public | data.chc.ucsb.edu |
| **geoBoundaries** | limites administratives (pays, régions, départements) | vecteur | mises à jour régulières | CC BY 4.0 (Côte d'Ivoire) | geoboundaries.org, API et GitHub |
| **OpenStreetMap** | routes, bâtiments, points d'intérêt | vecteur | en continu | ODbL (citer « © OpenStreetMap contributors ») | geofabrik.de, Overpass |

## Données fournies avec le manuel

Les petits fichiers du dossier `data/` du dépôt (moins de 10 Mo en tout) permettent de faire tous les exercices sans connexion rapide. Leur origine et leur traitement sont décrits dans `data/README.md`.

## Conseils

- Notez pour chaque donnée : le **nom exact** du produit et sa **version**, la **date** de téléchargement, l'**emprise** et la **licence**.
- Un produit modélisé (WorldCover, Hansen, GHSL) a sa propre précision : cherchez le rapport de validation et citez-le.
- Préférez les formats lisibles par fenêtre (COG, Zarr, GeoParquet) : vous ne téléchargez que ce dont vous avez besoin.
