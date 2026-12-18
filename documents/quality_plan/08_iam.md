# Gestion des identités et des accès (IAM)

Cette partie décrit qui a accès à quoi sur le projet Moozo : les groupes, les dépôts GitHub, les ressources Azure, les bases de données et les outils collaboratifs. Les règles de branches et de pull requests sont décrites dans [Normes](02_normes.md), les secrets applicatifs dans [Choix technologiques](07_choix_technologiques.md).

> **Version proposée (18 décembre 2026).** Les droits ci-dessous découlent des périmètres de la matrice RACI. C’est la **cible** à atteindre. L’**état actuel** a été relevé sur GitHub le 17/12 et confirmé par l’équipe le 17-18/12 (Grégoire, Mehdi, Paul, Serge). Les choix marqués **Proposition** sont faits par le responsable sécurité et seront **validés en point avec Grégoire et Mehdi**. L’infrastructure Azure n’étant pas encore déployée, les sections Azure décrivent ce que Terraform devra créer.

## Qui a accès à quoi

Vue d’ensemble par membre de l’équipe. Le détail de chaque colonne est dans les sections suivantes.

| Membre | Groupe(s) | GitHub | Azure | MongoDB Atlas | Outils |
|---|---|---|---|---|---|
| Paul DECAUCHY | `dev-backend` | Maintain `backend` ; Write `ai`, `frontend-web` ; Read le reste | Lecture staging | Lecture/écriture staging | ClickUp, Slack, Figma |
| Mehdi BOUYDARNE | `infra`, `admins` | Owner de l’organisation ; Maintain `infra` ; Write `backend` | Propriétaire de l’abonnement (staging + prod) | Project Owner | ClickUp, Slack, Figma |
| Pierre-Alexis THIEBOT | `dev-ia`, `dev-backend` | Maintain `ai` ; Write `backend` ; Read le reste | Lecture staging | Lecture staging | ClickUp, Slack, Figma |
| Grégoire VAILLANT | `admins`, `dev-web` | Owner de l’organisation ; Maintain `moozo`, `frontend-web` | Lecture staging + prod | Lecture staging | ClickUp (admin), Slack (admin), Figma (admin) |
| Kesavan NAGENDRAN | `securite` | Read sur tous les dépôts ; Write `moozo` (documentation) ; accès aux alertes de sécurité | Lecteur sécurité (Security Reader + Log Analytics Reader) staging + prod | Lecture staging | ClickUp, Slack, Figma (lecture) |
| Serge GABA | `dev-mobile` | Maintain `frontend-mobile` ; Read le reste (besoin actuel : lecture de `backend`) | Aucun | Aucun | ClickUp, Slack, Figma |

## Principes

- **Moindre privilège** : chacun reçoit uniquement les droits nécessaires à son périmètre (RACI du chapitre [Organisation](01_organisation.md)). Un droit supplémentaire est demandé et accordé pour une durée limitée.
- **Droits par groupe** : les droits sont donnés à des groupes, jamais directement à une personne, sauf pour le compte d’urgence.
- **Séparation des environnements** : le local (docker-compose), staging et prod sont isolés. Personne n’a de droit d’écriture permanent sur la prod : les changements passent par la CI/CD (Terraform + GitHub Actions).
- **Authentification forte** : la MFA est obligatoire sur GitHub, Azure (Entra ID), MongoDB Atlas, ClickUp et Slack.
- **Pas de secret statique** quand c’est possible : identités managées pour les services, OIDC pour GitHub Actions, Key Vault pour le reste.
- **Traçabilité** : les actions sont journalisées (audit log GitHub, Azure Activity Log, Atlas Activity Feed) et les accès sont revus régulièrement (voir [Revue périodique des accès](#revue-périodique-des-accès)).

## Groupes

Les droits sont attribués à des groupes, pas à des personnes.

| Groupe | Membres | Périmètre |
|---|---|---|
| `admins` | Grégoire, Mehdi | Administration de l’organisation GitHub, de l’abonnement Azure et des outils. Limité à 2 personnes. |
| `dev-backend` | Paul, Pierre-Alexis | API Go, contrat OpenAPI, base MongoDB (staging) |
| `dev-ia` | Pierre-Alexis | Microservice IA Python |
| `dev-web` | Grégoire | Frontend web React |
| `dev-mobile` | Serge | Application mobile Flutter |
| `infra` | Mehdi | Terraform, Azure, CI/CD, supervision |
| `securite` | Kesavan | Lecture transverse (code, configuration, logs, alertes) pour l’audit et la supervision sécurité ; aucun droit d’écriture sur le code applicatif |

### Compte d’urgence

- **Usage** : uniquement si les comptes administrateurs normaux sont inaccessibles (perte de MFA, compte compromis, départ imprévu).
- **Détenteurs** (**Proposition**) : un compte Azure « break-glass » (Global Administrator) dont les identifiants sont partagés en deux moitiés entre Grégoire et Mehdi, stockés hors ligne dans un gestionnaire de mots de passe.
- **Protection** : MFA par clé matérielle ou application dédiée, exclu des politiques d’accès conditionnel pour ne pas se bloquer.
- **Alerte** : toute connexion à ce compte déclenche une alerte Azure Monitor dans le canal Slack sécurité, puis un compte rendu dans le registre des livrables.

## Accès GitHub

### Rôles de l’organisation

**État constaté le 17/12/2026** (page People et Teams de `moozo-org`) :

| Rôle | Personnes |
|---|---|
| Owner | Grégoire (`gregoirevaillant`), Mehdi (`mehdib-io`) |
| Member (équipe projet) | Paul (`PaulDecauchy`), Pierre-Alexis (`polatrk`), Kesavan (`K7epitech`), Serge (`serge129000`) |
| Member (encadrement) | Lucas Guiard (`Lucaslgd02`, référent), Adrien Le Corvec (`alecorvec`) et Antoine Zagnoni (`AntoineZag`), encadrants qui suivent le projet lors des follow-up |
| Security manager (**Proposition**) | Kesavan : lecture de tous les dépôts et des alertes Dependabot, secret scanning et code scanning |

- **Équipes GitHub** : une seule équipe existe, `Moozo-Read`, avec un seul membre (Grégoire). Les droits ne sont donc pas encore attribués par groupe. **Cible** : créer les équipes de la section [Groupes](#groupes) et retirer les droits individuels.
- **Encadrants** (**Proposition**) : équipe dédiée `encadrement` en lecture seule, plutôt que des droits de *Member* : ils suivent le projet sans avoir besoin d’écrire.
- **Visibilité** : les 7 dépôts de l’organisation sont **publics**. Aucun secret ni aucune vulnérabilité non corrigée ne doit y être publiée.
- **Protection des branches** (constatée) : `main` et `develop` sont protégées sur `backend`, `frontend-web`, `frontend-mobile` et `ai`, ainsi que `main` sur `moozo`. ⚠️ Les branches du dépôt **`infra` ne sont pas protégées**.
- **Règles cibles** (**Proposition**) : MFA obligatoire pour tous les membres (activée chez Serge, à vérifier pour les autres lors de la première revue) ; droit de base des membres = **Read**, l’écriture étant donnée par équipe selon le tableau ci-dessous ; protection des branches `main` et `develop` sur tous les dépôts, **en priorité `infra`** avant l’arrivée du Terraform (PR + 1 review + CI verte, pas de push direct).

### Accès par dépôt

Organisation GitHub : `moozo-org`.

| Dépôt | Contenu | Responsable (Maintain) | Écriture (Write) | Lecture (Read) |
|---|---|---|---|---|
| `moozo` | Documentation (cahier des charges, plan qualité, registre des livrables) et présentation publique | Grégoire | Toute l’équipe | Public |
| `backend` | API Go (Ogen) et contrat OpenAPI | Paul | Pierre-Alexis, Mehdi | Grégoire, Serge, Kesavan |
| `frontend-web` | Frontend web (React TS) | Grégoire | Paul | Mehdi, Pierre-Alexis, Serge, Kesavan |
| `frontend-mobile` | Application mobile (Flutter) | Serge | Grégoire | Paul, Mehdi, Pierre-Alexis, Kesavan |
| `ai` | Microservice IA de reconnaissance faciale (Python) | Pierre-Alexis | Paul | Grégoire, Mehdi, Serge, Kesavan |
| `infra` | Infrastructure as Code (Terraform) | Mehdi | — | Toute l’équipe (relecture des PR) |

## Accès Azure et infrastructure

### Accès des membres

**État actuel (confirmé par Mehdi le 17/12)** : le compte Azure a été créé et les régions configurées par Mehdi (compte rendu du 9 octobre 2026). **Mehdi est aujourd’hui le seul à avoir accès** à l’abonnement Azure et à MongoDB Atlas. Aucune ressource n’est encore déployée ; le Terraform doit être poussé sur `infra` le 18/12.

⚠️ Un seul administrateur, c’est un **point unique de défaillance** : si Mehdi perd son accès (MFA, compte bloqué), plus personne ne peut administrer. **Proposition** : ajouter Grégoire comme second Owner (groupe `admins`) et créer le compte d’urgence.

Le tableau ci-dessous est la cible que Terraform doit appliquer.

| Ressource | Environnement | Groupe | Rôle |
|---|---|---|---|
| Abonnement Azure | staging + prod | `admins` | Owner |
| Groupe de ressources | staging | `infra` | Contributor |
| Groupe de ressources | prod | `infra` | Reader (les changements passent par Terraform via la CI) |
| Groupe de ressources | staging | `dev-backend`, `dev-ia` | Reader |
| Log Analytics / Application Insights | staging + prod | `securite`, `infra` | Log Analytics Reader |
| Microsoft Defender for Cloud | staging + prod | `securite` | Security Reader |
| Key Vault | staging | `infra` | Key Vault Secrets Officer |
| Key Vault | prod | `infra` | Key Vault Secrets Officer, via une élévation temporaire (**Proposition**) |

### Identités machines

Identités utilisées par les services et par la CI/CD, sans secret statique lorsque c’est possible.

| Identité | Mécanisme d’authentification | Rôle et permissions | Périmètre |
|---|---|---|---|
| API Go | Identité managée (Managed Identity) | Key Vault Secrets User ; Storage Blob Data Contributor | Key Vault et compte de stockage de son environnement uniquement |
| Microservice IA | Identité managée (Managed Identity) | Storage Blob Data Reader (photos) | Conteneur photos de son environnement ; appelable uniquement par l’API (interne au VNet) |
| Analyse SonarQube (CI `backend`) | Token stocké dans les secrets GitHub (`SONAR_TOKEN`), constaté | Analyse du code uniquement | Dépôt `backend` |
| CI/CD (GitHub Actions) | **Proposition** (choix non tranché, demandé par Mehdi) : fédération OIDC (identité fédérée Entra ID). Aucun secret longue durée à stocker dans GitHub, donc rien à voler ni à renouveler ; le jeton n’est valable que quelques minutes et limité à une branche | Contributor sur le groupe de ressources de l’environnement ; AcrPush / push vers le registre d’images | Une identité par environnement : `develop` → staging, `main` → prod (avec validation manuelle) |

## Accès aux bases de données et services externes

**État actuel (confirmé le 17/12)** : MongoDB Atlas est accessible à Mehdi seul. **Stripe** n’est pas encore utilisé (aucun compte, aucun accès). **Brevo** : un compte personnel de Paul sert aux tests de l’envoi d’emails. **Proposition** : avant le MVP, créer un compte Brevo **au nom du projet**, administré par `admins`, et y générer une nouvelle clé API ; un compte personnel ne doit pas servir en staging ou en prod (accès perdu au départ de la personne, pas de contrôle de l’équipe).

Cible :

| Service | Environnement | Groupe | Rôle |
|---|---|---|---|
| MongoDB Atlas | staging | `dev-backend` | readWrite sur la base `moozo` |
| MongoDB Atlas | staging | `securite` | read |
| MongoDB Atlas | prod | API Go uniquement (via Private Endpoint) | readWrite sur la base `moozo` ; aucun accès humain permanent |
| MongoDB Atlas | organisation | `admins` | Organization / Project Owner |
| Stripe | test | `dev-backend` | Developer (clés de test uniquement) |
| Stripe | live | `admins` | Administrator ; clés live uniquement dans Key Vault |
| Brevo | staging + prod | `admins` | Administrateur du compte ; clé API dans Key Vault |
| Registrar du nom de domaine | — | `admins` | Propriétaire ; MFA + verrouillage du transfert de domaine |

## Accès aux outils collaboratifs

| Outil | Usage | Administrateur(s) | Droits de l’équipe | Règle de sécurité |
|---|---|---|---|---|
| GitHub | Code, documentation, PR, CI/CD | Grégoire, Mehdi | Member (voir Accès GitHub) | MFA obligatoire, protection des branches, secret scanning |
| ClickUp | Backlog, sprints, suivi du temps | Grégoire (seul admin, confirmé le 17/12) | Member ; Guest pour l’encadrement (aujourd’hui Lucas uniquement) | MFA, intégration GitHub limitée aux dépôts `moozo-org` |
| Figma | Maquettes et prototypes | Grégoire | Editor (front), Viewer (autres) | Pas de partage public des fichiers |
| Slack | Bot de notifications et alertes | Grégoire | Member ; canal `#alertes-securite` réservé à `securite` + `infra` (**Proposition**) | MFA, webhooks stockés dans Key Vault ou dans les secrets GitHub |
| Google Drive | Diagrammes draw.io | Grégoire | Éditeur sur le dossier projet | Partage restreint aux membres, pas de lien public |
| WhatsApp | Coordination rapide | Grégoire (admin du groupe) | Membres du groupe | **Aucun secret, mot de passe ou donnée personnelle d’utilisateur** dans le groupe |

## Secrets et données sensibles

Les secrets applicatifs sont stockés dans Azure Key Vault (voir [Choix technologiques](07_choix_technologiques.md)).

| Secret ou donnée | Stockage | Qui peut y accéder | Rotation |
|---|---|---|---|
| Clés Stripe | Azure Key Vault | API Go (identité managée) ; `infra` en écriture | Annuelle ou immédiate en cas de fuite |
| URI MongoDB | Azure Key Vault | API Go (identité managée) ; `infra` en écriture | À chaque départ d’un membre `admins` ou `infra` |
| Clé API Brevo | Azure Key Vault | API Go (identité managée) ; `infra` en écriture | Tous les 6 mois (**Proposition**) |
| Autres clés API | Azure Key Vault | Service qui l’utilise uniquement | Tous les 6 mois (**Proposition**) |
| Photos et données de reconnaissance faciale | Azure Blob Storage (chiffré au repos, région France) | API Go et microservice IA (identités managées) ; aucun accès humain direct en prod | Suppression à la fin de la durée de conservation (RGPD, données biométriques) |

## Rôles applicatifs (API Moozo)

Les rôles définis dans le backend (`moozo/user.go`) :

| Rôle | Obtention | Accès |
|---|---|---|
| `planner` (organisateur) | Inscription libre | Ses événements, ses invités, ses demandes de prestation |
| `provider` (prestataire) | Inscription libre | Son profil, ses prestations, les demandes reçues |
| `admin` | **Jamais par inscription** : créé par un administrateur (refusé par `/auth/register`) | Modération des prestataires, des prestations et des avis, avec journal d’audit |
| Invité | Pas de compte : accès par lien d’invitation | Informations de l’événement auquel il est invité |

Un changement de rôle doit supprimer les sessions ouvertes de l’utilisateur, car le rôle est copié dans la session au moment du login.

## Cycle de vie des accès

### Arrivée d’un nouveau membre

1. Un membre `admins` crée les accès le premier jour : organisation GitHub (MFA vérifiée avant l’ajout aux équipes), ClickUp, Slack, Figma (voir [Onboarding](06_onboarding.md)).
2. Le membre est ajouté au(x) groupe(s) de son périmètre, jamais directement à un dépôt ou à une ressource.
3. Les accès Azure et Atlas ne sont donnés que si le périmètre l’exige, avec le rôle le plus faible.
4. La personne du groupe `securite` vérifie que les droits correspondent à ce tableau et met la vue d’ensemble à jour par une PR.

### Départ d’un membre ou compromission

- **Délai** : accès retirés le jour du départ, **immédiatement** en cas de compromission.
- **Accès à retirer** : organisation GitHub, Azure / Entra ID, MongoDB Atlas, Stripe, Brevo, ClickUp, Slack, Figma, Google Drive et groupe WhatsApp.
- **Secrets à renouveler** : tous les secrets auxquels la personne avait accès (voir le tableau Secrets) ; révocation de ses tokens GitHub et de ses clés SSH ; invalidation des sessions applicatives si un compte de test ou un compte admin est concerné.
- **Compromission** : ouverture d’un incident, analyse des journaux (audit log GitHub, Azure Activity Log, Atlas), compte rendu dans le registre des livrables.

### Revue périodique des accès

- **Fréquence** : une fois par mois, et à chaque follow-up.
- **Responsable** : Kesavan (groupe `securite`), validation par Grégoire.
- **Contenu** : comparaison entre les droits réels (GitHub, Azure, Atlas, outils) et ce document ; vérification de la MFA ; comptes inutilisés ; rotation des secrets.
- **Consignation** : rapport dans `documents/deliverables_register/` (dossier `access_reviews/`, *à créer*), et mise à jour de ce document par une PR.
