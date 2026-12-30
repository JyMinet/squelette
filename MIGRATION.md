# Passer de la 3.23.0 à la 3.24.0

Sur une copie du projet initialisé, conserver un point de retour Git. Ouvrir une mission de mise à niveau selon le guide du projet. Prévoir le manifeste `provenance/core-manifest.v1.json` et les six fichiers suivants.

- `FIRST_START.md`
- `docs/agent-governance/AGENTS.core.md`
- `project_control/README.md`
- `project_control/REFERENCE.md`
- `scripts/project_control.py`
- `tests/test_template.py`

Depuis le projet cible, adapter le chemin vers le modèle extrait et vérifier le plan.

```sh
SOURCE="../squelette-3.24.0"
python3 -B scripts/project_control.py template-upgrade --source "$SOURCE"
```

Résoudre les conflits locaux avant toute application. Après validation du plan et du périmètre, lancer les commandes suivantes dans la même session.

```sh
python3 -B scripts/project_control.py template-upgrade --source "$SOURCE" --apply
python3 -B scripts/project_control.py install-gate
python3 -B scripts/project_control.py core-manifest
python3 -B scripts/project_control.py audit
git diff --stat
```

Vérifier la conservation du statut d’initialisation et des registres avant intégration. La charte reste propre au projet. Si elle ne contient aucun exemple, utiliser le besoin validé et demander une précision en cas d’ambiguïté décisive. Ne pas rouvrir l’initialisation.

Pour une extension, faire approuver son objectif puis enregistrer la décision distincte avant de créer la mission. Voir le [cycle de travail](project_control/REFERENCE.md) pour les champs requis. Les missions ordinaires conservent leurs arguments habituels.
