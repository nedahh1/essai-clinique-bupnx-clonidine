# Données

Les fichiers de données ne sont **pas inclus** dans ce dépôt. Ils proviennent du
[NIDA Data Share](https://datashare.nida.nih.gov/) (format CDISC SDTM, « ASCII data files ») :

| Étude | Fichiers attendus |
|---|---|
| NIDA-CTN-0001 (hospitalisé) | `dm.csv`, `ds.csv`, `vs.csv`, `mh.csv`, `lb.csv`, `sc.csv`, `qs.csv`, `ex.csv` |
| NIDA-CTN-0002 (ambulatoire) | les mêmes domaines renommés avec le suffixe `2` : `dm2.csv`, `ds2.csv`, `vs2.csv`, `mh2.csv`, `lb2.csv`, `sc2.csv`, `qs2.csv`, `ex2.csv` |

Le notebook lit les fichiers dans le **répertoire courant** : place-les à côté du
notebook (ou lance Jupyter depuis le dossier qui les contient).
