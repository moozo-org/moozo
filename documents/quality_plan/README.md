# Plan assurance qualité Moozo

Source de référence du plan qualité. Les fichiers Markdown de ce dossier sont la version vivante : on les modifie directement. Les PDF du dossier `pdf/` sont des photos figées de ces fichiers à une date donnée.

## Sommaire

| Fichier                                                  | Contenu                                                                                       |
| -------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| [01_organisation.md](01_organisation.md)                 | Structure organisationnelle (OBS), cartographie des compétences, rôles                        |
| [02_normes.md](02_normes.md)                             | Normes Git (branches, commits) et de code (Go, Python, React)                                 |
| [03_methodologie.md](03_methodologie.md)                 | Méthodologie de travail                                                                       |
| [04_outils.md](04_outils.md)                             | Outils du projet (Git, ClickUp, documentation dans le dépôt, Slack, Figma...)                 |
| [05_tests.md](05_tests.md)                               | Stratégie de tests, critères de qualité et de couverture, workflow                            |
| [06_onboarding.md](06_onboarding.md)                     | Documentation d’onboarding (README, CONTRIBUTING)                                             |
| [07_choix_technologiques.md](07_choix_technologiques.md) | Choix technologiques, infrastructure et architecture                                          |
| [08_iam.md](08_iam.md)                                   | Gestion des identités et des accès : groupes, accès GitHub, Azure, bases de données et outils |

## Structure

```
quality_plan/
  README.md
  01_organisation.md ... 10_stockage_hot_warm_cold.md
  pdf/               versions figées
    quality_plan_v1.0.pdf, quality_plan_v1.1.pdf, quality_plan_v2.0.pdf, quality_plan_v2.1.pdf
```

## Versions

| Version | Fichier                                                | Remarque                                                                                                             |
| ------- | ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------- |
| v1.0    | [pdf/quality_plan_v1.0.pdf](pdf/quality_plan_v1.0.pdf) | première version complète, point de départ de la conversion en Markdown (31 octobre 2026)                            |
| v1.1    | [pdf/quality_plan_v1.1.pdf](pdf/quality_plan_v1.1.pdf) | version générée le 6 novembre 2026, à partir des fichiers Markdown                                                   |
| v2.0    | [pdf/quality_plan_v2.0.pdf](pdf/quality_plan_v2.0.pdf) | version générée le 3 décembre 2026 : Brevo, email uniquement, nommage des branches `MOOZO-CU-<id>_<Titre>`           |
| v2.1    | [pdf/quality_plan_v2.1.pdf](pdf/quality_plan_v2.1.pdf) | version générée le 3 décembre 2026 : ajout de la partie sur la gestion des identités et des accès (IAM), à compléter |

Les brouillons v0.0 à v0.3 ont été retirés du dépôt le 6 novembre 2026. Ils restent consultables dans l’historique git (commit `19546d9`).

### Publier une nouvelle version

1. Mettre à jour les fichiers Markdown.
2. Générer le PDF et le déposer dans `pdf/` sous le nom `quality_plan_vX.Y.pdf`. L’outillage de génération (Docker, pandoc, typst) n’est pas versionné.
3. Poser un tag git `quality-plan-vX.Y`.
4. Ne jamais modifier un PDF existant : une correction donne une nouvelle version.

## Conventions

- Un fichier par grande partie, numéroté dans l’ordre du document, avec un seul titre de niveau 1 par fichier.
- Le schéma d’architecture technique n’est écrit qu’une fois, dans `../diagrams/technical_architecture.md`. Le plan qualité l’appelle avec le repère `<!-- include: ../diagrams/technical_architecture.md -->`, remplacé par le diagramme à la génération du PDF. Les autres schémas (organigramme, pipeline CI/CD) sont en Mermaid dans les fichiers.
- Le contenu correspond à la v2.0. Évolutions depuis la v1.1 : Brevo pour l’envoi des emails (email comme seul canal de communication) et nommage des branches lié aux tickets ClickUp (décision technique 06).
