# Dictionnaire de données – Projet MECHA

## Informations générales

- Source : AI4I 2020 Dataset
- Adaptation : Projet MECHA
- Nombre de lignes : 10 000
- Nombre de colonnes : 27

## Description des variables
| Colonne | Type | Unité | Plage attendue | Origine | Description |
|----------|---------|---------|---------|---------|------------|
| UDI | Integer | - | 1 à 10000 | AI4I 2020 | Identifiant unique de l'enregistrement |
| Product ID | String | - | Code alphanumérique | AI4I 2020 | Identifiant du produit fabriqué |
| Type | Catégorielle | - | L, M, H | AI4I 2020 | Type de produit |
| Air temperature [K] | Float | K | 295 à 305 K | AI4I 2020 | Température ambiante |
| Process temperature [K] | Float | K | 305 à 315 K | AI4I 2020 | Température du procédé |
| Rotational speed [rpm] | Integer | rpm | 1200 à 3000 rpm | AI4I 2020 | Vitesse de rotation |
| Torque [Nm] | Float | Nm | 3 à 80 Nm | AI4I 2020 | Couple moteur |
| Tool wear [min] | Integer | min | 0 à 250 min | AI4I 2020 | Usure de l'outil |
| Machine failure | Binaire | 0/1 | 0 ou 1 | AI4I 2020 | Panne globale |
| TWF | Binaire | 0/1 | 0 ou 1 | AI4I 2020 | Tool Wear Failure |
| HDF | Binaire | 0/1 | 0 ou 1 | AI4I 2020 | Heat Dissipation Failure |
| PWF | Binaire | 0/1 | 0 ou 1 | AI4I 2020 | Power Failure |
| OSF | Binaire | 0/1 | 0 ou 1 | AI4I 2020 | Overstrain Failure |
| RNF | Binaire | 0/1 | 0 ou 1 | AI4I 2020 | Random Failure |
| factory | Catégorielle | - | Bordeaux FR-1 / Valence ES-1 | Simulation MECHA | Site de production |
| machine_id | String | - | FR-1-Mxxx / ES-1-Mxxx | Simulation MECHA | Identifiant du cycle de vie d'outil (reconstruit via resets d'usure) |
| timestamp | Datetime | - | Dates simulées | Simulation MECHA | Horodatage complet |
| date | Date | YYYY-MM-DD | Dates simulées | Simulation MECHA | Date extraite |
| heure | Heure | HH:MM:SS | 00:00:00 à 23:59:59 | Simulation MECHA | Heure extraite |
| cycle_time | Float | sec | > 0 | Feature Engineering | Temps de cycle simulé |
| availability | Float | % | 0 à 100 | KPI simulé | Disponibilité machine |
| maintenance_flag | Binaire | 0/1 | 0 ou 1 | KPI simulé | Besoin d'intervention |
| production_rate | Float | % | 0 à 100 | KPI simulé | Taux de production |
| performance_rate | Float | % | 0 à 100 | KPI simulé | Taux de performance |
| quality_rate | Float | % | 0 à 100 | KPI simulé | Taux de qualité |
| trs | Float | % | 0 à 100 | KPI simulé | Taux de Rendement Synthétique |
| RUL_minutes | Float | min | ≥ 0 | Simulation MECHA | Temps restant jusqu'à la fin du cycle de vie de l'outil (cible de régression) |

## Origine des données

Le dataset utilisé dans le cadre du projet MECHA est issu du jeu de données public AI4I 2020 Predictive Maintenance Dataset (UCI Machine Learning Repository).

Ce dataset a été adapté afin de répondre aux besoins du cas d'usage industriel MECHA. Les données d'origine décrivent le comportement d'équipements industriels à travers plusieurs variables physiques telles que la température, la vitesse de rotation, le couple et l'usure des outils.

Des colonnes supplémentaires ont été créées afin de simuler un environnement industriel réaliste multi-sites et de permettre le calcul d'indicateurs métiers (KPI) conformes à la norme NF E60-182 (calcul du TRS).

Source officielle : AI4I 2020 Predictive Maintenance Dataset — UCI ML Repository.


## Hypothèses de simulation

Plusieurs hypothèses ont été retenues afin d'adapter le dataset au contexte MECHA :


- Répartition des équipements entre deux usines simulées : Bordeaux FR-1 (5 000 premières lignes) et Valence ES-1 (5 000 suivantes).
- Horodatage (timestamp) à partir du 1er janvier 2025 à 08h00, avec une mesure par minute.
- Décomposition temporelle : les colonnes date et heure sont extraites du timestamp pour faciliter les analyses.
- Identifiant machine (machine_id) reconstruit à partir des cycles de vie d'outil (resets d'usure), par usine, pour la traçabilité et le calcul du RUL.
- Temps de cycle (cycle_time) simulé selon une combinaison linéaire de la vitesse de rotation, du couple et de l'usure de l'outil, avec ajout d'un bruit gaussien et bornage à 5 secondes minimum.
- Dérive artificielle introduite sur les 30 % derniers points de Valence ES-1 (augmentation progressive de +5 à +20 secondes du cycle_time) pour simuler une dégradation industrielle réaliste.
- KPI industriels calculés à partir des variables physiques et des modes de panne (disponibilité, performance, qualité, TRS).
- Indicateur RUL (RUL_minutes) exprimant le temps restant jusqu'à la fin du cycle de vie de l'outil, calculé comme l'écart en minutes entre l'horodatage courant et la fin du cycle (machine_id) correspondant.

## Limites du dataset

Le dataset utilisé présente certaines limites qu'il est important d'assumer :


- Données simulées : ne proviennent pas d'un environnement industriel réel MECHA.
- Hypothèses simplifiées : certains KPI (notamment le quality_rate et le RUL) sont basés sur des règles métier simplifiées.
- Périmètre réduit : le dataset représente uniquement 2 usines simulées, alors que MECHA en exploite 5.
- Granularité temporelle uniforme : 1 mesure par minute, ce qui peut ne pas refléter la réalité de capteurs IoT à fréquences variables.
- Comportements machines simplifiés : les comportements réels peuvent être plus complexes et non linéaires.
- Validation finale nécessaire : les résultats du PoC devront être validés sur des données industrielles réelles avant un déploiement en production.

 RGPD et DIC

1. Conformité RGPD

Le dataset ne contient aucune donnée personnelle permettant d'identifier une personne physique :


Aucune information nominative (pas de noms, prénoms, numéros employés).
Aucune adresse (postale ou électronique).
Aucune donnée sensible au sens du RGPD (santé, opinions, biométrie).


Les données concernent uniquement :


Des machines (identifiées par machine_id)
Des mesures physiques (températures, vitesses, couple, usure)
Des événements industriels (pannes, interventions)


Conclusion : le projet respecte les principes fondamentaux du RGPD. La désignation d'un DPO n'est pas requise à ce stade, mais serait nécessaire en phase pilote si des données opérateurs étaient ajoutées (saisies qualité, interventions maintenance).

2. Triptyque DIC (Disponibilité, Intégrité, Confidentialité)

Disponibilité


Les données sont stockées sous forme de fichiers CSV versionnés dans le dépôt Git du projet.
Une copie du fichier brut (avant nettoyage) est conservée pour traçabilité.
Les notebooks sont reproductibles : random_state fixé pour garantir des résultats identiques.


Intégrité


Les traitements de nettoyage et de transformation sont documentés dans le notebook 01_preprocessing.ipynb.
Les transformations sont traçables : conservation du dataset brut + dataset Bronze + dataset Silver + dataset Gold (architecture médaillon).
Validation systématique des types et plages de valeurs après chaque transformation.
Pas de modification manuelle des données : tous les traitements sont scriptés.


Confidentialité


L'accès aux données et aux livrables du projet est limité aux membres autorisés du groupe de travail.
Le dépôt Git est privé et l'accès est géré par invitations.
Aucune donnée n'est exposée publiquement.
En production, les données seraient stockées dans un environnement sécurisé avec accès par rôles (RBAC).