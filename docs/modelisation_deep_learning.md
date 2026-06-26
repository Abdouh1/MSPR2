# Modélisation — Exploration Deep Learning (notebook 06)

Ce document décrit l'exploration de modèles séquentiels (LSTM, RNN) et d'un
AutoEncoder, menée en complément des modèles XGBoost retenus pour la solution
(notebooks 03 et 04). Objectif : évaluer si l'exploitation de la dimension
temporelle du dataset améliore les performances sur les deux tâches du cahier des
charges (classification et prédiction du RUL).

---

## 1. Motivation

Le dataset MECHA possède une **dimension temporelle** : chaque machine est observée
sur des cycles successifs de dégradation (l'usure outil augmente progressivement
jusqu'au reset). Les modèles XGBoost de production traitent chaque relevé comme un
instantané indépendant. Des modèles séquentiels (LSTM, RNN), capables d'exploiter
l'évolution sur plusieurs relevés consécutifs, ont donc été testés pour vérifier si
la **trajectoire** de dégradation apporte un gain prédictif.

Le sujet de la MSPR mentionne explicitement ces approches (LSTM, RNN, AutoEncoders)
comme pistes de modélisation.

---

## 2. Cohérence méthodologique

Pour garantir une comparaison équitable avec les modèles de production, le notebook 06
réutilise **strictement la même préparation** que les notebooks 03 et 04 :

- même fichier source et même reconstruction de `machine_id` (cycles d'usure) ;
- même définition du `RUL_minutes` (temps jusqu'à la fin du cycle) ;
- mêmes découpages train/test : `GroupShuffleSplit(test_size=0.2, random_state=42)`
  par cycle (machine_id)machine pour le RUL, `train_test_split` stratifié pour la classification.

La seule différence est la **forme de l'entrée** : les modèles séquentiels reçoivent
une **fenêtre glissante** des N derniers relevés d'un même cycle, là où XGBoost reçoit
un instantané. Les fenêtres sont construites à l'intérieur de chaque cycle (jamais à
cheval sur deux cycles), évitant toute fuite de données.

---

## 3. Tâche 1 — Régression RUL

### Démarche
Recherche d'hyperparamètres sur la taille de fenêtre, le nombre d'unités LSTM et le
learning rate. Métriques : MAE, RMSE, R².

### Résultats (jeu de test)

| Modèle | MAE (min) | R² |
|--------|-----------|-----|
| XGBoost (production, notebook 04) | 6.98 | 0.78 |
| **LSTM** (window=12, 2 couches 64/32, lr=5e-4) | **5.85** | **0.79** |
| RNN simple | 27.1 | < 0 (instable) |

### Lecture
Après optimisation, le LSTM atteint le niveau de XGBoost et le dépasse légèrement en
MAE : la dégradation étant un phénomène temporel, l'information de trajectoire est
exploitable. Le RNN simple est nettement moins stable sur des fenêtres longues
(limite connue des RNN classiques face aux dépendances), ce qui justifie le recours
aux cellules LSTM.

---

## 4. Tâche 2 — Classification

### Reformulation métier de la cible
La cible brute `Machine failure` ne vaut 1 que sur la ligne exacte de la panne
(instant T), sans signature temporelle anticipable : un modèle séquentiel ne peut pas
la prévoir depuis une fenêtre passée (F1 ≈ 0.2 dans cette configuration).

La cible a donc été reformulée en **panne imminente** : `imminent = 1 si RUL ≤ H min`,
cadrage plus proche du besoin métier (anticiper l'intervention plutôt que constater la
panne). Deux horizons ont été évalués : H = 10 min et H = 15 min.

### Résultats (jeu de test, H = 10 min)

| Modèle | F1 | Recall | Précision | ROC AUC |
|--------|-----|--------|-----------|---------|
| **LSTM** | **0.79** | 0.77 | 0.82 | 0.93 |
| RNN | 0.74 | 0.79 | 0.69 | 0.89 |
| AutoEncoder (détection d'anomalies, bonus) | 0.35 | 0.51 | 0.27 | 0.59 |

Techniques employées : poids de classe adouci (√ratio) pour gérer le déséquilibre,
et optimisation du seuil de décision sur le F1 (au lieu du seuil 0.5 par défaut).

### Lecture
La reformulation transforme un problème mal posé en un problème exploitable : le LSTM
atteint un F1 ≈ 0.79 et un ROC AUC ≈ 0.93. C'est ce cadrage « panne imminente » qui
rend le séquentiel pertinent pour la classification.

---

## 5. Bonus — AutoEncoder (détection d'anomalies)

Approche non supervisée : l'AutoEncoder est entraîné uniquement sur les séquences
normales, l'erreur de reconstruction servant de score d'anomalie. Sur ce jeu, il
sépare imparfaitement les pannes imminentes (F1 ≈ 0.35). Il est présenté comme
**ouverture** : utile si des modes de défaillance inconnus apparaissaient, mais moins
performant que l'approche supervisée ici.

---

## 6. Conclusion

| Tâche | Meilleur séquentiel | Comparaison aux modèles de production |
|-------|---------------------|----------------------------------------|
| RUL | LSTM (MAE 5.85, R² 0.79) | équivalent / légèrement meilleur que XGBoost |
| Classification (panne imminente) | LSTM (F1 0.79, AUC 0.93) | cible différente — non directement comparable |

**Synthèse.** L'exploration confirme que le séquentiel apporte une valeur sur le RUL
(phénomène temporel) et permet une anticipation efficace de la panne via la
reformulation « panne imminente ». Le RNN simple est instable ; l'AutoEncoder reste
une piste exploratoire.

**Important — périmètre.** Ce notebook est une **étude comparative exploratoire**. Les
modèles déployés dans l'API restent les **XGBoost** des notebooks 03 et 04 (cible de
classification standard `Machine failure`, déploiement plus simple : un instantané en
entrée, sans reconstruction de fenêtre temporelle en production). L'exploration DL
documente une piste d'amélioration pour des données futures plus riches en historique.

**Démarche d'optimisation (traçabilité).** Recherche d'hyperparamètres (fenêtre,
unités, learning rate, horizon), gestion du déséquilibre, optimisation du seuil de
décision, entraînement reproductible (graines fixées), découpages sans fuite — tous
visibles dans le notebook `06_deep_learning.ipynb`.
