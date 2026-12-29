# Squelette 3.23.0

Cette version regroupe les changements des versions 3.22 et 3.23 depuis la dernière version publique, la 3.21.1.

- Le guide commun est plus court. La commande `python3 -B scripts/project_control.py guide` donne accès à 14 rubriques vérifiées.
- Sur la mission de démonstration WI-001, le manifeste de lecture passe de 123 859 à 57 917 caractères par rapport à la 3.22.0. Avec la rubrique de démarrage, il atteint 61 170 caractères. Ces mesures ne prédisent ni le nombre de jetons facturés ni la durée d’une mission.
- `context-manifest WI-001 --size` détaille le volume à lire. La feuille de route réutilise les résultats de contrôle pendant un même rendu.
- Les contrôles distinguent mieux les données temporaires et les fichiers suivis. Une copie sans étiquettes Git indique la version du socle sans présumer une promotion.

Consulter [la migration](MIGRATION.md) et [les mesures](provenance/maintenance/2026-12-29-3.23.0.md). Le modèle reste sous licence MIT.
