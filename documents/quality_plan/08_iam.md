# Gestion des identités et des accès (IAM)

Cette partie décrit qui a accès à quoi sur le projet Moozo : les groupes, les dépôts GitHub, les ressources Azure, les bases de données et les outils collaboratifs. Les règles de branches et de pull requests sont décrites dans [Normes](02_normes.md), les secrets applicatifs dans [Choix technologiques](07_choix_technologiques.md).

## Qui a accès à quoi

Vue d’ensemble par membre de l’équipe. Le détail de chaque colonne est dans les sections suivantes.

| Membre | Groupe(s) | GitHub | Azure | MongoDB Atlas | Outils |
|---|---|---|---|---|---|
| Paul DECAUCHY | | | | | |
| Mehdi BOUYDARNE | | | | | |
| Pierre-Alexis THIEBOT | | | | | |
| Grégoire VAILLANT | | | | | |
| Kesavan NAGENDRAN | | | | | |
| Serge GABA | | | | | |

## Principes

À compléter : principes directeurs de la politique d’accès (moindre privilège, séparation des environnements, authentification forte, traçabilité).

## Groupes

Les droits sont attribués à des groupes, pas à des personnes.

| Groupe | Membres | Périmètre |
|---|---|---|
| | | |

### Compte d’urgence

À compléter : règle d’utilisation, détenteurs et alerte en cas d’utilisation.

## Accès GitHub

### Rôles de l’organisation

| Rôle | Personnes |
|---|---|
| | |

### Accès par dépôt

Organisation GitHub : `moozo-org`.

| Dépôt | Contenu | Responsable (Maintain) | Écriture (Write) | Lecture (Read) |
|---|---|---|---|---|
| `moozo` | Documentation (cahier des charges, plan qualité, registre des livrables) et présentation publique | | | |
| `backend` | API Go (Ogen) et contrat OpenAPI | | | |
| `frontend-web` | Frontend web (React TS) | | | |
| `frontend-mobile` | Application mobile (Flutter) | | | |
| `ai` | Microservice IA de reconnaissance faciale (Python) | | | |
| `infra` | Infrastructure as Code (Terraform) | | | |

## Accès Azure et infrastructure

### Accès des membres

| Ressource | Environnement | Groupe | Rôle |
|---|---|---|---|
| | | | |

### Identités machines

Identités utilisées par les services et par la CI/CD, sans secret statique lorsque c’est possible.

| Identité | Mécanisme d’authentification | Rôle et permissions | Périmètre |
|---|---|---|---|
| API Go | Identité managée (Managed Identity) | | |
| Microservice IA | Identité managée (Managed Identity) | | |
| CI/CD (GitHub Actions) | | | |

## Accès aux bases de données et services externes

| Service | Environnement | Groupe | Rôle |
|---|---|---|---|
| MongoDB Atlas | | | |
| Stripe | | | |
| Brevo | | | |
| Registrar du nom de domaine | | | |

## Accès aux outils collaboratifs

| Outil | Usage | Administrateur(s) | Droits de l’équipe | Règle de sécurité |
|---|---|---|---|---|
| GitHub | | | | |
| ClickUp | | | | |
| Figma | | | | |
| Slack | | | | |
| Google Drive | | | | |
| WhatsApp | | | | |

## Secrets et données sensibles

Les secrets applicatifs sont stockés dans Azure Key Vault (voir [Choix technologiques](07_choix_technologiques.md)).

| Secret ou donnée | Stockage | Qui peut y accéder | Rotation |
|---|---|---|---|
| Clés Stripe | Azure Key Vault | | |
| URI MongoDB | Azure Key Vault | | |
| Clé API Brevo | Azure Key Vault | | |
| Autres clés API | Azure Key Vault | | |
| Photos et données de reconnaissance faciale | Azure Blob Storage (chiffré au repos, région France) | | |

## Cycle de vie des accès

### Arrivée d’un nouveau membre

À compléter : étapes, responsables et vérifications (authentification forte, groupes, outils).

### Départ d’un membre ou compromission

À compléter : délai de désactivation, accès à retirer, secrets à renouveler.

### Revue périodique des accès

À compléter : fréquence, responsable et lieu où est consigné le rapport.
