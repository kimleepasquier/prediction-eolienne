# Prévision de la production d'une éolienne

Projet de cours réalisé en novembre 2025, pour prendre en main les séries temporelles et des modèles de prédiction (repris et amélioré en décembre 2026).

**Question :** peut-on prévoir la production d'une éolienne 1 h, 6 h et 24 h à l'avance, et à partir de quand un modèle de machine learning est-il vraiment utile ?

## Résultats

Erreur moyenne sur les 10 % de données les plus récentes. La production va de 0 à 1.

| Modèle | 1 h | 6 h | 24 h |
|---|---|---|---|
| Modèle de référence | 0,025 | 0,132 | 0,281 |
| XGBoost avec lags | 0,008 | 0,098 | 0,258 |
| LSTM sans la météo | 0,009 | 0,102 | 0,254 |

Le modèle de référence reprend la dernière production connue. Les modèles deviennent vraiment utiles à 6 h, avec environ un quart d'erreur en moins. À 24 h, aucun n'est bon.

## Limites

- Pour 78 % des heures, la production varie au même rythme que l'heure d'avant. Certaines valeurs ont sans doute été calculées entre deux mesures, ce qui facilite la prévision à 1 h.
- Une seule éolienne est étudiée.
- Le test à 6 h et 24 h n'utilise pas de prévisions météo.

## Lancer le projet

1. Installer les bibliothèques : `pip install -r requirements.txt`
2. Ouvrir `prevision_eoliennes.ipynb` et cliquer sur « Run All ».

## Données

[Wind Power Generation Data (Kaggle)](https://www.kaggle.com/datasets/mubashirrahim/wind-power-generation-data-forecasting), licence CC0, fichier `Location1.csv`.

J'ai utilisé une IA pour corriger la méthode, ajouter le test à 6 h et 24 hS.
