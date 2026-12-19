# ImmoMaroc Analytics — Analyse du marché immobilier marocain

## Présentation du projet

ImmoMaroc Analytics est un projet de Machine Learning visant à analyser le marché immobilier marocain à partir des caractéristiques des biens immobiliers.

L'objectif est d'explorer les données, prédire les prix des biens et identifier différents groupes de biens immobiliers.

## Objectifs

- Explorer et nettoyer les données immobilières.
- Préparer les données pour le Machine Learning.
- Prédire les prix immobiliers.
- Classifier les biens selon leur catégorie de prix.
- Segmenter les biens immobiliers avec le clustering.
- Visualiser et interpréter les résultats.

## Technologies utilisées

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Méthodologie

### 1. Exploration et nettoyage des données
- Analyse des informations générales.
- Identification des valeurs manquantes.
- Vérification des doublons.
- Traitement des valeurs manquantes.

### 2. Feature Engineering
- Label Encoding.
- Standardisation des variables numériques.
- Création de nouvelles variables.

### 3. Régression
Utilisation de Linear Regression pour prédire le prix des biens immobiliers (`prix_mad`).

Évaluation avec MAE, MSE et R².

### 4. Classification
Comparaison de quatre algorithmes :
- SVM
- KNN
- Decision Tree
- Random Forest

Évaluation avec Accuracy, Precision, Recall et F1-score.

### 5. Clustering
Utilisation de KMeans pour segmenter les biens immobiliers en groupes similaires.

Utilisation de la méthode du coude et du Silhouette Score.

### 6. Visualisation des données
Création de graphiques pour analyser :
- La distribution des prix.
- Les catégories de prix.
- Les corrélations entre les variables.
- Les clusters immobiliers.
- Les résidus du modèle de régression.

## Structure du projet

```text
ImmoMaroc-Analytics/
│
├── data/
│   └── immobilier_maroc.csv
│
├── notebooks/
│   └── ImmoMaroc_Analytics_GitHub.ipynb
│
├── images/
│   └── Visualisations du projet
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Installation et utilisation

1. Cloner le dépôt :

```bash
git clone URL_DU_REPOSITORY
```

2. Installer les dépendances :

```bash
pip install -r requirements.txt
```

3. Ouvrir le notebook avec Jupyter Notebook.

4. Exécuter les cellules dans l'ordre.

## Résultats

Le projet permet de comparer plusieurs modèles de Machine Learning et d'explorer différentes approches d'analyse du marché immobilier marocain.

## Auteur

Projet réalisé dans le cadre de la formation en Intelligence Artificielle, option Data Analyst.