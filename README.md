# Prévision de l'inflation au Maroc

Prévision de l'inflation en glissement annuel à 1, 3 et 6 mois par machine learning.

## Méthode
- Références : naïve et ARIMA
- Modèles : Ridge et XGBoost, un par horizon
- Test : 24 derniers mois, découpage temporel
- Évaluation : MAE, RMSE ; interprétation avec SHAP

## Structure
- `data/` : jeu de données
- `notebooks/inflation.ipynb` : analyse complète
- `results/` : tableaux et graphiques générés
- `docs/` : cahier des charges

## Lancer le projet
```bash
pip install -r requirements.txt
jupyter notebook notebooks/inflation.ipynb
```

## Résultats
À compléter après exécution.

## Limites
- Environ 220 observations mensuelles seulement
- Données de Bank Al-Maghrib (change du dirham, taux, masse monétaire) non intégrées

## Équipe
- Personne A : données, références, évaluation
- Personne B : modèles, interprétation
