# FedSOC-Guard

**Détection fédérée, robuste et calibrée d'anomalies sur logs par Transformer auto-supervisé, avec contextualisation des alertes par RAG MITRE ATT&CK.**

---

## 1. Le projet en bref

### Problème
Dans un SOC (centre d'opérations de sécurité), on veut repérer les comportements anormaux dans les journaux système (*logs*). Mais on se heurte à trois difficultés :
- **Confidentialité** : les organisations ne peuvent pas partager leurs logs bruts.
- **Peu de labels** : très peu de logs sont étiquetés « normal » ou « anomalie ».
- **Surcharge** : les analystes croulent sous les alertes, et beaucoup sont peu fiables.

### Notre approche
1. **Prétraitement** : avec Drain, nous transformons chaque ligne de log en *gabarit* (template), puis nous découpons la suite en fenêtres de 20 gabarits.
2. **Pré-entraînement auto-supervisé** : un petit Transformer apprend la structure des logs en devinant des gabarits masqués (MLM), sans aucun label.
3. **Apprentissage fédéré (FedAvg)** : 6 clients simulés entraînent le modèle chacun de leur côté. Seuls les poids circulent, jamais les logs.
4. **Affinage** avec seulement 20 % de fenêtres étiquetées.
5. **Fiabilité** : nous étudions la robustesse face aux clients malveillants, la calibration des probabilités, l'abstention, la confidentialité différentielle et la résistance à l'évasion.
6. **Triage** : un module RAG relie chaque alerte à des techniques MITRE ATT&CK (évalué uniquement sur données synthétiques).

```
Logs bruts (restent chez le client)
      │  Drain → gabarits → fenêtres de 20
      ▼
Pré-entraînement MLM fédéré (40 tours) ──► Affinage fédéré (10 tours, 20 % de labels)
      ▼
Détection + score calibré + abstention ──► RAG MITRE ATT&CK (triage)
```

### Thèmes du cours couverts
T1 Transformers · T3 RAG · T8 Self-Supervised Learning · T9 Explainable & Reliable AI · T10 Federated Learning · T11 Adversarial ML

---

## 2. Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `FedSOC-Guard-Detection-federee-robuste-calibree-anomalies-logs.ipynb` | **Notebook principal**, sur les données réelles Loghub. Tous les résultats du rapport et de l'article en sont issus. |
| `FedSOC-Guard-synthetique.ipynb` | Le même pipeline sur données synthétiques, pour un test rapide sans téléchargement. |
| `requirements.txt` | Les versions exactes des bibliothèques. |

---

## 3. Données

| Jeu de données | Source | Usage |
|---|---|---|
| HDFS, BGL, Thunderbird | [Loghub](https://github.com/logpai/loghub) (accès libre) | 3 systèmes réels, 2 clients chacun |
| MITRE ATT&CK | https://attack.mitre.org/ | base de connaissances du RAG |

Nous utilisons les fichiers `HDFS_structured.csv`, `BGL_structured.csv`, `Thunderbird_structured.csv` et `anomaly_label.csv` (étiquettes HDFS).

**Répartition** : 6 clients avec 1 950 fenêtres chacun, 1 800 fenêtres de validation et 4 500 fenêtres de test (9,6 % d'anomalies). Les clients sont **non-IID** : la divergence de Jensen–Shannon vaut 0,010 entre clients d'un même système, contre 0,693 entre systèmes.

---

## 4. Installation

Nous avons travaillé avec Python 3.13 et PyTorch 2.11 (GPU CUDA).

```bash
git clone https://github.com/ikramboukhabza/FedSOC-Guard.git
cd FedSOC-Guard
pip install -r requirements.txt
```

---

## 5. Exécution pas à pas

Nos résultats ont été obtenus sur **Kaggle** (notebook avec GPU).

**Option A : Kaggle (reproduit nos résultats)**
1. Créez un dataset Kaggle contenant les 4 fichiers CSV de Loghub.
2. Importez le notebook principal et ajoutez ce dataset en entrée.
3. Activez le GPU.
4. Adaptez `REAL_PATHS` au nom de votre dataset (`/kaggle/input/datasets/<utilisateur>/loghub/...`).
5. Cliquez sur *Run all*. Le notebook installe lui-même `flwr`, `faiss-cpu`, `sentence-transformers` et `drain3`.

**Option B : en local**
1. Placez les 4 CSV dans `./data/`, à côté du notebook.
2. Lancez `jupyter nbconvert --to notebook --execute FedSOC-Guard-Detection-federee-robuste-calibree-anomalies-logs.ipynb`

**Sorties** : les tableaux CSV et les figures sont enregistrés dans `/kaggle/working` (Kaggle) ou `./outputs` (local). Tous les chiffres sont regroupés dans `resultats_complets.csv` (§21).

> Le notebook synthétique se lance de la même façon, sans aucun fichier CSV à fournir.

---

## 6. Reproductibilité

- **Graines** : 42, 43 et 44. Les résultats sont donnés en moyenne ± écart-type sur ces 3 graines.
- **Configuration** : tous les paramètres se trouvent dans la cellule `CFG` du notebook.
- **Tests unitaires** : 9 tests (assertions), en §7, vérifient les composants avant l'entraînement.
- **Test sans fuite** : l'ensemble de test n'est utilisé qu'une fois par exécution.
- **Intervalles de confiance** : bootstrap à 1 000 rééchantillonnages.

### Hyperparamètres principaux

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

---

## 7. Résultats principaux

### Détection (F1 sur le test, 3 graines)

| Méthode | F1 |
|---|---|
| Isolation Forest | 0,215 ± 0,034 |
| Local seul | 0,768 ± 0,059 |
| LSTM | 0,871 ± 0,014 |
| Forêt aléatoire | 0,881 ± 0,016 |
| FedAvg sans pré-entraînement | 0,887 ± 0,004 |
| **FedAvg + masquage (notre méthode)** | **0,891 ± 0,010** (AUC 0,957, ECE 0,014) |
| Transformer centralisé | 0,899 ± 0,011 |

**Ce qu'il faut retenir** : le modèle fédéré fait presque aussi bien que le modèle centralisé (l'écart est inférieur à l'écart-type, on ne peut donc pas conclure avec 3 graines). Il dépasse nettement l'entraînement local seul, et ce sans partager le moindre log.

### Autres résultats

| Thème | Résultat |
|---|---|
| Robustesse | Avec 1 client à signe inversé, Multi-Krum garde un F1 de 0,881 (moyenne : 0,303). Aucun agrégateur ne protège contre l'inversion d'étiquettes. |
| Calibration | ECE 0,014 (centralisé : 0,030) |
| Abstention | ≈ 11 % des fenêtres écartées, F1 de 0,920 sur les 89 % restantes |
| Évasion | le taux d'évasion passe de 0,424 à 0,004 avec l'entraînement adversarial |
| Confidentialité différentielle | ε ≥ 106 : aucune garantie utile |
| Coût | 544 Mo de communication, affinage ≈ 14,6 s |
| Étiquettes rares (5 %) | 0,754 sans pré-entraînement, 0,786 avec masquage, 0,804 en contrastif |

---

## 8. Correspondance résultats ↔ notebook

| Résultat cité (rapport, article) | Section du notebook |
|---|---|
| Fenêtres Drain, 6 clients, jeux de validation et de test | §2 Données, §3 Fédération |
| Non-IID (Jensen–Shannon) | §4 Analyse exploratoire |
| Transformer codé à la main | §5 Transformer |
| Tests unitaires | §7 |
| Baselines (Isolation Forest, forêt aléatoire, LSTM, centralisé, local) | §8 Références |
| Pré-entraînement MLM | §9 |
| Tableau comparatif des F1 (FedAvg, FedProx) | §10 Apprentissage fédéré |
| Courbes d'apprentissage, ROC et précision-rappel | §10 |
| Réplication Flower | §10 bis |
| F1 par système | §10 ter |
| Rareté des étiquettes | §11 |
| Attaques et agrégateurs robustes | §12 |
| Confidentialité différentielle | §13 |
| Évasion, entraînement adversarial | §14 |
| Calibration, température, abstention | §15 |
| Explicabilité | §16 |
| RAG MITRE ATT&CK, triage, évaluation de bout en bout | §17, §18, §19 |
| Coût | §20 |
| Export des tableaux (`resultats_complets.csv`) | §21 |
| Limites et éthique | §22 |

---

## 9. Limites

- Avec seulement 3 graines, nous n'avons pas fait de test de significativité statistique.
- Les six clients sont simulés sur une seule machine (pas de vrai réseau).
- Les attaques sont synthétiques (1 ou 2 clients malveillants).
- Le triage RAG MITRE ATT&CK n'a été évalué que sur données synthétiques.
- La confidentialité différentielle n'apporte ici aucune garantie utile (ε ≥ 106).

---

## 10. Équipe

- Ikram Boukhabza
- Fatima El Ouazzani Thami
