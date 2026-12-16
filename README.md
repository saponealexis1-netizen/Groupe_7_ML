# Groupe 7 – Mini-hackathon ML : prédire le churn télécom

Master 2 · COD-S10-01 · Eugenia School · 2026-2027

## Équipe

| Membre | GitHub |
|---|---|
| Mehdi | MehdiUI94 |
| Alexis S. | saponealexis1-netizen |
| Aurian | CodeurFort |
| Jahdiel | jkinvi-byte |
| Alec | venom6-13 |

## Scénario choisi : E. Gestion de la valeur client

Tous les clients ne rapportent pas autant : faut-il sauver un petit abonnement ?

| Paramètre | Valeur |
|---|---|
| Valeur d'un client sauvé (V) | 12 × MonthlyCharges du client |
| Coût d'un contact (c) | 70 € |
| Taux de succès de l'offre (s) | 30 % |
| Contrainte | Aucune |

Gain net, additionné client par client sur les clients contactés :
- client contacté qui allait partir (TP) : `0,3 × 12 × MonthlyCharges − 70`
- client contacté qui serait resté (FP) : `− 70`

## Résultat principal

_À compléter à la fin du projet._

## Structure du dépôt

```
data/telco_churn.csv        jeu de données IBM Telco Customer Churn (7 043 clients, 21 colonnes)
notebooks/churn_scenario_E.ipynb   notebook principal (à exécuter de haut en bas)
docs/                        model card et support du pitch
requirements.txt             bibliothèques Python nécessaires
```

## Relancer le notebook (VS Code)

1. Installer Python 3.10 ou plus récent, et l'extension « Jupyter » de VS Code.
2. Dans un terminal, à la racine du dépôt :
   ```bash
   python -m venv .venv
   # Windows : .venv\Scripts\activate    macOS/Linux : source .venv/bin/activate
   pip install -r requirements.txt
   ```
3. Ouvrir `notebooks/churn_scenario_E.ipynb`, choisir le noyau `.venv`, puis « Run All ».

## Sources et usage de l'IA

_À compléter : documentation, tutoriels consultés et usage des assistants IA (exigé par l'énoncé)._
