# Boîte à outils ETL & Audit de GED (Migration de données)

Ensemble de scripts et notebooks Python (Pandas / OpenPyXL) dédiés à l'audit de serveurs de fichiers, au nettoyage de bases de données hétérogènes et à la préparation de fichiers d'import lors de projets de migration de données SaaS.

## Modules & Cas d'usage

### 1. Audit d'arborescence & Gestion documentaire (GED)
* **Cartographie & Catalogue** : scan complet d'arborescences cibles avec inventaire des extensions, calcul du poids des fichiers et génération automatique d'identifiants uniques.
* **Contrôle des contraintes techniques** : détection et découpage des lots dépassant un seuil de taille critique (ex. 180 Mo), suppression des dossiers vides et nettoyage des espaces parasites dans les chemins.
* **Extraction ciblée** : filtrage et copie sélective de documents ou d'archives selon des règles métiers.

### 2. Nettoyage & Normalisation de données (ETL)
* **Qualité des données** : détection et suppression des doublons d'identifiants, purge des valeurs nulles/vides et normalisation d'encodage (HTML vers UTF-8).
* **Restructuration de tableaux** : découpage de DataFrames volumineux en lots (`SPLITER DF`), éclatement de cellules multi-valuées en lignes (parties/contreparties, adresses/mandats) et comparaison différentielle de fichiers Excel (`compare_xlsx`).

### 3. Mappage & Réconciliation de référentiels
* **Transcodification** : conversion automatique de labels métiers en identifiants techniques via des dictionnaires Excel.
* **Matching de personnes/entités** : réconciliation de noms inversés ou proches (`Name_Matcher_Notebook`).

## Stack technique
* **Langage** : Python 3.x
* **Manipulation de données** : `pandas`, `numpy`, `openpyxl`
* **Système & Fichiers** : `os`, `pathlib`, `shutil`, `json`, `re`
