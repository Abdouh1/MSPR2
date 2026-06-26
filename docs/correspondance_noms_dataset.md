# Correspondance des noms — Dataset MECHA

> **Objectif** : Ce tableau établit la correspondance entre les **noms techniques** utilisés dans le dataset (issus d'AI4I 2020) et les **noms métier** utilisés en industrie chez MECHA. Il facilite la communication entre l'équipe data et les équipes métier (maintenance, production, qualité).


---

## 1. Vue d'ensemble

Le dataset MECHA contient 27 colonnes réparties en **4 catégories** :
- **Identification** : variables permettant de repérer chaque mesure
- **Mesures physiques** : données issues des capteurs IoT
- **États de panne** : indicateurs binaires de défaillance
- **KPI et indicateurs métier** : variables calculées et enrichies

---

## 2. Tableau de correspondance complet

### 2.1 Identification

| Nom dataset | Nom métier industriel | Type | Explication métier |
|-------------|------------------------|------|--------------------|
| `UDI` | **Identifiant de mesure** | Integer | Numéro unique attribué à chaque relevé de capteur. Permet la traçabilité dans les systèmes MES. |
| `Product ID` | **Référence produit** | String | Code interne du produit fabriqué (suivi de production). |
| `Type` | **Gamme de qualité produit** | Catégoriel | Niveau de qualité : **L** (Low / standard), **M** (Medium / intermédiaire), **H** (High / haute précision). En aéronautique chez MECHA, les pièces sont majoritairement de type H. |
| `factory` | **Site de production** | Catégoriel | Usine où la mesure a été prise (Bordeaux FR-1 ou Valence ES-1). |
| `machine_id` | **Identifiant cycle / machine** | String | Code au format `FR-1-M001` (Bordeaux) ou `ES-1-M001` (Valence), correspondant à un cycle de vie d'outil (reconstruit à partir des resets d'usure). Permet le suivi de la dégradation et le calcul du RUL. |
| `timestamp` | **Horodatage de la mesure** | Datetime | Date et heure précises de la mesure (au format ISO 8601). Permet la chronologie des événements. |
| `date` | **Date de production** | Date | Jour de la mesure (extraction de `timestamp`). |
| `heure` | **Heure de production** | Heure | Heure de la mesure (extraction de `timestamp`). |

### 2.2 Mesures physiques (capteurs IoT)

| Nom dataset | Nom métier industriel | Unité | Plage | Explication métier |
|-------------|------------------------|-------|-------|--------------------|
| `Air temperature [K]` | **Température ambiante atelier** | Kelvin (K) | 295–305 K (≈ 22–32 °C) | Température de l'air dans l'atelier autour de la machine. Mesurée par sonde de température. Impact direct sur les dilatations des matériaux. |
| `Process temperature [K]` | **Température du procédé** | Kelvin (K) | 305–315 K (≈ 32–42 °C) | Température au cœur du procédé d'usinage (couple outil-matière). Toujours plus élevée que la température ambiante. Une hausse anormale indique une dissipation thermique défaillante. |
| `Rotational speed [rpm]` | **Vitesse de rotation broche** | rpm (tours/minute) | 1 200–3 000 rpm | Vitesse de rotation de la broche d'usinage (centre d'usinage CNC). Régulée par l'automate machine. |
| `Torque [Nm]` | **Couple moteur** | Nm (Newton-mètre) | 3–80 Nm | Force de rotation appliquée par le moteur pour entraîner l'outil de coupe. Un couple anormalement élevé signale une résistance excessive (usure outil, matière dure, désalignement). |
| `Tool wear [min]` | **Usure cumulée de l'outil** | minutes | 0–250 min | Durée totale d'utilisation de l'outil de coupe depuis son dernier remplacement. Au-delà de 200 min, le risque de défaillance augmente significativement. |

### 2.3 États de panne (modes de défaillance)

| Nom dataset | Nom métier industriel | Type | Explication métier |
|-------------|------------------------|------|--------------------|
| `Machine failure` | **Panne globale machine** | Binaire 0/1 | Indicateur consolidé : 1 si la machine est en panne pour n'importe quelle raison, 0 sinon. C'est la **vérité terrain** utilisée pour l'évaluation du modèle IA. |
| `TWF` | **Panne par usure outil** | Binaire 0/1 | **Tool Wear Failure** : panne due à l'usure excessive de l'outil de coupe. Cause la plus fréquente en usinage. |
| `HDF` | **Panne thermique** | Binaire 0/1 | **Heat Dissipation Failure** : surchauffe critique du procédé. Souvent liée à un défaut de lubrification ou de refroidissement. |
| `PWF` | **Panne électrique / d'alimentation** | Binaire 0/1 | **Power Failure** : défaut d'alimentation électrique. Peut provoquer un arrêt brutal et endommager la pièce en cours d'usinage. |
| `OSF` | **Panne par surcharge** | Binaire 0/1 | **Overstrain Failure** : surcharge mécanique de la broche ou du chariot. Liée à un couple excessif ou une vitesse inadaptée. |
| `RNF` | **Panne aléatoire** | Binaire 0/1 | **Random Failure** : défaillance imprévisible (composant électronique, capteur, etc.). Difficile à anticiper. |

### 2.4 Indicateurs métier (KPI calculés)

| Nom dataset | Nom métier industriel | Unité | Explication métier |
|-------------|------------------------|-------|--------------------|
| `cycle_time` | **Temps de cycle** | secondes | Durée nécessaire à la production d'une pièce. **Indicateur central** du PoC car il reflète directement la productivité. |
| `availability` | **Disponibilité machine** | Binaire 0/1 | Disponibilité de l'équipement à un instant donné (1 = en marche, 0 = à l'arrêt pour panne). **Première composante du TRS** (norme NF E60-182). |
| `maintenance_flag` | **Indicateur d'intervention maintenance** | Binaire 0/1 | Signale si une intervention de maintenance est nécessaire (au moins un mode de panne actif). |
| `production_rate` | **Taux de production** | % | Volume produit rapporté à la capacité théorique. Combine disponibilité et rapidité du cycle. |
| `performance_rate` | **Taux de performance** | ratio (0 à 1) | Performance opérationnelle de la machine : `cycle idéal / cycle réel`. **Deuxième composante du TRS**. |
| `quality_rate` | **Taux de qualité** | ratio (0 à 1) | Proportion de pièces conformes. **Troisième composante du TRS**. |
| `trs` | **TRS — Taux de Rendement Synthétique** | % | Indicateur synthétique global de la performance : `Disponibilité × Performance × Qualité × 100`. Conforme à la norme française **NF E60-182**. Cible MECHA : ≥ 85 %. |

### 2.5 Indicateur prédictif

| Nom dataset | Nom métier industriel | Unité | Explication métier |
|-------------|------------------------|-------|--------------------|
| `RUL_minutes` | **Durée de vie résiduelle (RUL)** | minutes | **Remaining Useful Life** : temps restant estimé jusqu'à la fin du cycle de vie de l'outil (changement / défaillance). **Variable cible** du modèle de régression. Permet d'anticiper la maintenance plutôt que d'attendre la panne. |

---

## 3. Glossaire des sigles industriels

Pour les membres de l'équipe non familiers avec le vocabulaire industriel :

| Sigle | Signification | Domaine |
|-------|---------------|---------|
| **TRS** | Taux de Rendement Synthétique | KPI industriel — Norme NF E60-182 |
| **RUL** | Remaining Useful Life | Maintenance prédictive |
| **rpm** | Revolutions Per Minute (tours/minute) | Mesure de vitesse de rotation |
| **Nm** | Newton-mètre | Mesure de couple |
| **K** | Kelvin | Unité de température (0 K = -273,15 °C) |
| **MES** | Manufacturing Execution System | Logiciel de pilotage de production |
| **SCADA** | Supervisory Control And Data Acquisition | Système de supervision industrielle |
| **GMAO** | Gestion de Maintenance Assistée par Ordinateur | Logiciel de gestion maintenance |
| **IoT** | Internet of Things (objets connectés) | Capteurs intelligents |
| **TWF** | Tool Wear Failure | Mode de panne |
| **HDF** | Heat Dissipation Failure | Mode de panne |
| **PWF** | Power Failure | Mode de panne |
| **OSF** | Overstrain Failure | Mode de panne |
| **RNF** | Random Failure | Mode de panne |
| **PoC** | Proof of Concept (preuve de concept) | Phase de projet |
| **DPO** | Data Protection Officer | Référent RGPD |
| **CNC** | Computer Numerical Control | Machine à commande numérique |
