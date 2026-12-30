# Détection d'anomalies de pression dans un tuyau

## Objectif
Repérer des pressions anormalement hautes ou basses et comparer deux méthodes de détection.

## Réalisation étape par étape

### 1. Simulation des données
- 300 mesures normales générées selon une loi normale (moyenne 100, écart-type 10)
- 10 anomalies hautes (130 à 150) et 5 anomalies basses (50 à 70)
- Graine aléatoire fixée à 42 pour obtenir les mêmes résultats à chaque exécution

### 2. Préparation
Les 315 mesures sont placées dans un tableau pandas, avec une date par mesure à partir du 3 juin 2025. Les anomalies sont à la fin de la série.

### 3. Détection avec Local Outlier Factor (LOF)
LOF compare la densité autour de chaque valeur à celle de ses 20 plus proches voisins. Un point beaucoup plus isolé est signalé comme anomalie. La comparaison porte sur les valeurs de pression, pas sur leur ordre dans le temps.

### 4. Détection avec les écarts-types
Une mesure est signalée si elle s'éloigne de la moyenne de plus de 3 écarts-types.

### 5. Visualisation
Un graphique affiche la courbe de pression, les anomalies LOF en points rouges et celles du seuil en croix orange.

### 6. Analyse des résultats
| Méthode | Anomalies trouvées (sur 15) | Fausses alertes |
|---|---|---|
| LOF | 15 | 13 |
| 3 écarts-types | 7 | 0 |

LOF trouve toutes les anomalies mais produit plus de fausses alertes. Le seuil n'en produit aucune, mais manque 8 anomalies.

## Limites et améliorations
- Tester sur des mesures réelles de capteurs
- Essayer d'autres réglages (nombre de voisins, seuil)
- Tenir compte de l'évolution dans le temps

## Outils
Python, NumPy, pandas, Matplotlib, scikit-learn, SciPy

## Auteur
Hyacinthe Tsele Beyala
