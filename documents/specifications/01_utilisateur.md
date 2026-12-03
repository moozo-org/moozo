# Utilisateur

## Partie fonctionnelle

### Inscription d’un organisateur

#### User story

En tant qu’organisateur, je veux m’inscrire depuis la page d’inscription organisateur afin de créer un compte Moozo.

#### Critères d’acceptation

- Page d’inscription dédiée aux organisateurs
- Saisie du nom, prénom, email, mot de passe
- Acceptation des CGU et de la politique de confidentialité
- Validation du formulaire

### Inscription d’un prestataire

#### User story

En tant que prestataire, je veux m’inscrire depuis une page d’inscription dédiée afin de créer un compte prestataire et proposer mes services.

#### Critères d’acceptation

- Page d’inscription distincte de celle de l’organisateur, accessible depuis un lien dédié (ex. « Devenir prestataire »)
- Saisie du nom, prénom, email, mot de passe
- Envoi de justificatifs officiels (liste des documents à définir)
- Acceptation des CGU et de la politique de confidentialité
- Validation du formulaire
- Le compte prestataire doit être validé par un administrateur avant de pouvoir publier des prestations

### Vérification du compte

#### User story

En tant qu’utilisateur, je veux vérifier mon compte afin d’activer mon accès à la plateforme.

#### Critères d’acceptation

- Envoi d’un code de vérification à 6 chiffres par email après inscription
- Saisie du code par l’utilisateur pour activer le compte
- Possibilité de renvoyer un code si non reçu ou expiré

### Connexion

#### User story

En tant qu’utilisateur, je veux me connecter afin d’accéder à mon espace Moozo.

#### Critères d’acceptation

- Connexion avec l’email et mot de passe

### Mot de passe oublié

#### User story

En tant qu’utilisateur, je veux réinitialiser mon mot de passe afin de retrouver l’accès à mon compte.

#### Critères d’acceptation

- Saisie de l’email
- Envoi d’un code de réinitialisation à 6 chiffres par email
- Définition d’un nouveau mot de passe

### Consultation du profil

#### User story

En tant qu’utilisateur, je veux consulter mon profil afin de voir mes informations personnelles.

#### Critères d’acceptation

- Consultation des informations personnelles

### Modification du profil

#### User story

En tant qu’utilisateur, je veux modifier mon profil afin de mettre à jour mes informations personnelles.

#### Critères d’acceptation

- Modification des informations personnelles

### Déconnexion

#### User story

En tant qu’utilisateur, je veux me déconnecter afin de sécuriser mon compte.

#### Critères d’acceptation

- Déconnexion depuis le profil

### Suppression du compte

#### User story

En tant qu’utilisateur, je veux supprimer mon compte afin de retirer définitivement mon accès à la plateforme.

#### Critères d’acceptation

- Demande de suppression depuis le profil
- Confirmation avant suppression définitive

### Vérification de la personne lors de l’événement (invité)

#### User story

En tant qu’invité, je veux vérifier mon identité lors de l’événement afin de confirmer que je suis bien la bonne personne.

#### Critères d’acceptation

- Vérification par email pour confirmer l’identité de l’invité

## Partie technique

### Inscription d’un organisateur

Permettre à un nouvel organisateur de créer un compte sur la plateforme Moozo.

#### Règles métier

- Inscription depuis une page dédiée aux organisateurs
- Route unique pour les deux profils : le champ `role` vaut `organizer` ou `provider` (`admin` est refusé)
- L’email est obligatoire et sert d’identifiant
- Le mot de passe fait de 8 à 72 caractères (limite de bcrypt)
- Acceptation des CGU et de la politique de confidentialité obligatoire
- Un code de vérification à 6 chiffres est envoyé automatiquement par email (Brevo) après l’inscription

#### API

- `POST /auth/register`
- Corps attendu : `{ "role": "organizer|provider", "last_name": "...", "first_name": "...", "email": "...", "password": "...", "terms_accepted": true, "privacy_policy_accepted": true }`

#### Validations

- role = `organizer` ou `provider`
- nom et prénom obligatoires
- email obligatoire et valide
- mot de passe : 8 à 72 caractères
- CGU et politique de confidentialité acceptées
- email unique en base

#### Tests

- 400 si role absent ou invalide (dont `admin`)
- 400 si email absent ou invalide
- 400 si CGU non acceptées
- 400 si mot de passe trop court ou trop long
- 409 si email déjà existant
- 201 + envoi du code de vérification
- Compte créé avec statut `pending`
- Compte créé avec le rôle `organizer`

### Inscription d’un prestataire

Permettre à un nouveau prestataire de créer un compte depuis une page d’inscription dédiée.

#### Règles métier

- Inscription depuis une page distincte de celle de l’organisateur, avec la même route et `role` = `provider`
- Mêmes règles que l’inscription organisateur : email obligatoire, longueur du mot de passe, acceptation des CGU
- Des justificatifs officiels sont demandés (liste des documents à définir) : ils sont envoyés une fois le compte vérifié et connecté, avec une route dédiée
- Un code de vérification à 6 chiffres est envoyé automatiquement par email après l’inscription
- Le prestataire est créé au statut de modération `pending` : il ne peut pas publier de prestation tant qu’un administrateur ne l’a pas validé

#### API

- `POST /auth/register` avec `role` = `provider`
- `POST /providers/me/documents`
- Corps attendu pour les justificatifs : multipart, champ `documents` (un ou plusieurs fichiers)

#### Validations

- mêmes validations que l’inscription organisateur
- justificatifs : au moins un fichier (formats et taille à définir)
- Utilisateur authentifié avec le rôle `provider`

#### Tests

- 400 si email absent, CGU non acceptées ou mot de passe trop court ou trop long
- 409 si email déjà existant
- 201 + envoi du code de vérification
- Compte créé avec statut `pending` et le rôle `provider`
- Prestataire créé au statut de modération `pending`
- 400 si justificatifs absents
- 201 + justificatifs enregistrés
- 403 si le rôle n’est pas `provider`

### Vérification du compte

Activer le compte de l’utilisateur après vérification du code reçu par email.

#### Règles métier

- Le code à 6 chiffres expire après un délai défini (ex. 15 minutes)
- L’utilisateur peut renvoyer un nouveau code si l’ancien est expiré ou non reçu
- Le compte passe au statut `active` après validation

#### API

- `POST /auth/verify`
- Corps attendu : `{ "email": "...", "code": "123456" }`
- `POST /auth/resend-verification`
- Corps attendu : `{ "email": "..." }`

#### Validations

- email obligatoire
- code obligatoire (6 chiffres)
- code non expiré
- utilisateur en statut `pending`

#### Tests

- 400 si code invalide
- 400 si code expiré
- 200 + statut `active` après validation
- 204 + nouveau code envoyé sur `POST /auth/resend-verification`

### Connexion

Authentifier un utilisateur existant et créer une session.

#### Règles métier

- Connexion par email + mot de passe
- Un jeton de session est retourné ; il est envoyé ensuite dans l’en-tête `Authorization: Bearer <jeton>`
- Redirection selon le rôle de l’utilisateur (`organizer`, `provider`, `admin`)

#### API

- `POST /auth/login`
- Corps attendu : `{ "email": "...", "password": "..." }`

#### Validations

- email obligatoire
- mot de passe obligatoire
- compte en statut `active`

#### Tests

- 400 si champs manquants
- 401 si identifiants incorrects
- 403 si compte `pending` ou `banned`
- 200 + jeton de session retourné
- rôle correctement retourné pour redirection

### Mot de passe oublié

Permettre à un utilisateur de réinitialiser son mot de passe par email.

#### Règles métier

- Un code de réinitialisation à 6 chiffres est envoyé par email
- Le code expire après un délai (ex. 30 minutes)
- Le nouveau mot de passe respecte les mêmes règles de longueur (8 à 72 caractères)

#### API

- `POST /auth/forgot-password`
- Corps attendu : `{ "email": "..." }`
- `POST /auth/change-password`
- Corps attendu : `{ "email": "...", "code": "123456", "new_password": "..." }`

#### Validations

- email obligatoire
- code non expiré
- nouveau mot de passe : 8 à 72 caractères

#### Tests

- 404 si email inconnu
- 400 si code invalide ou expiré
- 400 si nouveau mot de passe invalide
- 204 + mot de passe mis à jour
- ancien code invalidé après utilisation

### Consultation du profil

Permettre à un utilisateur connecté de consulter ses informations personnelles.

#### Règles métier

- Seul l’utilisateur connecté peut consulter son propre profil

#### API

- `GET /users/me`

#### Validations

- Utilisateur authentifié

#### Tests

- 401 si non connecté
- 200 + données du profil retourné

### Modification du profil

Permettre à un utilisateur connecté de mettre à jour ses informations personnelles.

#### Règles métier

- Seul l’utilisateur connecté peut modifier son propre profil
- La modification du mot de passe est gérée séparément (cf. « Mot de passe oublié »)
- En cas de modification de l’email, une re-vérification peut être nécessaire

#### API

- `PUT /users/me`
- Corps attendu : `{ "last_name": "...", "first_name": "...", "email": "..." }`

#### Validations

- Utilisateur authentifié
- Email unique si modifié
- Format valide pour l’email

#### Tests

- 401 si non connecté
- 409 si nouvel email déjà pris
- 200 + profil mis à jour

### Déconnexion

Permettre à un utilisateur de se déconnecter et révoquer sa session.

#### Règles métier

- Le jeton de session est révoqué côté serveur

#### API

- `POST /auth/logout`

#### Validations

- Utilisateur authentifié

#### Tests

- 401 si non connecté
- 204 + jeton révoqué

### Suppression du compte

Permettre à un utilisateur de supprimer définitivement son compte après confirmation.

#### Règles métier

- Soft delete : le compte passe au statut `deleted`
- Les données associées sont anonymisées ou désactivées
- Une confirmation explicite est requise (`confirmed` à `true`, avec le mot de passe en option)
- L’utilisateur est déconnecté automatiquement après suppression

#### API

- `DELETE /users/me`
- Corps attendu : `{ "confirmed": true, "password": "..." }` (mot de passe optionnel)

#### Validations

- Utilisateur authentifié
- Confirmation obligatoire

#### Tests

- 401 si non connecté
- 400 si confirmation absente
- 204 + statut `deleted`
- jeton révoqué après suppression

### Vérification de la personne lors de l’événement (invité)

Confirmer l’identité d’un invité lors de l’événement via son email.

#### Règles métier

- Vérification par email enregistré dans la liste des invités
- L’invité doit avoir répondu positivement au RSVP

#### API

- `POST /events/{event_id}/guests/verify`
- Corps attendu : `{ "email": "..." }`

#### Validations

- Email obligatoire
- Invité lié à l’événement
- Statut RSVP = `accepted`

#### Tests

- 404 si invité non trouvé
- 403 si RSVP refusé ou en attente
- 200 + identité confirmée
