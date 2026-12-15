# Guide de versioning — pipeline DVF Nièvre

## Ce qui est versionné, et où

- Code : `pipeline_maj.py`, sous Git (dépôt `m3-pipeline-dvf`, branche `main`). Chaque exécution enregistre le commit court (`git rev-parse --short HEAD`) dans le tag MLflow `version_code` du run.
- Données : les CSV bruts (`dvf_nievre_2025.csv` = référence, `dvf_nievre_2026_s1.csv` = nouveau lot) sont dans Git (1,7 Mo). Leur empreinte SHA-256 (16 premiers caractères) est enregistrée dans les tags `empreinte_reference` et `empreinte_nouveau`, et leur nom dans les paramètres `reference` et `nouveau`. Pour de gros volumes, on ne garderait dans Git que l'empreinte (fichier stocké dans un bucket ou avec DVC).
- Paramètres : enregistrés comme paramètres du run MLflow : `seuil_psi`, `marge_min`, `type_modele`, `max_depth`, `n_estimators`, `graine` (42), `nb_lignes_train`. Les valeurs par défaut sont dans les arguments du script.
- Modèles : registry MLflow, modèle `dvf_prix_nievre`. Chaque challenger est une nouvelle version numérotée. L'alias `champion` désigne la version en production, l'alias `challenger` la dernière tentative. Chaque version porte le tag `run_pipeline` (le run qui l'a produite) et, si elle a été promue, le tag `remplace` (l'ancien champion).
- Environnement : `requirements-ci.txt` (versions figées : `kfp==2.18.0`, `mlflow==3.18.0`), Python 3.12, image `python:3.12` pour chaque composant Kubeflow. Le fichier est sous Git.

## Retrouver ce qui a produit le champion actuel

1. Dans le registry, lire la version qui porte l'alias `champion` : `client.get_model_version_by_alias("dvf_prix_nievre", "champion")`.
2. Lire son tag `run_pipeline` : c'est l'identifiant du run MLflow du pipeline qui l'a produite. Ouvrir ce run (`client.get_run(...)` ou l'interface MLflow).
3. Dans ce run, lire :
   - le tag `version_code` : le commit Git du code ;
   - les tags `empreinte_reference` et `empreinte_nouveau` : les données exactes ;
   - les paramètres : la configuration d'entraînement ;
   - les mesures `mae`, `mae_champion`, `gain_relatif` et `drift_psi_max` : les performances et la décision ;
   - le tag `kfp.job` : le run Kubeflow correspondant (DAG, journaux, artefacts intermédiaires).
4. Vérifier que les CSV du commit ont bien ces empreintes (`sha256sum dvf_nievre_2025.csv | cut -c1-16`).

## Rejouer le pipeline à l'identique

1. `git clone https://github.com/DenisDMU/m3-pipeline-dvf.git`, puis `git checkout <version_code>` (le commit lu dans le run MLflow), ou `git checkout v1.0` pour une version taguée.
2. Créer l'environnement : `python3.12 -m venv .venv`, `source .venv/bin/activate`, `pip install -r requirements-ci.txt`.
3. Vérifier les empreintes des CSV (étape 4 ci-dessus). Si elles diffèrent, ce ne sont pas les mêmes données : arrêter.
4. Relancer avec les paramètres lus dans le run, par exemple : `python pipeline_maj.py --reference dvf_nievre_2025.csv --nouveau dvf_nievre_2026_s1.csv --seuil-psi 0.25 --marge-min 0.02 --modele foret --max-depth 10`.
5. Contrôler `resultat_pipeline.json` : même graine et mêmes données donnent la même MAE que le run d'origine.

## Règles de l'équipe

- Nommage des versions (tags Git) : tags annotés au format `vMAJEUR.MINEUR` (`git tag -a v1.0 -m "..."`, puis `git push origin v1.0`). On incrémente MAJEUR quand le pipeline ou le modèle change de nature (nouvelle variable, nouvel algorithme, nouvelle règle de décision) et MINEUR pour un correctif ou un réglage de paramètre. Un tag pour chaque commit dont un modèle part en production.
- Qui peut promouvoir un modèle, et comment : personne ne déplace l'alias `champion` à la main. La promotion est faite par le pipeline seul (composant `promouvoir`), lancé par la CI GitHub Actions sur un code commité dans `main`, et seulement si les deux règles écrites sont respectées : `drift_psi_max` sous `seuil_psi` (0,25) et gain d'au moins `marge_min` (2 %) contre le champion, sur le même jeu de test. Un modèle produit depuis un notebook (`version_code = notebook`) ne doit pas aller en production. Un retour arrière (remettre l'alias sur l'ancienne version, lisible dans le tag `remplace`) est validé par un humain et noté dans le run.
- Ce qui ne va jamais dans Git : `mlflow.db`, `mlruns/` et `mlartifacts/` (état local du tracking et du registry), les sorties régénérées (`sorties_kfp/`, `__pycache__/`, `resultat_pipeline.json`), les environnements virtuels (`.venv/`) et tous les secrets (`.env`, `*.key`, clés d'API) : ces derniers vont dans les *secrets* GitHub.
