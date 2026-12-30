# Project Control • conduite d’une mission

Consulter `python3 -B scripts/project_control.py status` puis suivre [FIRST_START](../FIRST_START.md)
et les [règles communes](../docs/agent-governance/AGENTS.core.md). Lire ce guide en entier.
**Avant chacune des opérations ci-dessous, lire la section indiquée** du [manuel](REFERENCE.md).
Pour voir les rubriques, lancer `python3 -B scripts/project_control.py guide`.
Avec `guide start`, seule la procédure de démarrage s’affiche.

- Mission déjà autorisée sur sa branche active — vérifier le statut, les décisions et les
  contrôles, puis `preflight WI-NNN --path <chemin>` avant toute écriture. Ajouter un
  `--path` par chemin. Ne pas redémarrer une mission en cours.
- Création ou démarrage — [cycle](REFERENCE.md#cycle-de-travail) (`guide start`).
  Installer le hook avec `install-gate` dans chaque checkout et après mise à niveau.
- Avant intégration ou clôture — [contrôles Git](REFERENCE.md#intégration-et-clôture) (`guide integration`).
- Pour mesurer les documents à lire, lancer
  `python3 -B scripts/project_control.py context-manifest WI-NNN --size`.
  Lire toutes les autorités affichées, puis présenter leur empreinte à `start` ou `resume`.
  Si elles changent, suivre la [procédure de relecture](REFERENCE.md#preuve-de-lecture-des-autorités).
- Archives des décisions — [consultation et reliure](REFERENCE.md#deux-volumes--carnet-vivant-et-volume-relié).
- Copie ou restitution — [registre des copies](REFERENCE.md#copies-du-dépôt--le-tableau-des-clés).
- Modification des idées ou de la vue — [roadmap](REFERENCE.md#vue-roadmap-et-idées-du-project-owner).
- Diagnostic d’un blocage JSON — [audit local](REFERENCE.md#audit-et-fichiers-locaux-depuis-la-322).

## Blocage et reprise

Lire les [champs et conditions de block et resume](REFERENCE.md#blocage-et-reprise).

## Format des preuves

Avant de choisir une cible, de préparer les rapports ou de clôturer, consulter
[l’applicabilité](REFERENCE.md#applicabilité-et-cible-runtime) et le [contrat de preuve](REFERENCE.md#format-des-preuves).

## Compatibilité : baseline d’adoption

Avant adoption, vérifier [l’historique et les exemptions](REFERENCE.md#compatibilité--baseline-dadoption).

## Version du squelette et mise à jour du core

Lire la [procédure de mise à niveau](REFERENCE.md#version-du-squelette-et-mise-à-jour-du-core).
Inclure `project_control/REFERENCE.md` parmi les chemins autorisés lors du passage à la 3.23.

Le contrôleur vérifie la correspondance entre ce guide et le manuel. Un changement du
manuel exige une nouvelle empreinte dans le guide et une régénération du manifeste du socle.

<!-- reference-sha256: dd5309982c3a81bdd3604cbe83d28c6b9c4938d36d02afe7304fc4ab97f9b0b7 -->
