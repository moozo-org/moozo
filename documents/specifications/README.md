# Cahier des charges Moozo

Source de référence du cahier des charges. Les fichiers Markdown de ce dossier sont la version vivante : on les modifie directement. Les PDF du dossier `pdf/` sont des photos figées de ces fichiers à une date donnée.

## Sommaire

| Fichier | Contenu |
|---|---|
| [00_contexte.md](00_contexte.md) | Contexte, problématique, objectifs, étude de marché, valeur ajoutée, PBS et WBS |
| [01_utilisateur.md](01_utilisateur.md) | Inscription, vérification, connexion, mot de passe oublié, profil, suppression du compte |
| [02_evenements.md](02_evenements.md) | Événements, invités, RSVP, plan de salle, programmation, tâches, options |
| [03_paiements.md](03_paiements.md) | Moyens de paiement, paiement, historique, remboursement, litiges |
| [04_messagerie.md](04_messagerie.md) | Conversations, messages, notifications |
| [05_photos.md](05_photos.md) | Ajout, suppression et visualisation des photos |
| [06_prestations.md](06_prestations.md) | Prestations des prestataires et demandes de prestation |
| [07_administration.md](07_administration.md) | Modération des prestataires, des prestations et des avis, sanctions |
| [08_pilotage.md](08_pilotage.md) | Tableau des ressources, planning, gestion des risques |

Chaque fichier de domaine (01 à 07) contient une partie fonctionnelle (user stories et critères d’acceptation) puis une partie technique (règles métier, API, validations, tests).

## Structure

```
specifications/
  README.md
  00_contexte.md ... 08_pilotage.md
  wbs/               un diagramme Mermaid du WBS par domaine
  pdf/               versions figées
    wbs/             un PDF d'une page par domaine du WBS
    specifications_v1.0.pdf, specifications_v1.1.pdf, specifications_v2.0.pdf
```

## Versions

| Version | Fichier | Remarque |
|---|---|---|
| v1.0 | [pdf/specifications_v1.0.pdf](pdf/specifications_v1.0.pdf) | première version complète, point de départ de la conversion en Markdown (31 octobre 2026) |
| v1.1 | [pdf/specifications_v1.1.pdf](pdf/specifications_v1.1.pdf) | version générée le 6 novembre 2026, à partir des fichiers Markdown |
| v2.0 | [pdf/specifications_v2.0.pdf](pdf/specifications_v2.0.pdf) | version générée le 3 décembre 2026 : contrat OpenAPI, email uniquement, Brevo. Les PDF du WBS (`pdf/wbs/`) sont régénérés à la même date |

Les brouillons v0.0 à v0.3 ont été retirés du dépôt le 6 novembre 2026. Ils restent consultables dans l’historique git (commit `19546d9`).

Les fichiers Markdown correspondent à la v2.0. Évolutions depuis la v1.1 :

- Les parties techniques suivent le contrat OpenAPI du backend : routes, corps de requête, champs et valeurs de statut (en anglais, en minuscules).
- L’email est le seul canal de communication. Il n’y a plus de SMS ni de numéro de téléphone, et la fonctionnalité « Choisir le mode d’envoi » est supprimée.
- Brevo remplace Azure Communication Services pour l’envoi des emails (tableau des ressources du pilotage compris).
- Le tableau des ressources des phases 0 et 1 suit l’infrastructure V1 déployée le 27 novembre 2026 : site statique Storage au lieu de Static Web Apps, Azure Container Registry, pas de passerelle ni d’endpoints privés.
- Organisateurs et prestataires ont deux parcours d’inscription distincts côté front, mais une seule route côté backend, `POST /auth/register`, avec le champ `role` (`organizer` ou `provider`). Les justificatifs du prestataire sont envoyés ensuite par `POST /providers/me/documents`.
- Les conversations sont regroupées sous `/conversations` (étiquette d’événement facultative), les invités peuvent être ajoutés en lot, et les réponses RSVP passent par les identifiants des invités.

### Publier une nouvelle version

1. Mettre à jour les fichiers Markdown.
2. Générer le PDF et le déposer dans `pdf/` sous le nom `specifications_vX.Y.pdf`. L’outillage de génération (Docker, pandoc, typst) n’est pas versionné.
3. Poser un tag git `specifications-vX.Y`.
4. Ne jamais modifier un PDF existant : une correction donne une nouvelle version.

Les diagrammes du WBS sont dans `wbs/` (un fichier Markdown Mermaid par domaine, lisible directement sur GitHub). Les PDF d’une page liés depuis `00_contexte.md` sont dans `pdf/wbs/`.

## Conventions des fichiers

- Les routes, corps de requête, noms de champs et valeurs de statut des parties techniques suivent le contrat OpenAPI du backend (`backend/internal/api/openapi`), qui fait foi ; les valeurs sont en anglais.
- Un fichier par domaine : `# Domaine`, puis `## Partie fonctionnelle` et `## Partie technique`.
- Un domaine regroupé en sous-parties (Événements, Administration, Messagerie, Photos) a un niveau de titre en plus : sous-partie, fonctionnalité, puis rubrique.
- Rubriques fonctionnelles : `User story`, `Critères d'acceptation`. Rubriques techniques : `Règles métier`, `API`, `Validations`, `Tests`.
- Les titres sont écrits en minuscules avec une majuscule initiale, sans point final. Le contenu des paragraphes reprend la v1.1, hors évolutions listées dans « Versions ».

## Points à clarifier

- `01_utilisateur.md`, « Inscription d’un prestataire » : liste des justificatifs officiels, formats et taille maximale, et libellé du lien « Devenir prestataire » à définir (dépend de la visite chez l’avocat du 4 décembre 2026).
- `02_evenements.md`, « Supprimer un invité » : suppression définitive (hard delete) ou conservée (soft delete) à trancher.
- `08_pilotage.md` : le planning renvoie vers le Gantt ClickUp et la matrice des risques vers un classeur Excel externe.

## Structure d’une spec technique

Chaque fonctionnalité de la partie technique suit le même plan : objectif, règles métier, API, validations, tests. Le schéma de base de données est prévu dans un document séparé.
