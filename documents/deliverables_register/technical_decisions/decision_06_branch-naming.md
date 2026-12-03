# Décision technique 06 — Git : nommage des branches lié aux tickets ClickUp

**Date :** 3 décembre 2026
**Statut :** Acceptée
**Décideurs :** Équipe Moozo

> **En bref :** les branches de travail portent le nom du ticket ClickUp (`MOOZO-CU-<id>_<Titre>`) au lieu des préfixes `feature/`, `fix/`, `docs/`… Raison : simplifier la gestion des tickets, dans la continuité du passage de Jira à ClickUp (décision 02).

---

## Contexte

Le Plan Qualité (`02_normes.md`, partie Branch) et le `CONTRIBUTING.md` (§1.1 et §1.2) définissent des branches préfixées par le type de travail : `feature/nom-feature`, `fix/nom-fix`, `refactor/nom-refactor`, `docs/nom-doc` et `test/nom-test`. Le lien avec le ticket n'y est demandé que « lorsque possible », avec des exemples du type `feature/MOOZO-42-create-event`.

Depuis la [décision 02](decision_02_org-software.md), le suivi du projet (backlog, sprints, tickets) est fait dans ClickUp. Les branches utilisées dans les dépôts suivent déjà le format `MOOZO-CU-<id>_<Titre>`, qui ne correspond plus à ce que décrivent les documents.

## Décision

Toute branche de travail est créée à partir d'un ticket ClickUp et porte le nom `MOOZO-CU-<id>_<Titre>`, copié directement depuis le ticket, par exemple `MOOZO-CU-1an5q3z9dzc_Api-design`. Les préfixes `feature/`, `fix/`, `refactor/`, `docs/` et `test/` sont abandonnés. Les branches `main` et `develop` ne changent pas.

## Justification

- **Simplicité :** le nom est copié directement depuis le ticket ClickUp : un seul format pour tous les types de travail, sans avoir à choisir un préfixe ni à inventer un nom.
- **Gestion des tickets :** l'intégration GitHub de ClickUp associe automatiquement la branche à son ticket, puisque l'identifiant du ticket figure dans le nom. Le suivi du ticket à la pull request n'exige aucune saisie manuelle.
- **Cohérence avec l'existant :** le nom suit l'outil retenu à la décision 02 et reprend le format déjà utilisé dans les dépôts.

## Alternatives considérées

| Option | Avantages | Inconvénients |
| ------ | --------- | ------------- |
| **Préfixe par type + nom libre** (`feature/nom-feature`, format du `CONTRIBUTING.md`) | Le type de travail se lit dans le nom de la branche | Lien avec le ticket facultatif ; choix du préfixe et du nom à chaque branche |
| **Préfixe par type + numéro de ticket** (`feature/MOOZO-42-create-event`) | Type et ticket visibles dans le nom | Deux informations à saisir à la main ; format plus long |
| **`MOOZO-CU-<id>_<Titre>`** (retenu) | Un seul format, lié au ticket ClickUp ; même nom pour tous les types de travail | Le type de travail ne se lit plus dans le nom de la branche |

## Conséquences

- Mise à jour du `CONTRIBUTING.md` (§1.1 et §1.2) et du Plan Qualité (`02_normes.md`, partie Branch) avec le nouveau format.
- Le type de travail reste porté par le préfixe des messages de commit (`feat`, `fix`, `docs`, `refactor`, `test`, `chore`), défini dans le Plan Qualité.
- Une branche sans ticket ClickUp n'a plus de format prévu : il faut créer le ticket avant la branche, puis copier le nom depuis ClickUp.
- Les branches existantes au format `feature/…` ne sont pas renommées automatiquement.
