# Data science géospatiale · Manuel de l'étudiant

Manuel **gratuit** qui accompagne le cours de data science géospatiale : il part de zéro en
programmation et suit le cours séance par séance. Chaque chapitre est un notebook à ouvrir dans
Google Colab ou Jupyter ; un PDF rassemble les chapitres pour la lecture et l'impression.

**Manuel complet en un seul PDF** (196 pages, table des matières, solutions des exercices impairs et annexes) :
[`pdf/Manuel_complet.pdf`](pdf/Manuel_complet.pdf).

## Partie 0 · Python à partir de zéro

| Chapitre | Notebook | Colab |
| --- | --- | --- |
| 0.1 Jupyter, Colab et Python | [`0.1_Jupyter_Colab_Python`](notebooks/0.1_Jupyter_Colab_Python.ipynb) | [ouvrir](https://colab.research.google.com/github/earthai-tech/lab-courses/blob/main/manuels/data-science-geospatiale/notebooks/0.1_Jupyter_Colab_Python.ipynb) |
| 0.2 NumPy : l'image est un tableau | [`0.2_NumPy_image_tableau`](notebooks/0.2_NumPy_image_tableau.ipynb) | [ouvrir](https://colab.research.google.com/github/earthai-tech/lab-courses/blob/main/manuels/data-science-geospatiale/notebooks/0.2_NumPy_image_tableau.ipynb) |
| 0.3 pandas et Matplotlib | [`0.3_pandas_Matplotlib`](notebooks/0.3_pandas_Matplotlib.ipynb) | [ouvrir](https://colab.research.google.com/github/earthai-tech/lab-courses/blob/main/manuels/data-science-geospatiale/notebooks/0.3_pandas_Matplotlib.ipynb) |

PDF de la partie 0 (43 pages, avec les sorties et les solutions des exercices impairs) :
[`pdf/Partie0_Python_a_partir_de_zero.pdf`](pdf/Partie0_Python_a_partir_de_zero.pdf).

## Partie 1 · Les données géospatiales

| Chapitre | Notebook | Colab |
| --- | --- | --- |
| 1.1 Science des données et Big Data géospatial | [`1.1_Big_Data_geospatial`](notebooks/1.1_Big_Data_geospatial.ipynb) | [ouvrir](https://colab.research.google.com/github/earthai-tech/lab-courses/blob/main/manuels/data-science-geospatiale/notebooks/1.1_Big_Data_geospatial.ipynb) |
| 1.2 Trouver et lire les images dans le cloud (STAC, COG) | [`1.2_STAC_COG_images_cloud`](notebooks/1.2_STAC_COG_images_cloud.ipynb) | [ouvrir](https://colab.research.google.com/github/earthai-tech/lab-courses/blob/main/manuels/data-science-geospatiale/notebooks/1.2_STAC_COG_images_cloud.ipynb) |
| 1.3 Vecteur et raster ensemble | [`1.3_Vecteur_et_raster`](notebooks/1.3_Vecteur_et_raster.ipynb) | [ouvrir](https://colab.research.google.com/github/earthai-tech/lab-courses/blob/main/manuels/data-science-geospatiale/notebooks/1.3_Vecteur_et_raster.ipynb) |

PDF de la partie 1 (38 pages) : [`pdf/Partie1_Donnees_geospatiales.pdf`](pdf/Partie1_Donnees_geospatiales.pdf).
Les chapitres 1.2 et 1.3 lisent les images Sentinel-2 et le MNT Copernicus directement dans le cloud : il faut une connexion internet.

## Partie 2 · Passer à l'échelle

| Chapitre | Notebook | Colab |
| --- | --- | --- |
| 4 Dask et les cubes de données | [`2.1_Dask_cubes_de_donnees`](notebooks/2.1_Dask_cubes_de_donnees.ipynb) | [ouvrir](https://colab.research.google.com/github/earthai-tech/lab-courses/blob/main/manuels/data-science-geospatiale/notebooks/2.1_Dask_cubes_de_donnees.ipynb) |
| 5 Le calcul haute performance (HPC) | [`2.2_Calcul_haute_performance`](notebooks/2.2_Calcul_haute_performance.ipynb) | [ouvrir](https://colab.research.google.com/github/earthai-tech/lab-courses/blob/main/manuels/data-science-geospatiale/notebooks/2.2_Calcul_haute_performance.ipynb) |

PDF de la partie 2 (24 pages) : [`pdf/Partie2_Passer_a_l_echelle.pdf`](pdf/Partie2_Passer_a_l_echelle.pdf).
Le chapitre 5 ne demande pas de compte sur un supercalculateur : les mesures sont fournies.

## Partie 3 · Apprendre et douter

| Chapitre | Notebook | Colab |
| --- | --- | --- |
| 6 Classer l'occupation du sol et valider honnêtement | [`3.1_Classification_validation_spatiale`](notebooks/3.1_Classification_validation_spatiale.ipynb) | [ouvrir](https://colab.research.google.com/github/earthai-tech/lab-courses/blob/main/manuels/data-science-geospatiale/notebooks/3.1_Classification_validation_spatiale.ipynb) |
| 7 Réseaux de neurones convolutifs (CNN, U-Net) | [`3.2_Reseaux_neurones_convolutifs`](notebooks/3.2_Reseaux_neurones_convolutifs.ipynb) | [ouvrir](https://colab.research.google.com/github/earthai-tech/lab-courses/blob/main/manuels/data-science-geospatiale/notebooks/3.2_Reseaux_neurones_convolutifs.ipynb) |
| 8 Incertitude et calibration | [`3.3_Incertitude_calibration`](notebooks/3.3_Incertitude_calibration.ipynb) | [ouvrir](https://colab.research.google.com/github/earthai-tech/lab-courses/blob/main/manuels/data-science-geospatiale/notebooks/3.3_Incertitude_calibration.ipynb) |

PDF de la partie 3 (42 pages) : [`pdf/Partie3_Apprendre_et_douter.pdf`](pdf/Partie3_Apprendre_et_douter.pdf).
Les trois chapitres utilisent un composite Sentinel-2 de Yamoussoukro fourni hors ligne (2,9 Mo) : pas besoin d'accès au cloud. Le chapitre 7 utilise PyTorch, déjà installé sur Colab (CPU suffisant).

## Partie 4 · Montrer

| Chapitre | Notebook | Colab |
| --- | --- | --- |
| 9 Principes de visualisation | [`4.1_Principes_de_visualisation`](notebooks/4.1_Principes_de_visualisation.ipynb) | [ouvrir](https://colab.research.google.com/github/earthai-tech/lab-courses/blob/main/manuels/data-science-geospatiale/notebooks/4.1_Principes_de_visualisation.ipynb) |
| 10 Cartes thématiques, cartes interactives et tableaux de bord | [`4.2_Cartes_interactives_tableaux_de_bord`](notebooks/4.2_Cartes_interactives_tableaux_de_bord.ipynb) | [ouvrir](https://colab.research.google.com/github/earthai-tech/lab-courses/blob/main/manuels/data-science-geospatiale/notebooks/4.2_Cartes_interactives_tableaux_de_bord.ipynb) |

PDF de la partie 4 (25 pages) : [`pdf/Partie4_Montrer.pdf`](pdf/Partie4_Montrer.pdf).
Les deux chapitres réutilisent les données des parties précédentes, sans accès au cloud.

## Partie 5 · Du résultat à la décision

| Chapitre | Notebook | Colab |
| --- | --- | --- |
| 11 Quatre études de cas : de la carte à la décision | [`5.1_Etudes_de_cas`](notebooks/5.1_Etudes_de_cas.ipynb) | [ouvrir](https://colab.research.google.com/github/earthai-tech/lab-courses/blob/main/manuels/data-science-geospatiale/notebooks/5.1_Etudes_de_cas.ipynb) |
| 12 Données et physique : prévoir au-delà des mesures | [`5.2_Donnees_et_physique`](notebooks/5.2_Donnees_et_physique.ipynb) | [ouvrir](https://colab.research.google.com/github/earthai-tech/lab-courses/blob/main/manuels/data-science-geospatiale/notebooks/5.2_Donnees_et_physique.ipynb) |
| 13 Mener son projet : de la question à la soutenance | [`5.3_Mener_son_projet`](notebooks/5.3_Mener_son_projet.ipynb) | [ouvrir](https://colab.research.google.com/github/earthai-tech/lab-courses/blob/main/manuels/data-science-geospatiale/notebooks/5.3_Mener_son_projet.ipynb) |

PDF de la partie 5 (34 pages) : [`pdf/Partie5_Du_resultat_a_la_decision.pdf`](pdf/Partie5_Du_resultat_a_la_decision.pdf).
Les études de cas utilisent trois extraits fournis hors ligne (MNT et WorldCover d'Abidjan et de Man, Hansen autour de Taï : 2,2 Mo en tout).

## Annexes

PDF des annexes (19 pages) : [`pdf/Annexes.pdf`](pdf/Annexes.pdf). Elles se lisent aussi en ligne :

- [A · Glossaire](annexes/A_Glossaire.md) (193 termes, avec le terme anglais et le chapitre)
- [B · Aide-mémoire Python](annexes/B_Aide_memoire_Python.md)
- [C · Sources de données](annexes/C_Sources_de_donnees.md)
- [D · Formules](annexes/D_Formules.md)
- [E · Diagnostic des erreurs](annexes/E_Diagnostic_des_erreurs.md)

Les solutions des exercices impairs sont à la fin du PDF de chaque partie.

Chaque chapitre suit le même plan : le problème, ce qu'il faut savoir, la méthode pas à pas, lire et
vérifier le résultat, les erreurs fréquentes, six exercices avec vérification automatique (✅), une
fiche mémo et des lectures. Les données sont petites (moins de 3 Mo) et décrites dans
[`data/README.md`](data/README.md).

Le manuel couvre maintenant ses six parties (0 à 5) et ses annexes.

© 2026 Kouao Laurent Kouadio. Libre pour l'usage pédagogique ; pas d'usage commercial.
