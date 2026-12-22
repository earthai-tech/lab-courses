# Données du manuel

| Fichier | Contenu | Source |
| --- | --- | --- |
| `abidjan_s2_20231220.npz` | extrait Sentinel-2 L2A de 300 × 300 pixels à 10 m (Plateau, lagune Ébrié, Treichville), bandes bleu, vert, rouge, PIR (réflectance × 10 000) et couche SCL ; scène S2B_30NUL_20231220 ; coin nord-ouest `x0`, `y0` en UTM 30 N (EPSG:32630) | Copernicus Sentinel-2 (ESA), via Earth Search (AWS) |
| `regions_relief.csv` | 33 régions : district, superficie (km²), altitudes moyenne, minimale et maximale (m) | Copernicus DEM GLO-30 ramené à 0,0025° (≈ 280 m) ; limites geoBoundaries (CC BY 4.0) |
| `regions_occupation_sol.csv` | 33 régions : part (%) des classes ESA WorldCover (arbres, arbustes, prairie, cultures, bâti, sol nu, eau, zones humides, mangroves) | ESA WorldCover 2021 v200 (CC BY 4.0), classe majoritaire à 0,0025° |
| `civ_districts.geojson` | 14 districts de Côte d'Ivoire (polygones, EPSG:4326) | geoBoundaries ADM1 (CC BY 4.0) |
| `civ_regions.geojson` | 33 régions de Côte d'Ivoire (polygones, EPSG:4326) | geoBoundaries ADM2 (CC BY 4.0) |
| `yamoussoukro_s2_2021.npz` | composite médian Sentinel-2 L2A (déc. 2020 – fév. 2021, nuages < 40 %) de 557 × 556 pixels à 60 m autour de Yamoussoukro, EPSG:32630 ; bandes bleu, vert, rouge, PIR, SWIR1, SWIR2 (réflectance × 10 000, 0 = sans donnée) et `lab`, classes ESA WorldCover 2021 sur la même grille | Copernicus Sentinel-2 (ESA) via Earth Search ; ESA WorldCover 2021 v200 (CC BY 4.0) |
| `abidjan_mnt_occupation.npz` | district d'Abidjan à 60 m en UTM 30 N : altitude `z_dm` en décimètres (−32768 = hors district) et classe ESA WorldCover `occ` | Copernicus DEM GLO-30 (© DLR, Airbus, ESA) ; ESA WorldCover 2021 v200 (CC BY 4.0) ; limites geoBoundaries |
| `man_mnt_occupation.npz` | région de Man (7,25–7,60° N ; 7,35–7,75° O) à 60 m en UTM 29 N : altitude `z_m` en mètres et classe WorldCover `occ` | Copernicus DEM GLO-30 ; ESA WorldCover 2021 v200 |
| `tai_hansen.npz` | carré 5,4–6,0° N ; 7,0–7,6° O, un pixel sur deux (≈ 60 m) : `couvert2000` (%) et `perte_annee` (1 = 2001 … 24 = 2024) | Hansen *et al.* (2013), Global Forest Change v1.12 (CC BY 4.0) |

Les tableaux régionaux sont des ordres de grandeur calculés pour l'enseignement, pas des statistiques officielles.
