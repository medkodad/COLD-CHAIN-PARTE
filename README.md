# 🌡️ Cold Chain — Prédiction de température et alerte préventive

Ce TP utilise le machine learning pour **prédire la température d’une chaîne du froid 15 minutes à l’avance** et déclencher une alerte avant qu’elle ne sorte de la plage autorisée (**2 °C à 8 °C**).

## 📑 Sommaire

- [Objectif](#-objectif)
- [Données](#-données)
- [Méthodologie](#-méthodologie)
- [Résultats](#-résultats)
- [Logique d’alerte](#-logique-dalerte)
- [Installation et exécution](#-installation-et-exécution)
- [Structure du projet](#-structure-du-projet)
- [Limites et améliorations](#-limites-et-améliorations)
- [Auteur](#-auteur)

## 🎯 Objectif

Une rupture de la chaîne du froid peut dégrader des produits sensibles. Plutôt que de réagir après le dépassement du seuil, le modèle cherche à l’anticiper.

## 📊 Données

Le fichier `cold_chain.csv` contient **43 200 mesures**, une par minute (30 jours), sans valeur manquante.

| Colonne | Description |
|---|---|
| `Timestamp` | Date et heure de la mesure |
| `Temperature` | Température surveillée (°C) |
| `Humidity` | Humidité |
| `Ambient_Temp` | Température ambiante (°C) |
| `Door_Status` | État de la porte (binaire) |
| `Compressor` | État du compresseur (binaire) |
| `Power_Status` | État de l’alimentation (binaire) |

Sur l’ensemble des données, la température varie de **3,30 °C à 11,76 °C**, avec une moyenne de **4,72 °C**.

Température durant la première journée :

![Température durant la première journée](images/temperature_jour.png)

## ⚙️ Méthodologie

1. **Préparation** : conversion des dates, tri chronologique et vérification de la qualité des données.
2. **Variables d’entrée** : les 6 mesures des capteurs, plus la température 5, 10 et 15 minutes auparavant.
3. **Cible** : la température 15 minutes plus tard.
4. **Découpage temporel** : environ 80 % pour l’entraînement (34 521 lignes) et 20 % pour le test (8 634 lignes), sans mélange. Un écart de 15 lignes évite que les cibles d’entraînement débordent sur la période de test.
5. **Modèles** : régression linéaire et Random Forest (`n_estimators=30`, `max_depth=12`, `random_state=42`).

## 📈 Résultats

Métrique : **MAE** (erreur absolue moyenne) sur le jeu de test. Plus elle est basse, mieux c’est.

| Modèle | MAE (°C) |
|---|---|
| Référence (température future = température actuelle) | 0,757 |
| Régression linéaire | 0,430 |
| **Random Forest** | **0,251** |

Le Random Forest réduit l’erreur d’environ **67 %** par rapport à la référence.

Régression linéaire, 300 premières minutes du test :

![Température réelle et prédite](images/prediction_regression.png)

## 🚨 Logique d’alerte

| Condition | Message |
|---|---|
| Température actuelle hors de [2 ; 8] °C | `Incident actuel` |
| Température prédite hors de [2 ; 8] °C | `Alerte preventive` |
| Sinon | `Situation normale` |

Exemple sur la dernière mesure :

```
Actuelle : 3.80 °C
Dans 15 min : 4.42 °C
Situation normale
```

## 🚀 Installation et exécution

### Google Colab (recommandé)

1. Ouvrir `TP_Cold_Chain.ipynb` dans [Google Colab](https://colab.research.google.com/).
2. Exécuter les cellules dans l’ordre.
3. Importer `cold_chain.csv` quand la cellule le demande (garder exactement ce nom).

### En local

```bash
git clone https://github.com/<votre-utilisateur>/<nom-du-repo>.git
cd <nom-du-repo>
pip install pandas matplotlib scikit-learn jupyter
jupyter notebook TP_Cold_Chain.ipynb
```

En local, placer `cold_chain.csv` à côté du notebook et supprimer ces deux lignes, propres à Colab :

```python
from google.colab import files
uploaded = files.upload()
```

## 📁 Structure du projet

```
.
├── TP_Cold_Chain.ipynb
├── cold_chain.csv
├── README.md
└── images/
    ├── temperature_jour.png
    └── prediction_regression.png
```

## 🔭 Limites et améliorations

- Évaluer la détection des alertes (précision, rappel) : une MAE faible ne garantit pas que les dépassements sont détectés.
- Utiliser une validation croisée temporelle (`TimeSeriesSplit`).
- Tester d’autres modèles (Gradient Boosting, LSTM).
- Sauvegarder le modèle et le brancher sur des capteurs en temps réel.

## 👤 Auteur

**Mohammed Kodad** — élève ingénieur en Génie Informatique, EHEIM Oujda.
