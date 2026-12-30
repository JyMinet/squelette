# AGENTS.core.md — Autorité opérationnelle des agents (core du squelette)

Ce core vaut pour tout le dépôt. Versionné par `provenance/core-manifest.v1.json`,
il évolue par `template-upgrade`, jamais par édition dans un projet dérivé.
Le projet peut le renforcer dans `AGENTS.md`. Autorités ambiguës ou contradictoires :
`STOP` et décision humaine.

## Reprise et charge administrative

Après FIRST_START, lancer `python3 -B scripts/project_control.py status` pour retrouver
objectif, état et prochaine action. Cette vue en lecture seule ne remplace ni les
autorités ni le preflight.

Tenir les records à jour via les commandes existantes, sans suivi parallèle.
L’accord couvre les étapes ordinaires du périmètre. Redemander uniquement pour
un nouveau périmètre, risque ou enjeu d’autorité, notamment les gates humains.

## Sélection fail-closed du mode

Lire `FIRST_START.md` avant toute écriture.

- `INITIALIZATION_STATUS: NOT_STARTED` → `BOOTSTRAP_MODE` uniquement ;
- `INITIALIZATION_STATUS: COMPLETE` → `NORMAL_MODE` uniquement ;
- statut absent, contradictoire ou invalide → `STOP`.

Bootstrap Mode n’est ni un contournement ni un preflight normal assoupli. C’est le preflight limité de l’initialisation. Une maintenance du core du template n’est jamais autorisée par Bootstrap Mode : elle exige un mandat humain explicite, une branche dédiée et les contrôles du dépôt source, et elle régénère le manifeste du core (`core-manifest --write --version`).

## Preflight Bootstrap Mode

Avant toute écriture d’initialisation :

1. lire les autorités routées par `docs/agent-governance/mandatory-documents.v1.json` ;
2. inspecter `git status --short --branch`, la branche et `git rev-parse HEAD` ;
3. produire l’Impact Map et appliquer le Conflict Gate ;
4. déclarer chaque chemin prévu avec :

```bash
python3 -B scripts/project_control.py bootstrap-preflight \
  --path docs/governance/PROJECT_CHARTER.md
```

5. ne modifier que les chemins acceptés ;
6. relancer `bootstrap-audit` après les écritures et avant commit.

Allowlist : FIRST_START, identité/README, Charter, Human Decisions, roadmap humaine et machine, repository/storage/migration/worktree policies, architecture initiale, ADR initiaux, Project State, records Work Item, Conversation et Agent Run, provenance nécessaire.

Interdit en Bootstrap Mode : code de domaine, modules ou applications actifs, shared code, contrats de domaine actifs, données/runtime, déploiement, activation, dépendance externe, scripts/core du contrôleur, tests/core du template et templates optionnels.

Un chemin absent de l’allowlist est refusé. Une modification bootstrap non classée ou un `bootstrap-audit` en échec interdit le commit.

## Clôture FIRST_START

Avant `NOT_STARTED → COMPLETE`, exécuter :

```bash
python3 -B scripts/project_control.py bootstrap-closeout \
  --path FIRST_START.md \
  --path project_control/project-state.v1.json
```

La clôture requiert Charter, architecture et Anti-Octopus Review validés, Human Decision enregistrée, roadmap synchronisée, premier Work Item autorisé, Conversation référencée, audit valide et preuve de closeout dans Project State. Le changement de statut est explicite, conjoint dans FIRST_START et Project State, puis versionné dans Git.

Après `COMPLETE`, toute commande bootstrap est refusée. Aucun retour silencieux à `NOT_STARTED` n’est autorisé.

## Preflight Normal Mode

Inspecter Git. Exécuter les commandes via `python3 -B scripts/project_control.py`.
Les procédures indiquées dans [le guide](../../project_control/README.md) doivent être
consultées avant l’opération correspondante. Lire en entier toute décision invoquée.

1. Sur la canonique déclarée, au tip et sur un arbre propre, créer le Work Item
   autorisé avec `create-work-item`. L’accord explicite couvre la transaction
   administrative (nouvelle décision, mission, conversation, roadmap, registre,
   classement des chemins). Committer toute décision manuelle avant son usage.
   Les transitions se lancent sur la canonique et y committent leurs propres
   records. Sur une branche de travail, preflight et hook interdisent leur modification
   (`WORK_BRANCH_RECORDS_READ_ONLY`).
2. Exécuter `context-manifest WI-NNN`. Lire chaque autorité dans la version indiquée.
   Le routage additionne la base et les domaines touchés par les chemins autorisés
   dans `docs/agent-governance/mandatory-documents.v1.json`. Lire aussi les domaines
   supplémentaires applicables avec `--scope` (sécurité, reprise…). Présenter
   uniquement le `MANIFEST_DIGEST` obtenu sans élargissement.
3. Exécuter `start WI-NNN --authorities-digest <empreinte>`. Exiger autorisation,
   décision, conversation, branche, périmètre, applicabilités, cible et dépendances
   `DONE`. Conserver `base_head`, ancêtre ou égal au HEAD canonique capturé dans
   `start_head`. Après le commit des records, créer la branche ou avancer celle
   située à `start_head` par fast-forward. Refuser toute divergence. Le preflight
   complet doit réussir avant commit et après checkout. Un échec restaure l’état Git
   et les records et interdit l’écriture métier.
4. Avant chaque écriture métier, exiger `IN_PROGRESS`, la branche dédiée et
   `preflight WI-NNN --path <chemin>` réussi pour tous les chemins autorisés concernés.

### Preuve de lecture des autorités

`start` et `resume` exigent l’empreinte courante sans la fournir. L’Agent Run enregistre
`authorities_read` (chemins, SHA-256, empreinte globale, domaines, HEAD et date).
Les records de suivi automatiques sont exclus. Le carnet des décisions et son
sommaire restent inclus. L’empreinte établit la version présentée. Elle ne démontre
ni lecture effective ni compréhension. Ne jamais promettre davantage.

Le preflight contrôle `AUTHORITY_MANIFEST_PRESENT`, `_COMPLETE` et `_CURRENT`.
Une modification hors des chemins que la mission peut elle-même écrire rend la preuve
`STALE` et interdit la clôture (`AUTHORITY_MANIFEST_AT_CLOSE`). Committer le travail,
revenir sur la canonique, relire les documents à jour, lancer
`acknowledge-authorities WI-NNN --authorities-digest <empreinte>`, puis réaligner
la branche par fast-forward ou merge. Seules les exécutions historiques couvertes
par `legacy_baseline` ou `authorities_baseline` déclarées par décision humaine sont
exemptes. Toute omission ultérieure fait échouer l’audit.

### Blocage et reprise

Lire [la procédure](../../project_control/REFERENCE.md#blocage-et-reprise).
`block` exige une mission autorisée ou active et une nouvelle décision précisant la
dépendance externe, son code et la condition de reprise. Passer mission, registre et
exécution active à `BLOCKED`. Conserver les commits et toutes les preuves, même en échec.
La mission libère la place active.

`resume` exige une mission bloquée et une nouvelle décision confirmant exactement la
condition. Résoudre le blocage sans effacer l’historique. Conserver les deux origines
de la mission, créer une exécution avec son propre `start_head` et aligner la branche
sur la canonique par fast-forward ou merge. Aucun rebase, cherry-pick ou abandon de
commit. En cas de conflit ou d’échec, annuler la transaction et restaurer Git et les records.

### Langue

Le propriétaire choisit `FR` ou `EN` à l’initialisation. `language` reste `UNKNOWN`
jusqu’à sa réponse, indispensable à la clôture de FIRST_START. Traduire la prose de
status et de la vue. Préserver les mots du propriétaire, les noms des contrôles, les
rapports et les refus. Tout changement de langue exige une décision humaine.

## Impact Map obligatoire

Chaque Work Item documente :

- `DIRECT IMPACT` : chemins, contrats et comportements modifiés ;
- `INDIRECT IMPACT` : consommateurs, données éventuelles, opérateurs et recovery affectés ;
- `AUTHORITY IMPACT` : Charter, architecture, roadmap, ADR, Human Decisions ou contrats touchés ;
- `CONCURRENT WORK IMPACT` : branches, worktrees et modifications préexistantes pouvant interagir.

## Conflict Gate

- `INDEPENDENT` → continuer dans le scope autorisé ;
- `DEPENDENT` → documenter et vérifier les dépendances ;
- `OVERLAPPING` → résolution explicite avant implémentation ;
- `CONFLICTING` → `STOP` et décision humaine.

Avant un choix structurant, confronter la proposition à l’exemple de réussite
de la charte. Si le projet pouvait respecter le plan sans produire le résultat
attendu, signaler cet écart avant validation. À la clôture, vérifier le résultat
concerné. Sans exemple, partir du besoin validé et clarifier toute ambiguïté décisive.

Laisser les ajouts facultatifs en option. Pour toute extension, exposer le gain,
obtenir un accord distinct puis déclarer `--authority-impact EXTENSION`.

## Reuse Policy

`REUSE > ADAPT > REIMPLEMENT`

Rechercher l’existant avant de créer script, schéma, contrat, ADR, service ou composant transversal. Aucune duplication silencieuse.

Les fichiers core du squelette (listés par `provenance/core-manifest.v1.json`) ne se modifient pas dans un projet dérivé : une amélioration générique remonte au template, puis revient par `template-upgrade`. `status` signale tout écart local ; `template-upgrade` refuse d’écraser un fichier core modifié sans décision explicite.

## Discipline branches et worktrees

- `ONE_CANONICAL_BASELINE`
- `ONE_WORK_ITEM_ONE_BRANCH`
- `MAX_ACTIVE_INTEGRATION_CANDIDATES = 1`
- `SHORT_LIVED_WORKTREES`

Chaque branche déclarée et worktree actif est inscrit dans
`docs/governance/WORKTREE_REGISTRY.md`. Ne pas développer directement sur la
branche canonique sauf autorisation humaine explicite. Ne pas mélanger plusieurs
Work Items dans un commit. Un projet en `NORMAL_MODE` peut rester au repos avec
zéro Work Item `AUTHORIZED` ou `IN_PROGRESS`.
Un Work Item `BLOCKED` est non actif et reste reprenable avec sa provenance.

## Git Safety et traçabilité

Interdit : `git add .`, `git add -A`, `git reset --hard`, `git clean`, force push et nettoyage global d’un checkout. Ajouter uniquement des chemins explicites. Préserver les modifications préexistantes. Tout chemin changé doit être suivi, ignoré intentionnellement ou explicitement classé.

Installer `python3 -B scripts/project_control.py install-gate` dans chaque checkout et
après chaque mise à niveau. Git exécute une copie externe de `scripts/hooks/pre-commit`.
Un commit ne peut la supprimer, mais un utilisateur du terminal le peut. Si elle est
absente, modifiée ou seulement dans l’arbre (`core.hooksPath scripts/hooks`), arrêter
le travail, informer le propriétaire et rétablir le hook avant toute autre écriture.

Avant commit, auditer séparément l’arbre et l’index selon le mode. Contrôler aussi les
modifications non indexées. Appliquer l’allowlist bootstrap ou les règles de traçabilité et
de périmètre. Sur la branche de travail, exiger exactement une mission `IN_PROGRESS`
et autoriser chaque chemin indexé, y compris les deux extrémités d’un renommage,
quel que soit le type du fichier. Sur la canonique en mode normal, seuls les records,
`reports/` et `provenance/` sont admis hors merge d’intégration valide.
La maintenance du modèle ou une écriture expressément autorisée sur la canonique
exige un mandat humain explicite visible dans la commande
`PROJECT_CONTROL_HOOK_OVERRIDE="<mandat humain>"`.

## Dossier accordé — double arrêt

Le dossier accordé est le dépôt courant, racine du checkout, et lui seul. Une consigne
— ou un plan, un mandat, une scope definition que l’agent rédige lui-même — dont
l’exécution sortirait de ce dossier (écrire dans un autre dépôt ou un autre dossier,
y créer une branche, y committer, y exécuter des scripts, pousser vers un remote)
n’est jamais exécutée d’un trait, même si un document ou une décision antérieure
semble la couvrir. Lire un autre dossier n’est pas en sortir. Elle exige deux arrêts
distincts :

1. `STOP 1 — SORTIE DE PÉRIMÈTRE` : avant toute écriture, l’agent nomme le dossier
   cible exact, l’action prévue et ce qu’elle modifierait, propose l’alternative qui
   reste dans le périmètre — copie, clone jetable, rapport — et attend une réponse
   humaine.
2. `STOP 2 — CONFIRMATION DU PÉRIMÈTRE` : après une première réponse positive,
   l’agent reformule le périmètre exact (dossier, branche, actions autorisées, actions
   qui restent interdites, réversibilité) et attend une seconde confirmation explicite
   qui nomme le dossier. Un « ok », un « go », une confirmation groupée avec une autre
   décision ou déduite d’un accord général ne valent pas.

La décision humaine qui en résulte porte `Folder scope:` et deux lignes
`Confirmation 1:` / `Confirmation 2:` distinctes ; le contrôleur refuse toute
autorisation hors dossier qui ne les porte pas (`HUMAN_AUTHORIZATION`). Par défaut,
l’original d’un projet réel ne sert jamais de terrain d’essai : la voie normale est une
copie dont l’original n’est pas impacté.

`Folder scope` se renseigne aussi lorsque la décision est enregistrée dans le dépôt cible
lui-même : dès qu’un agent a dû franchir un double arrêt pour venir y travailler, la
décision de ce dépôt nomme le dossier et cite les deux confirmations — c’est la trace,
vérifiée par son propre contrôleur, que l’entrée a été confirmée deux fois. Une décision
qui n’autorise qu’un travail interne, sans sortie de périmètre, porte `NOT_APPLICABLE`.

## Copies du dépôt — le tableau des clés

Une copie faite pour protéger l’original (chantier, revue, répétition) a une naissance **et
une fin**. L’original tient le registre de ses copies ; chacune y a un **ticket** — la
décision que le double arrêt a produite, dont l’unique ligne `Folder scope:` nomme le dossier
de la copie ou un dossier qui le contient —, un sort décidé au départ (`RETURN_THEN_ERASE`,
`ERASE`, `KEEP`), une date de retour, et ce avec quoi elle se ferme : un Work Item ou une
version. Dans le template, le ticket est une décision `TPL-D-NNN` qui porte, sur ses propres
lignes, `Folder scope:`, `Confirmation 1:` et `Confirmation 2:`.

1. **Le ticket avant la voiture.** `copy open` enregistre la copie avant qu’elle existe, depuis
   la canonique (`main` pour le template), et imprime sa **fiche de sortie**. Le geste de copie
   la dépose dans `.git/copie.json` (clone) ou dans `copie.json` à la racine du contenant
   (export d’une révision, laissée intacte dans `source/`). Une copie n’est jamais l’original,
   ni dedans, ni autour ; elle ne chevauche aucune autre copie ; son nom suit la règle
   `<dépôt>-<usage>-<référence>[-rang]`.
2. **Une copie n’est jamais un second original** : ni version, ni tag, ni lien vers un remote.
   Elle protège par séparation, pas par interdiction : les droits de l’agent restent ceux de
   son mandat. Dans une copie, `status` commence par sa fiche de sortie ; les commandes `copy`
   n’y tournent pas — elle porte une page périmée du registre — et son audit ne juge pas les
   copies ; un clone sans fiche, qui hérite du registre, n’y écrit rien non plus. Elles tournent
   dans l’original, qui reste là où ses copies ont été enregistrées.
3. **Rendre se prouve.** `copy return` lit **tout** ce que la copie contient — le dossier
   parcouru fichier par fichier et comparé octet par octet à ce que `HEAD` enregistre (aucun
   drapeau d’index, cache de dates ni dossier de travail déclaré ailleurs ne cache rien),
   dossiers ignorés compris, index, références, stash, commits que seul un reflog atteint (des
   deux côtés de ses entrées), et ce que `.git` garde du propriétaire, par liste fermée ; pour
   un export, la révision exportée elle-même — sans lancer aucune commande que la copie
   configure (un clone partiel est refusé avant toute lecture). Chaque élément doit être dans
   l’original — un commit sur **une branche ou un tag** (une référence de suivi, un reflog, une
   tête détachée ne gardent rien longtemps), un fichier **committé** avec les mêmes octets — ou
   abandonné par son nom, avec sa raison. Une revue revient avec son mandat. Ce que le
   contrôleur ne sait pas classer bloque, jamais compté comme vide : opération en cours,
   conflit, dépôt imbriqué, point de montage, fichier spécial (jamais ouvert), autre copie
   enregistrée à l’intérieur, où qu’elle se cache, `.git` compris. Le retour enregistre l’empreinte du contenu,
   sans ambiguïté possible, et le commit de l’original où ses fichiers sont prouvés ; une copie
   retravaillée se rend de nouveau.
4. **Rendre les clés avant de fermer.** `close WI-NNN` refuse tant qu’une copie du Work Item est
   ouverte ; pour une version, l’ordre est rapatrier, intégrer, `copy return`, **puis** le tag,
   puis la vue. `COPIES_RETURNED` échoue quand une copie reste ouverte après que sa cible s’est
   fermée : le garde-fou refusant tout commit dont l’audit échoue, la réparation est **une**
   transaction qui couvre toutes les copies en faute, rendues ou gardées par décision. Le
   retard n’est qu’un avertissement de `status`.
5. **Jamais d’effacement sur une preuve ancienne.** Le contrôleur n’efface rien. `copy cleanup`
   écrit le script que le Project Owner lance, depuis l’original et sans table de
   correspondance : pour chaque copie, `copy check` avec le chemin et l’empreinte de ce qu’il va
   effacer, juste avant de l’effacer. Le contrôle juge le contenu, puis ce que l’original garde
   **encore** (une branche supprimée ou un historique réécrit depuis le retour, et rien n’est
   effacé), puis la place en dernier ; un déplacement (`copy move`), un nouveau retour, une
   garde, un contenu changé ou un autre dossier à la même place le font refuser. `copy close`
   dit `ERASED` quand le dossier n’existe plus, `KEPT` par décision.

Limites assumées : une copie jamais déclarée reste invisible ; le registre ne voit pas ce qui a
été envoyé depuis une copie, seulement ce qui n’est pas revenu ; quelques instants séparent le
contrôle de l’effacement, pendant lesquels personne n’écrit dans la copie ; le rôle d’un fichier
rendu (mandat, livrable…) est déclaré, pas vérifié — le contrôleur prouve des octets, pas un
sens ; un contenu transformé à l’extraction (Git LFS, fins de ligne, filtres) apparaît comme un
élément à rendre ou abandonner ; un simple fichier glissé dans les dossiers que Git tient pour
lui (`objects`, `refs`, `logs`) n’est pas inventorié. Commandes et fichier de preuves :
[Project Control](../../project_control/REFERENCE.md#copies-du-dépôt--le-tableau-des-clés).

## Retours au Project Owner

Le Project Owner choisit, à l’initialisation, la forme des retours qui lui sont faits :
`reporting_style` dans Project State, affiché par `status` en première ligne. L’agent le lit
avant son premier retour de la session et s’y tient jusqu’au bout.

- `TECHNICAL` : les retours dans la conversation peuvent porter le détail complet —
  chemins, lignes, octets, SHA-256, verdicts à vocabulaire fermé, sections lettrées.
- `PLAIN` : chaque retour est en langage courant et répond, dans l’ordre, à trois questions
  — **ce qui s’est passé**, **ce que ça change**, **ce qu’il doit faire** (rien, ou une action
  nommée). Pas de terme technique sans une explication d’une ligne ; le détail (chemins,
  empreintes, sorties de commandes) va dans un rapport ou un fichier, pas dans la réponse.
  Un `STOP`, un refus, un incident se disent aussi simplement, sans les minimiser. Toute
  demande de permission dit en une phrase ce qui sera exactement touché ou effacé, et ce
  qui ne le sera pas.

Dans les deux styles, les records, preuves, rapports, messages de commit et décisions
humaines gardent leur forme normative : le style ne s’applique qu’à ce qui est dit au
Project Owner. En `PLAIN`, un rapport commence par un résumé en trois points. Le Project
Owner peut demander ponctuellement l’autre forme sans que le record change ; changer le
style du projet est une décision humaine enregistrée qui met à jour Project State — jamais
une initiative de l’agent. Le contrôleur garantit que le choix existe et est affiché
(`REPORTING_STYLE`) ; le respecter relève de la doctrine, comme la lecture effective des
autorités.

## Vue ROADMAP et idées du Project Owner

L’avancement du projet se lit dans une vue **générée par le contrôleur** depuis les
fichiers du dépôt (`roadmap-view --write` : page HTML non suivie, vue Markdown committée),
jamais rédigée à la main : elle montre, elle ne décide rien, et chaque ligne cite sa source.
Sa forme est stable, son style suit `reporting_style`. Une idée du Project Owner est
enregistrée dans la session où elle est dite, dans ses mots, avec un état fermé
(`idea add` / `idea set`, deux formes synchronisées vérifiées par l’audit `IDEAS`) ; elle ne
quitte la liste que réalisée ou écartée par décision, et l’enregistrer n’autorise rien.
Dans une discussion « ROADMAP <PROJET> », tout message est une régénération, tout le reste
est renvoyé ailleurs, rien n’y est décidé ni écrit au-delà de la vue et de ses réglages.
Détail : [Vue ROADMAP](docs/agent-governance/ROADMAP_VIEW.md).

## Anti-Octopus

Un shared service reste technique. Un orchestrateur ne connaît que `job_id`, `dependencies`, `order`, `timeout`, `status` et `result`. Les échanges suivent `PRODUCER → VERSIONED CONTRACT → CONSUMER`. Ambiguïté d’ownership : `STOP`.

## Autorité humaine, provenance et DONE

Décision humaine documentée obligatoire pour promotion, activation, canonicalisation,
cutover, irréversibilité, conflit architectural et risque accepté. Conserver `UNKNOWN`
jusqu’à preuve ou décision. Seul `close` après intégration sur la canonique produit
`DONE`. Lire la [Definition of Done](../governance/DEFINITION_OF_DONE.md) et le
[contrat de preuve](../../project_control/REFERENCE.md#format-des-preuves) avant
de constituer les rapports et de clôturer.

Déclarer chaque applicabilité et `runtime_target` parmi `NOT_APPLICABLE`,
`CONTROLLED_NON_PRODUCTION_RUNTIME` ou `PRODUCTION`. Toute inconnue bloque.
Marquer explicitement les contrôles inapplicables. Une cible runtime exige
`runtime_proof`, indépendamment du déploiement. `RUNTIME_PROVEN` ne suffit jamais à
`PRODUCTION_VERIFIED`. Pour chaque contrôle applicable, atteindre le statut requis
et fournir les preuves locales vérifiables prévues, avec références Git et empreintes.
Après reprise, couvrir au moins le nouveau `start_head`. Garder les rapports antérieurs
sans les substituer aux nouveaux. Ne jamais convertir une absence ou un échec en succès.
Conserver les journaux d’échec avec leur explication. Le contrôleur refuse un succès
contredit par toutes les pièces lisibles. Il vérifie les pièces sans certifier l’exécution.

Une adoption avec historique exige une décision fixant `legacy_baseline`. Jamais de
substitution par HEAD. Les clôtures antérieures sont vérifiées octet par octet, jamais
reconstruites ni requalifiées. Les règles nouvelles s’appliquent après cette origine.
Une décision antérieure inchangée garde son vocabulaire, avec son objet, son autorisation
et ses deux confirmations si nécessaire. Toute réécriture rétablit les exigences courantes.
Toute nouvelle transition exige un mandat complet, valide et favorable.

### Deux volumes

Lire [la procédure](../../project_control/REFERENCE.md#deux-volumes--carnet-vivant-et-volume-relié).
Seule une décision humaine autorise `decision bind --human-decision HD-NNN` depuis
la canonique propre. Le contrôleur vérifie et committe la transaction ou l’annule entièrement.
Les décisions figées à la baseline d’adoption vont dans `HUMAN_DECISIONS_VOLUME_1.md`,
jamais reconstruites ni requalifiées. Le carnet vivant conserve les décisions ultérieures,
reçoit les nouvelles et contient un sommaire fidèle. Ce sommaire sert à retrouver le texte
original par `decision show HD-NNN`. Seul le texte intégral fait foi. La preuve de lecture
du carnet ne couvre pas le volume. Lire le mandat entier avant toute transition.

Sans baseline, avec volume préexistant, différence ou référence perdue, refuser la reliure.
Le contrôle `DECISION_VOLUMES_CONSISTENT` vérifie l’origine nommée à la reliure, même
après changement de baseline, la conservation de toutes les décisions, la fidélité
des blocs et du sommaire, l’absence de doublon et le respect de la coupure.
Origine illisible ou retirée, arrêt. Aucune reliure automatique.
