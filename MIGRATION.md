# Passer de la 3.21.1 à la 3.23.0

Sur une copie de projet déjà initialisé, ouvrir une mission de mise à niveau du socle selon le guide existant. Inclure le nouveau fichier `project_control/REFERENCE.md` dans le périmètre autorisé, avec le manifeste et les quatre fichiers à actualiser. Conserver un point de retour Git et les modifications locales.

Depuis le projet cible, ajuster le chemin vers la version publique extraite puis examiner le plan.

```sh
SOURCE="../squelette-3.23.0"
python3 -B scripts/project_control.py template-upgrade --source "$SOURCE"
```

La répétition sur un projet témoin 3.21.1 a conservé 21 fichiers du socle, modifié les instructions communes, le guide court, le contrôleur et ses tests, et ajouté le manuel. Les registres de suivi sont restés identiques. Si le plan révèle un conflit local, le résoudre avant de poursuivre.

Après validation du plan et du périmètre de la mission, appliquer et contrôler.

```sh
python3 -B scripts/project_control.py template-upgrade --source "$SOURCE" --apply
python3 -B scripts/project_control.py install-gate
python3 -B scripts/project_control.py core-manifest
python3 -B scripts/project_control.py audit
```

Vérifier le diff et déclarer explicitement le nouveau manuel dans l’index avant le contrôle de la mission. En cas d’échec, suspendre l’intégration et reprendre depuis le point de retour dans une autre copie.
