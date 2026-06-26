# MECHA — Solution IA de maintenance prédictive industrielle

Prototype fonctionnel développé dans le cadre de la MSPR EPSI (RNCP36582), validant **Bloc 2 (TPRE822) + Bloc 4 (TPRE841)** en une seule soutenance.

L'entreprise fictive MECHA fabrique des pièces mécaniques de haute précision (automobile, aéronautique) sur 5 usines (France / Espagne). Le projet démontre la valeur de l'IA pour anticiper les pannes machines, réduire les arrêts non planifiés et consolider le pilotage industriel multi-sites.

---

## Objectif

La solution répond aux deux besoins exprimés dans le cahier des charges :

- **Classification** de l'état des machines : fonctionnement normal / à risque.
- **Prédiction d'un indicateur de dégradation** : le RUL (Remaining Useful Life), temps restant avant défaillance.

Les résultats des modèles sont exposés via une **API REST** et restitués dans un **dashboard métier**, avec un système d'alertes paramétrable.

---

## Architecture de la solution

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  Sources     │     │  Pipeline    │     │  Modèles IA  │     │ Restitution  │
│              │     │  données     │     │              │     │              │
│ AI4I 2020    │ ──> │ Bronze       │ ──> │ - XGBoost    │ ──> │ - API REST   │
│ (adapté      │     │ Silver       │     │   classif.   │     │   (FastAPI)  │
│  MECHA)      │     │ Gold         │     │ - XGBoost    │     │ - Dashboard  │
│              │     │ (médaillon)  │     │   RUL        │     │   (Streamlit)│
│              │     │              │     │ - LSTM/RNN/AE│     │ - Alertes    │
│              │     │              │     │   (explo DL) │     │   (rules)    │
└──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
```

Conteneurisation via **Docker**, intégration continue via **GitHub Actions**.

---

## Structure du repository

```
mspr-mecha/
│
├── data/                              # Datasets (CSV)
│   ├── ai4i2020.csv                   # Dataset brut original (AI4I 2020)
│   ├── mecha_raw.csv                  # Dataset adapté MECHA (avant nettoyage)
│   └── mecha_clean.csv                # Dataset nettoyé et enrichi (27 colonnes)
│
├── notebooks/                         # Notebooks Jupyter
│   ├── 01_preprocessing.ipynb         # Nettoyage et feature engineering (Hiba)
│   ├── 02_eda.ipynb                   # Analyse exploratoire (Masseyni)
│   ├── 03_classification_rf.ipynb     # Modèle de classification (Masseyni)
│   ├── 04_rul_regression.ipynb        # Modèle RUL (Masseyni)
│   ├── 05_validation.ipynb            # Validation croisée (Cérine)
│   └── 06_deep_learning.ipynb         # Exploration LSTM/RNN/AutoEncoder (Hiba)
│
├── api/                               # API REST (FastAPI)
│   └── main.py                        # Endpoints /health, /predict/classification, /predict/rul
│
├── app/                               # Application métier
│   └── dashboard.py                   # Dashboard Streamlit (3 vues)
│
├── models/                            # Modèles entraînés (.joblib)
│   ├── clf_rf.joblib                  # Modèle XGBoost de classification
│   └── rul_rf.joblib                  # Modèle XGBoost de régression RUL
│
├── config/                            # Fichiers de configuration
│   └── rules.yaml                     # Seuils d'alerte et règles métier
│
├── docker/                            # Conteneurisation
│   └── Dockerfile                     # Image Docker Python 3.10
│
├── docs/                              # Documentation
│   ├── dictionnaire_donnees.md        # Description détaillée des colonnes
│   ├── correspondance_noms_dataset.md # Correspondance noms techniques ⇔ métier
│   ├── documentation_technique.md     # Documentation compilée
│   ├── guide_utilisateur.md           # Guide pour les équipes métier
│   ├── conduite_changement.md         # Plan de conduite du changement
│   ├── plan_tests_tpre841.md          # Plan de tests fonctionnels
│   ├── rapport_validation_globale.md  # Validation complète de la solution
│   └── prompts_ia.md                  # Traçabilité des utilisations d'IA générative
│
├── requirements.txt                   # Dépendances Python
└── README.md                          # Ce fichier
```

---

## Données

Le projet s'appuie sur le **AI4I 2020 Predictive Maintenance Dataset** (UCI Machine Learning Repository, domaine public), adapté au contexte industriel de MECHA.

- 10 000 observations, enrichies à 27 colonnes.
- Adaptation MECHA : multi-sites (Bordeaux FR-1 / Valence ES-1), horodatage, temps de cycle simulé, KPI industriels (TRS, disponibilité, RUL…), dérive artificielle injectée sur un site.
- Taux de pannes : 3,4 % (jeu déséquilibré, réaliste en contexte industriel).

Préparation selon une **architecture médaillon Bronze → Silver → Gold**. Détail complet dans `docs/documentation_technique.md` et `docs/dictionnaire_donnees.md`.

---

## Modèles IA

### Modèles retenus pour la solution (en production dans l'API)

| Tâche | Modèle retenu | Performance (test) |
|-------|---------------|--------------------|
| Classification (normal / à risque) | **XGBoost** tuné | F1 0.76 · Recall 0.76 · ROC AUC 0.96 |
| Régression RUL | **XGBoost** tuné | MAE 6.98 min · R² 0.78 |

Cible de classification : `Machine failure`. Cible de régression : `RUL_minutes`.
Sélection après comparaison (notebooks 03 et 04) :

- **Classification** — comparés : Logistic Regression, Random Forest, XGBoost. Critère : F1-score sur la classe « à risque » + ROC AUC, sur données déséquilibrées (`scale_pos_weight`). XGBoost retenu (meilleur compromis recall/précision après tuning par `GridSearchCV`).
- **RUL** — comparés : Ridge Regression, Random Forest, XGBoost. Critère : MAE / RMSE / R². Split `GroupShuffleSplit` par machine (aucune fuite). XGBoost retenu après tuning.

### Exploration Deep Learning (notebook 06)

Le dataset possédant une dimension temporelle (cycles de dégradation par machine), des modèles séquentiels ont été testés et comparés aux modèles de production.

**Régression RUL** (même cible et même split que le notebook 04, comparaison directe) :

| Modèle | MAE (min) | R² |
|--------|-----------|-----|
| XGBoost (production) | 6.98 | 0.78 |
| **LSTM** (window=12, optimisé) | **5.85** | **0.79** |
| RNN simple | 27.1 | < 0 (instable) |

Le LSTM, après recherche d'hyperparamètres, atteint le niveau de XGBoost (et le dépasse légèrement en MAE) : la dégradation étant un phénomène temporel, le séquentiel y est pertinent.

**Classification — approche exploratoire reformulée.** Sur la cible instantanée `Machine failure`, les modèles séquentiels sont peu performants (la panne instantanée n'a pas de signature temporelle anticipable). La cible a donc été reformulée en **panne imminente** (`RUL ≤ 10 min`), cadrage plus proche du besoin métier (anticiper plutôt que constater) :

| Modèle | F1 | Recall | Précision | ROC AUC |
|--------|-----|--------|-----------|---------|
| LSTM (panne imminente ≤10 min) | 0.79 | 0.77 | 0.82 | 0.93 |
| RNN (panne imminente ≤10 min) | 0.74 | 0.79 | 0.69 | 0.89 |
| AutoEncoder (détection anomalies, bonus) | 0.35 | 0.51 | 0.27 | 0.59 |

> **Note de cohérence.** La classification DL utilise une cible différente (« panne imminente », `RUL ≤ H`) de la classification de production (« panne instantanée », `Machine failure`). Les deux ne sont donc pas directement comparables : le notebook 06 est une **étude exploratoire** démontrant l'intérêt et les limites du séquentiel, pas un remplacement des modèles de l'API. Le modèle déployé reste XGBoost.

Démarche d'optimisation tracée dans le notebook 06 : recherche d'hyperparamètres (taille de fenêtre, unités, learning rate, horizon), poids de classe adouci, optimisation du seuil de décision sur le F1, entraînement reproductible (graines fixées), split sans fuite.

---

## Installation

```bash
# Cloner le dépôt
git clone <url-du-repo>
cd mspr-mecha

# Créer un environnement virtuel (recommandé)
python -m venv venv
source venv/bin/activate          # Linux/Mac
venv\Scripts\activate             # Windows

# Installer les dépendances
pip install -r requirements.txt
```

---

## Lancer l'API

```bash
uvicorn api.main:app --reload
```

L'API est disponible sur `http://localhost:8000`.
Documentation interactive (Swagger) : `http://localhost:8000/docs`.

### Endpoints

| Méthode | Endpoint | Description |
|---------|----------|-------------|
| GET | `/health` | Vérifie que l'API tourne et que les modèles sont chargés |
| POST | `/predict/classification` | État machine (normal / à risque) + probabilité |
| POST | `/predict/rul` | RUL estimé (en minutes et en heures) |

### Exemple de requête

```bash
curl -X POST "http://localhost:8000/predict/rul" \
  -H "Content-Type: application/json" \
  -d '{
    "air_temperature_k": 298.1,
    "process_temperature_k": 308.6,
    "rotational_speed_rpm": 1551,
    "torque_nm": 42.8,
    "tool_wear_min": 108,
    "cycle_time": 58.4,
    "type": "M",
    "factory": "Bordeaux FR-1"
  }'
```

---

## Lancer le dashboard

```bash
streamlit run app/dashboard.py
```

Le dashboard restitue les prédictions des modèles, les KPI industriels et les alertes (seuils définis dans `config/rules.yaml`).

---

## Déploiement (Docker)

```bash
# Construire l'image
docker build -t mecha-api -f docker/Dockerfile .

# Lancer le conteneur
docker run -p 8000:8000 mecha-api
```

---

## Répartition des compétences (Bloc 4 — TPRE841)

| Code | Compétence | Membre référent |
|------|------------|-----------------|
| C1 | Besoins métier (interviews) | Amine |
| C2 | Architecture applicative | Amine |
| C3 | Développement | Masseyni |
| C4 | Solution intégrée | Masseyni + Manal |
| C5 | Tests fonctionnels | Cérine |
| C6 | Intégration continue | Cérine |
| C7 | Conformité fonctionnelle | Cérine |
| C8 | Conduite du changement | Manal |

---

## Documentation

Toute la documentation détaillée est disponible dans le dossier `docs/`.

| Fichier | Contenu | Public |
|---------|---------|--------|
| `dictionnaire_donnees.md` | Description de chaque colonne du dataset | Technique |
| `correspondance_noms_dataset.md` | Correspondance noms techniques ⇔ métier | Mixte |
| `documentation_technique.md` | Documentation complète du projet | Technique |
| `guide_utilisateur.md` | Guide pour les équipes maintenance | Métier |
| `conduite_changement.md` | Plan de déploiement et formation | Direction |
| `plan_tests_tpre841.md` | Cas de tests et résultats | Technique |
| `rapport_validation_globale.md` | Validation complète de la solution | Mixte |
| `prompts_ia.md` | Traçabilité des utilisations d'IA générative | Technique |

---

## Stack technique

Python 3.10 · pandas · numpy · scikit-learn · XGBoost · TensorFlow/Keras (Deep Learning) · FastAPI · Streamlit · Docker · GitHub Actions.
