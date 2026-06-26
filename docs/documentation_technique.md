# Section Data Engineering — Documentation Technique MECHA

## 1. Sources de données

### 1.1 Dataset utilisé

Le projet MECHA s'appuie sur le **AI4I 2020 Predictive Maintenance Dataset**, jeu de données public reconnu en maintenance prédictive industrielle.

| Caractéristique | Valeur |
|-----------------|--------|
| **Source officielle** | UCI Machine Learning Repository |
| **URL** | `https://archive.ics.uci.edu/ml/machine-learning-databases/00601/ai4i2020.csv` |
| **Volume** | 10 000 observations |
| **Format** | CSV (séparateur virgule, encodage UTF-8) |
| **Colonnes d'origine** | 14 |
| **Taux de pannes** | 3,4 % (dataset déséquilibré) |
| **Licence** | Domaine public, utilisation libre |

### 1.2 Choix de cette source

Le dataset AI4I 2020 a été retenu pour quatre raisons :

1. **Public et gratuit** : aucune contrainte juridique d'utilisation.
2. **Standard reconnu** : largement utilisé dans la littérature scientifique sur la maintenance prédictive.
3. **Données réalistes** : les valeurs (températures, vitesses, couple, usure) sont dans des plages physiquement cohérentes avec une machine industrielle réelle.
4. **Vérité terrain disponible** : la colonne `Machine failure` permet de valider expérimentalement les performances des modèles IA.

### 1.3 Variables d'origine

Le dataset contient trois familles de variables :

- **Identification** : `UDI` (identifiant unique), `Product ID`, `Type` (qualité L/M/H)
- **Mesures physiques** : `Air temperature [K]`, `Process temperature [K]`, `Rotational speed [rpm]`, `Torque [Nm]`, `Tool wear [min]`
- **États de panne** : `Machine failure` (cible globale) + 5 modes de défaillance détaillés (TWF, HDF, PWF, OSF, RNF)

Pour le détail complet, se référer à `docs/dictionnaire_donnees.md`.

---

## 2. Pipeline de préparation des données

Le pipeline suit l'**architecture médaillon Bronze – Silver – Gold**, standard reconnu en Big Data industriel pour structurer les transformations successives des données.

### 2.1 Vue d'ensemble

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│ AI4I 2020   │ -> │   Bronze    │ -> │   Silver    │ -> │    Gold     │
│  (source)   │    │   (brut)    │    │ (nettoyé)   │    │  (enrichi)  │
│ 10 000 × 14 │    │ 10 000 × 14 │    │ 10 000 × 14 │    │ 10 000 × 27 │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
                      df_bronze         df_clean           df_poc
                                                          (mecha_clean.csv)
```

### 2.2 Étape 1 — Exploration initiale

Avant toute transformation, une analyse exploratoire est conduite sur le dataset brut :

- **`df.info()`** : vérification des types de données
- **`df.describe()`** : statistiques descriptives (min, max, moyenne, écart-type)
- **`df.isnull().sum()`** : contrôle systématique des valeurs manquantes
- **Vérification des doublons** via la colonne `UDI`
- **Standardisation des noms de colonnes** en snake_case pour faciliter la manipulation Python

**Résultat** : le dataset AI4I 2020 est **complet et propre** (0 NaN, 0 doublon).

### 2.3 Étape 2 — Couche Bronze (simulation de données industrielles sales)

Le dataset AI4I étant parfaitement propre, il ne reflète pas la réalité industrielle où les données arrivent **toujours bruitées**. Pour démontrer la **robustesse du pipeline** face à des conditions réelles, une étape de simulation volontaire de défauts a été implémentée.

#### Défauts injectés dans `df_bronze`

| Type de défaut | Variable cible | Volume | Méthode |
|----------------|---------------|--------|---------|
| Valeurs manquantes | `Air temperature [K]` | 80 lignes | Sélection aléatoire avec `np.random.seed(42)` |
| Valeurs manquantes | `Torque [Nm]` | 60 lignes | Sélection aléatoire avec `np.random.seed(42)` |
| Valeurs aberrantes | `Rotational speed [rpm]` | 40 lignes | Valeur max × 5 |
| Valeurs aberrantes | `Tool wear [min]` | 40 lignes | Valeur max × 4 |

#### Justification métier

Ces défauts simulent des situations réelles courantes en industrie :
- **NaN** : coupures réseau, capteurs défaillants, pertes de données momentanées
- **Outliers** : capteurs détraqués, erreurs de saisie, dysfonctionnements ponctuels

### 2.4 Étape 3 — Couche Silver (nettoyage)

Le passage Bronze → Silver applique deux traitements correctifs :

#### Traitement des valeurs manquantes
- **Méthode** : remplacement par la **médiane** de chaque colonne concernée
- **Justification** : la médiane est **robuste aux valeurs extrêmes**, contrairement à la moyenne. Sur des données industrielles bruitées, elle donne une estimation plus représentative de la valeur "normale".

#### Traitement des valeurs aberrantes
- **Méthode** : **bornage par percentiles** (clipping aux 1er et 99e percentiles)
- **Justification** : préserve 98 % des données réelles tout en éliminant les valeurs extrêmes manifestement erronées. Compromis classique en monitoring industriel.

### 2.5 Étape 4 — Couche Gold (enrichissement et KPI)

À partir de `df_clean`, on construit `df_poc` qui contient l'ensemble des variables nécessaires au PoC.

#### Variables simulées (Feature Engineering)

| Variable | Description | Méthode de génération |
|----------|-------------|------------------------|
| `factory` | Site de production (Bordeaux FR-1 / Valence ES-1) | Répartition 50/50 par index |
| `machine_id` | Identifiant du cycle de vie d'outil (format `FR-1-M001` / `ES-1-M001`) | Reconstruit à partir des resets d'usure outil, par usine (voir §2.5 bis) |
| `timestamp` | Horodatage de la mesure | Plage générée à partir du 2025-01-01 08:00, pas d'1 minute |
| `date` / `heure` | Décomposition temporelle | Extraction depuis `timestamp` |
| `cycle_time` | Temps de cycle simulé (secondes) | Combinaison linéaire des mesures physiques + bruit gaussien |

#### Formule du `cycle_time`

```
cycle_time = 60 + (torque × 0.35) + (tool_wear × 0.05) − (rotational_speed × 0.01) + bruit
```

Avec un plancher de **5 secondes** (`clip(lower=5)`) pour garantir des valeurs physiquement réalistes.

#### Dérive artificielle sur Valence ES-1

Pour valider la capacité du modèle à détecter des comportements déviants, une **dérive progressive linéaire** (de +5 s à +20 s) est injectée sur les **30 % derniers points** de Valence ES-1. Bordeaux FR-1 reste sain et sert de groupe témoin.

#### KPI calculés

À partir des variables ci-dessus, six KPI industriels sont construits :

| KPI | Formule | Norme |
|-----|---------|-------|
| `availability` | 1 si `Machine failure == 0`, sinon 0 | — |
| `maintenance_flag` | 1 si au moins un mode de panne actif (TWF, HDF, PWF, OSF, RNF) | — |
| `production_rate` | `availability × (100 / cycle_time) × 100`, plafonné à 100 | — |
| `performance_rate` | `cycle_idéal / cycle_réel` (où cycle_idéal = 10e percentile) | — |
| `quality_rate` | 0,98 si machine OK, sinon 0,85 (hypothèse simplifiée) | — |
| `trs` | `availability × performance × quality × 100` | **NF E60-182** |
| `RUL_minutes` | Temps restant jusqu'à la fin du cycle de vie de l'outil (voir §2.5 bis) | — |

### 2.5 bis — Calcul du RUL (Remaining Useful Life)

Le RUL est l'indicateur cible de la tâche de régression. Il est calculé comme le
**temps restant avant la fin du cycle de vie de l'outil**, exprimé en minutes.

La logique repose sur les **cycles d'usure** : l'usure de l'outil (`Tool wear [min]`)
augmente progressivement, puis retombe brutalement lors d'un changement d'outil
(reset). Chaque période entre deux resets constitue un **cycle de vie d'outil**,
identifié par `machine_id`.

Étapes du calcul :

1. **Reconstruction des cycles** : on détecte les resets d'usure (`Tool wear` qui
   diminue d'une ligne à l'autre), groupés par usine, pour reconstituer un
   identifiant de cycle `machine_id` (format `FR-1-M001`, `ES-1-M001`, …).
2. **RUL** = différence, en minutes, entre l'horodatage de fin de cycle (dernier
   relevé du `machine_id`) et l'horodatage courant.

```
RUL_minutes = (timestamp_fin_de_cycle − timestamp_courant)  [en minutes]
```

Ce choix produit un RUL **longitudinal et réaliste** : il décroît continûment au fil
du cycle jusqu'à 0 (fin de vie / intervention), ce qui correspond au comportement
attendu d'un indicateur de dégradation et fournit une cible exploitable par les
modèles de régression (notebook 04) et les modèles séquentiels (notebook 06).

> **Note méthodologique.** Une première version du PoC approximait le RUL par une
> formule linéaire simple (`250 − tool_wear`). Elle a été remplacée par le calcul
> par cycle ci-dessus, retenu car plus cohérent avec la dynamique réelle de
> dégradation et directement utilisé par les modèles entraînés. Le pipeline produit
> désormais cette définition de bout en bout, garantissant la cohérence entre le
> dataset et les modèles.



Le pipeline produit le fichier **`data/mecha_clean.csv`** :
- **10 000 lignes × 27 colonnes**
- Données nettoyées, enrichies, prêtes à l'usage par les modèles IA
- Référence pour les notebooks suivants (`02_eda.ipynb`, `03_classification_rf.ipynb`)
---

## 3. Hypothèses de simulation

Le PoC s'appuie sur plusieurs **hypothèses de simulation** qu'il est important de documenter pour assurer la transparence des choix méthodologiques.

### 3.1 Répartition multi-sites

- **2 usines** simulées : Bordeaux FR-1 (5 000 premières lignes) et Valence ES-1 (5 000 lignes suivantes)
- Les machines (`machine_id`) sont reconstituées à partir des cycles de vie d'outil
  (resets d'usure), par usine — voir §2.5 bis
- Cette répartition permet de tester la **consolidation multi-sites** demandée par MECHA

### 3.2 Chronologie

- Horodatage à partir du **1er janvier 2025 à 08h00**, avec une mesure par minute
- Volumétrie : 10 000 minutes ≈ **7 jours de production simulée**
- Cette granularité est cohérente avec les capteurs industriels modernes

### 3.3 Formule du temps de cycle

La formule retenue pour `cycle_time` repose sur des **hypothèses physiques cohérentes** :

- ↗ **Couple élevé** → cycle plus long (la machine force davantage)
- ↗ **Usure outil élevée** → cycle plus long (outil moins efficace)
- ↗ **Vitesse de rotation élevée** → cycle plus court (productivité accrue)
- **Bruit gaussien** (σ = 2) → variabilité naturelle des machines réelles

Les coefficients (0.35, 0.05, 0.01) sont **calibrés empiriquement** pour produire des temps de cycle dans la plage 60–70 secondes, cohérente avec une machine industrielle d'usinage.

### 3.4 Dérive Valence ES-1

- Dérive **linéaire progressive** de +5 à +20 secondes
- Appliquée sur les **30 % derniers points** (1 500 observations sur 5 000)
- Simule un scénario industriel typique : usure d'outil non détectée, désalignement mécanique, fatigue progressive

### 3.5 Qualité produit

En l'absence d'information qualité directe dans AI4I 2020, une **hypothèse simplifiée** est retenue :
- Machine OK → `quality_rate = 0,98`
- Machine en panne → `quality_rate = 0,85`

Cette hypothèse sera affinée en phase pilote avec les données qualité réelles de MECHA.

### 3.6 RUL (Remaining Useful Life)

L'indicateur RUL est calculé comme le **temps restant jusqu'à la fin du cycle de vie
de l'outil** (détail du calcul en §2.5 bis) :

- Les cycles sont reconstruits à partir des resets d'usure outil (`Tool wear` qui
  retombe lors d'un changement d'outil).
- `RUL_minutes` = minutes entre l'instant courant et la fin du cycle correspondant.

Cette approche suppose que la fin du cycle observé correspond au moment d'intervention
/ de défaillance, ce qui est une **simplification volontaire** cohérente avec un
dataset simulé. En production, la modélisation du RUL devrait intégrer plusieurs
facteurs supplémentaires (intensité d'usage, type de pièce, conditions
environnementales, historique de maintenance réel).

---

## 4. Limites des données

Une démarche professionnelle exige d'**assumer explicitement** les limites du pipeline. Cinq limites principales ont été identifiées.

### 4.1 Dataset simulé

- **Limite** : les données proviennent d'AI4I 2020, un dataset **simulé**, non issu d'un environnement industriel réel MECHA.
- **Impact** : les distributions, corrélations et patterns observés peuvent diverger des données réelles des usines Bordeaux et Valence.
- **Atténuation prévue** : audit qualité et validation systématique sur données réelles en phase pilote.

### 4.2 Périmètre réduit

- **Limite** : 2 usines simulées sur les 5 du groupe MECHA.
- **Impact** : la généralisation aux 3 autres sites (Toulouse, Madrid, Lyon par exemple) reste à valider.
- **Atténuation prévue** : déploiement progressif site par site avec recalibration des modèles.

### 4.3 Hypothèses sur le `cycle_time`

- **Limite** : la formule physique du `cycle_time` est une approximation linéaire basée sur 3 variables. Les vrais temps de cycle dépendent de **dizaines de facteurs** (type de pièce, programme machine, opérateur, etc.).
- **Impact** : possibles écarts entre les prédictions du PoC et la réalité de production.
- **Atténuation prévue** : validation de la formule par les experts métier MECHA avant déploiement.

### 4.4 Hypothèses simplifiées sur la qualité

- **Limite** : `quality_rate` binaire (0,98 ou 0,85) sans gradation réelle.
- **Impact** : le TRS calculé est une approximation grossière du TRS réel.
- **Atténuation prévue** : intégration des données qualité réelles (taux de rebut effectif) en phase pilote.

### 4.5 Granularité temporelle uniforme

- **Limite** : 1 mesure par minute pour toutes les variables, alors qu'en réalité les capteurs ont des fréquences variables (vibrations à 1 kHz, températures à 1 Hz, etc.).
- **Impact** : possible perte d'information sur les phénomènes rapides (chocs, micro-arrêts).
- **Atténuation prévue** : architecture événementielle (Kafka/MQTT) en production pour gérer les fréquences variables.

---

## 5. Conformité RGPD et DIC

### 5.1 RGPD

Le dataset utilisé **ne contient aucune donnée personnelle** au sens du Règlement Général sur la Protection des Données :
- Aucune information nominative (noms, prénoms, identifiants employés)
- Aucune adresse postale ou électronique
- Aucune donnée sensible (santé, opinions, biométrie)

Les données concernent exclusivement :
- Des **machines** (identifiants techniques `machine_id`)
- Des **mesures physiques** issues de capteurs
- Des **événements industriels** (pannes, interventions)

**Conclusion** : le PoC respecte les principes fondamentaux du RGPD. La désignation d'un DPO sera requise en phase pilote uniquement si des données opérateurs (saisies qualité, interventions maintenance) sont ajoutées.

### 5.2 Triptyque DIC

#### Disponibilité
- Données versionnées dans le dépôt Git du projet
- Conservation du dataset brut en parallèle du dataset nettoyé
- Reproductibilité garantie via `random_state` fixé

#### Intégrité
- Traitements scriptés et documentés dans `notebooks/01_preprocessing.ipynb`
- Architecture médaillon Bronze → Silver → Gold pour la traçabilité
- Validation systématique des types et plages après chaque transformation
- Aucune modification manuelle des données

#### Confidentialité
- Accès au dépôt Git limité aux membres du groupe de travail
- Données stockées localement, non exposées publiquement
- En production : stockage sécurisé avec gestion des accès par rôles (RBAC)


