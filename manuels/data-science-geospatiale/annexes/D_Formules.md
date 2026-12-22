# Annexe D · Formules

## Indices spectraux (Sentinel-2)

| Indice | Formule | Bandes Sentinel-2 | Lecture |
| --- | --- | --- | --- |
| NDVI | (PIR − R) / (PIR + R) | B08, B04 | > 0,5 végétation dense ; < 0 eau |
| NDWI (McFeeters) | (V − PIR) / (V + PIR) | B03, B08 | > 0 eau libre |
| MNDWI | (V − SWIR1) / (V + SWIR1) | B03, B11 | eau, moins sensible au bâti |
| NDBI | (SWIR1 − PIR) / (SWIR1 + PIR) | B11, B08 | > 0 bâti et sols nus |

Réflectance Sentinel-2 L2A : ρ = (valeur + décalage) / 10 000, avec un décalage de −1000 pour les images traitées depuis janvier 2022 (version de traitement 04.00 et suivantes).

## Validation d'une classification

Avec la matrice de confusion n(i, j) (ligne i = vraie classe, colonne j = classe prédite) et N pixels de test :

- **précision globale** = Σ n(i, i) / N
- **rappel** de la classe k = n(k, k) / Σⱼ n(k, j)
- **précision** de la classe k = n(k, k) / Σᵢ n(i, k)
- **F1** = 2 × précision × rappel / (précision + rappel)
- **IoU** de la classe k = n(k, k) / (Σⱼ n(k, j) + Σᵢ n(i, k) − n(k, k)) ; **mIoU** = moyenne des IoU

## Incertitude et calibration

- **confiance** d'un pixel = maxₖ pₖ
- **ECE** = Σ_b (n_b / N) × | confiance moyenne_b − précision_b | sur les tranches b de confiance
- **score de Brier** = (1/N) Σᵢ Σₖ (pᵢₖ − yᵢₖ)², avec yᵢₖ = 1 pour la vraie classe, 0 sinon
- **surface corrigée** de la classe j = Σᵢ Aᵢ × nᵢⱼ / nᵢ, où Aᵢ est la surface cartographiée en classe i et nᵢⱼ / nᵢ la part des pixels de la classe i qui sont vraiment j (Olofsson et al., 2014)

## Erreurs d'un modèle continu

- **RMSE** = √( (1/N) Σ (prévu − observé)² )
- **biais** = (1/N) Σ (prévu − observé)

## Croissance

- **taux annuel moyen** sur n années : r = (fin / début)^(1/n) − 1
- **temps de doublement** = ln 2 / ln(1 + r) ≈ 70 / (r en %)

## Calcul parallèle

Avec une part séquentielle s du calcul (entre 0 et 1) et p cœurs :

- **loi d'Amdahl** (problème de taille fixe) : accélération = 1 / (s + (1 − s) / p), limitée à 1 / s
- **loi de Gustafson** (problème qui grandit avec p) : accélération = s + (1 − s) × p
- **efficacité** = accélération / p ; **coût** = temps × nombre de cœurs (en heures·cœurs)

## Surfaces

- pixel carré de côté c (m) : c² / 10⁶ km²
- pixel en degrés de pas Δ à la latitude φ : (Δ × 111,32 × cos φ) × (Δ × 110,57) km²
