# FedSOC-Guard

Détection fédérée, robuste et calibrée d'anomalies sur logs par Transformer auto-supervisé, avec contextualisation des alertes par RAG MITRE ATT&CK.

## Problématique

Les organisations ne peuvent pas partager leurs logs, disposent de peu de labels, et les analystes SOC sont submergés d'alertes.

## Thèmes intégrés

- T1 : Transformers
- T3 : RAG
- T8 : Self-Supervised Learning
- T9 : Explainable & Reliable AI
- T10 : Federated Learning
- T11 : Adversarial ML

## Datasets

- Loghub : https://github.com/logpai/loghub (HDFS, BGL, Thunderbird ; accès libre). Le notebook utilise les fichiers `HDFS_structured.csv`, `BGL_structured.csv`, `Thunderbird_structured.csv` et `anomaly_label.csv` (étiquettes HDFS), importés dans un dataset Kaggle.
- MITRE ATT&CK : https://attack.mitre.org/

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `FedSOC-Guard-Detection-federee-robuste-calibree-anomalies-logs.ipynb` | Notebook principal, données réelles Loghub |
| `FedSOC-Guard-synthetique.ipynb` | Version sur données synthétiques |
| `requirements.txt` | Dépendances |

## Installation

Versions utilisées pour les résultats : Python 3.13, PyTorch 2.11 (GPU CUDA).

```bash
pip install -r requirements.txt
```

Les résultats ont été obtenus sur **Kaggle** (notebook avec GPU). Sur Kaggle, `pip install` n'est pas nécessaire pour la plupart des paquets ; le notebook installe `flwr`, `faiss-cpu`, `sentence-transformers` et `drain3` lui-même.

## Exécution

1. **Sur Kaggle (cas des résultats fournis) :** créer un dataset contenant les quatre fichiers CSV de Loghub listés ci-dessus, importer le notebook, ajouter ce dataset en entrée et activer le GPU. Les chemins sont de la forme `/kaggle/input/datasets/<utilisateur>/loghub/...` : adapter `REAL_PATHS` dans le notebook au nom de votre dataset.
2. **En local :** placer les quatre fichiers CSV dans un dossier `./data/` à côté du notebook (le notebook les cherche aussi dans `./data/`).
3. Exécuter toutes les cellules dans l'ordre (*Run all*).
4. Les tableaux (CSV) et figures sont enregistrés dans `/kaggle/working` (Kaggle) ou dans `./outputs` (local).

Ou en ligne de commande : `jupyter nbconvert --to notebook --execute FedSOC-Guard-Detection-federee-robuste-calibree-anomalies-logs.ipynb`

## Graines aléatoires

Trois graines : **42, 43, 44**. Les résultats sont donnés en moyenne ± écart-type sur ces 3 graines.

## Hyperparamètres principaux

| Paramètre | Valeur |
|---|---|
| Fenêtre | 20 gabarits Drain (vocabulaire 1 146) |
| Clients | 6 (2 par système) |
| Transformer | 2 couches, 4 têtes, d = 64, FF 128, dropout 0,1 (226 716 paramètres) |
| Pré-entraînement | masquage MLM de 15 %, FedAvg, 40 tours, 3 époques locales, lr 0,002 |
| Affinage | 10 tours, 5 époques locales, lr 0,001, 20 % de fenêtres étiquetées |
| Batch | 64 |
| Agrégateurs comparés | moyenne, médiane, moyenne tronquée, Krum, Multi-Krum |
| Attaques | inversion de signe, inversion d'étiquettes, bruit, empoisonnement de logs (1 ou 2 clients malveillants) |
| Bootstrap | 1 000 rééchantillonnages |

L'ensemble des paramètres figure dans la cellule de configuration (`CFG`) du notebook.

## Résultats principaux (F1 sur le test, 3 graines)

| Méthode | F1 |
|---|---|
| Isolation Forest | 0,215 ± 0,034 |
| Local seul | 0,768 ± 0,059 |
| LSTM | 0,871 ± 0,014 |
| Forêt aléatoire | 0,881 ± 0,016 |
| FedAvg sans pré-entraînement | 0,887 ± 0,004 |
| **FedAvg + masquage** | **0,891 ± 0,010** (AUC 0,957, ECE 0,014) |
| Transformer centralisé | 0,899 ± 0,011 |

## Correspondance entre résultats et notebook

Les sections ci-dessous sont celles du notebook principal. Tous les résultats chiffrés sont aussi regroupés dans `resultats_complets.csv` (§21).

| Résultat cité (rapport, article) | Section du notebook |
|---|---|
| Fenêtres de gabarits Drain, 6 clients, jeux de validation et de test | §2 Données, §3 Fédération |
| Non-IID : divergence de Jensen–Shannon (0,010 entre clients d'un même système, 0,693 entre systèmes) | §4 Analyse exploratoire |
| Transformer codé à la main (2 couches, 4 têtes, d = 64) | §5 Transformer |
| Baselines : Isolation Forest, forêt aléatoire, LSTM, centralisé, local seul | §8 Références |
| Pré-entraînement par masquage (MLM) | §9 Pré-entraînement auto-supervisé |
| Tableau comparatif des F1 (FedAvg, FedProx, avec ou sans pré-entraînement) | §10 Apprentissage fédéré |
| Courbes d'apprentissage (perte, accuracy, F1) | §10, « Courbes d'apprentissage » |
| Courbes ROC et précision-rappel (AUC 0,959, graine 42) | §10, « Courbes ROC et précision-rappel » |
| F1 par système (HDFS, BGL, Thunderbird) | §10 ter |
| Réplication avec Flower | §10 bis |
| Rareté des étiquettes (5 % à 50 %) | §11 |
| Attaques de clients et agrégateurs (moyenne, médiane, Krum, Multi-Krum) | §12 |
| Confidentialité différentielle (ε) | §13 |
| Évasion et entraînement adversarial | §14 |
| Calibration (ECE), température, abstention | §15 |
| Explicabilité | §16 |
| RAG MITRE ATT&CK, agent de triage, évaluation de bout en bout (données synthétiques) | §17, §18, §19 |
| Coût : paramètres, latence, communication | §20 |
| Export des tableaux, bilan par thème | §21 |
| Limites et éthique | §22 |

## Limites

3 graines (pas de test de significativité), six clients simulés sur une machine, attaques synthétiques, triage RAG MITRE ATT&CK évalué uniquement sur des données synthétiques.

## Équipe

Ikram Boukhabza

Fatima El Ouazzani Thami

Encadrante : Pr. Oussama El Gannour, ENSA Fès (module IA avancée, 2026/2027).
