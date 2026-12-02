# Analyse d'essais cliniques CDISC SDTM : Buprénorphine/Naloxone vs Clonidine

Analyse secondaire de deux essais cliniques randomisés du **NIDA Clinical Trials Network**
comparant deux protocoles de détoxification aux opiacés sur 14 jours :

- **BUP/NX** : Buprénorphine / Naloxone
- **CLON** : Clonidine

| Étude | Cadre de soins |
|---|---|
| NIDA-CTN-0001 | Hospitalisé (*inpatient*) |
| NIDA-CTN-0002 | Ambulatoire (*outpatient*) |


## Contenu du dépôt

```
.
├── analyse_essai_clinique.ipynb   # Rapport complet (code + interprétation)
├── figures/
│   ├── flow_chart.png             # Flux de patients
│   └── figure1_retention.png      # Courbes de rétention sur 14 jours
├── data/README.md                 # Où trouver les données (non incluses)
└── requirements.txt
```

## Démarche

1. **Flow chart** : dépistage, randomisation, sorties d'étude et populations analysées (ITT / per protocol), à partir des domaines `DM` et `DS`.
2. **Tableau 1** : caractéristiques à l'inclusion par bras, construites avec [`tableone`](https://github.com/tompollard/tableone) à partir de :
   - `DM` (âge, sexe, race, ethnie),
   - `VS` (IMC calculé après conversion lb→kg et in→m, PA, pouls),
   - `MH` (nombre d'antécédents),
   - `LB` (méthadone, morphine),
   - `SC` (éducation, statut marital, emploi),
   - `QS` (score VAS de *craving*).
3. **Tableau 2** : rétention et critère principal (rétention + test opiacés négatif en fin d'étude), avec différence de proportions, IC 95 % (Wald) et test exact de Fisher.
4. **Figure 1** : rétention quotidienne par traitement et par cadre de soins (domaine `EX`).

## Principaux résultats

### Flux de patients

![Flow chart](figures/flow_chart.png)

| | BUP/NX | Clonidine |
|---|---|---|
| Randomisés (ITT) | 233 | 110 |
| Sorties d'étude | 26 | 31 |
| Per protocol | 207 | 79 |

Les deux bras sont comparables à l'inclusion (âge moyen 37,4 vs 39,3 ans ; 69 % vs 65 % d'hommes ; VAS médian 72,5 vs 74,0).

### Tableau 2 : efficacité

| Critère | BUP/NX (N=233) | CLON (N=110) | Différence | IC 95 % | p |
|---|---|---|---|---|---|
| Rétention | 227 (97,4 %) | 96 (87,3 %) | 10,2 % | [0,036 ; 0,167] | < 0,001 |
| Rétention + abstinence | 103 (44,2 %) | 25 (22,7 %) | 21,5 % | [0,114 ; 0,316] | < 0,001 |

### Figure 1 : rétention sur 14 jours

![Rétention](figures/figure1_retention.png)

**Conclusion :** la Buprénorphine/Naloxone est supérieure à la Clonidine en rétention comme en
succès thérapeutique. L'hospitalisation améliore la rétention quel que soit le traitement.

## Consulter le notebook

Le notebook est enregistré avec ses résultats : le flow chart, les tableaux et la figure s'affichent
directement sur GitHub, sans rien exécuter.

Les données ne sont pas incluses dans ce dépôt, mais elles sont disponibles sur le NIDA Data Share
(voir [`data/README.md`](data/README.md)). Le notebook a été exécuté sur Google Colab : pour le
réexécuter, il faut télécharger les fichiers CSV puis les importer dans la session Colab. Les
bibliothèques utilisées sont listées dans [`requirements.txt`](requirements.txt).

## Source des données

National Institute on Drug Abuse, Clinical Trials Network : études NIDA-CTN-0001 et NIDA-CTN-0002,
disponibles sur le [NIDA Data Share](https://datashare.nida.nih.gov/). Les données ne sont pas
redistribuées dans ce dépôt.
