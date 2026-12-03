# Messagerie

## Partie fonctionnelle

### Création d’une conversation

#### User story

En tant qu’organisateur, je veux créer une conversation avec un prestataire afin de pouvoir échanger avec lui.

#### Critères d’acceptation

- Présence d’un bouton « Contacter ».
- Une seule conversation possible par prestataire.
- Une conversation lie un organisateur et un prestataire ; elle peut être rattachée à un événement (tag), de façon optionnelle.
- Le tag peut être ajouté, modifié ou retiré après la création de la conversation.
- Si une conversation existe déjà, redirection vers celle-ci.
- La conversation apparaît immédiatement dans la liste des conversations.

### Visualisation des conversations

#### User story

En tant qu’utilisateur connecté, je veux voir mes conversations afin d’accéder rapidement à mes échanges.

#### Critères d’acceptation

- Affichage uniquement des conversations de l’utilisateur connecté.
- Les conversations sont triées par dernier message (plus récent en haut).
- Affichage du dernier message en aperçu.
- Affichage d’un indicateur de messages non lus.

### Envoi d’un message

#### User story

En tant que participant à une conversation, je veux envoyer un message afin de communiquer avec le prestataire.

#### Critères d’acceptation

- Présence d’un champ de saisie obligatoire.
- Bouton « Envoyer » actif uniquement si contenu présent.
- Le message apparaît immédiatement dans la conversation.
- Le message est envoyé en temps réel au destinataire.
- Le message a le statut « envoyé ».

### Notifications

#### User story

En tant qu’utilisateur connecté, je veux recevoir des notifications afin d’être informé des nouveaux messages.

#### Critères d’acceptation

- Présence d’une icône de notification.
- Affichage d’un compteur de notifications non lues.
- Affichage d’une bannière lors de la réception d’un message dans l’app.
- Notification push sur le téléphone lors de la réception d’un message
- Clic sur une notification redirige vers l’élément concerné.

## Partie technique

### Échange de message entre prestataire et organisateur

#### Création des conversations

##### Règles métier

- Une conversation peut exister uniquement entre un prestataire et un organisateur
- Une seule conversation par paire prestataire/organisateur
- La conversation peut être rattachée à un événement de l’organisateur (tag optionnel, `event_id`)

##### API

- `POST /conversations`
- Corps attendu : `{ "provider_id": "...", "event_id": "..." }` (`event_id` optionnel)

##### Validations

- Utilisateur authentifié avec le rôle `organizer`
- Le prestataire existe
- Si `event_id` est fourni : événement existant et appartenant à l’organisateur
- Pas de conversation déjà existante pour cette paire

##### Tests

- 401 si non connecté
- 403 si non organisateur ou événement d’un autre organisateur
- 404 si prestataire ou événement inexistant
- 409 si conversation déjà existante
- 201 + conversation créée
- Participants correctement assignés

#### Récupération des conversations

##### Règles métier

- Retourne uniquement les conversations de l’utilisateur connecté
- Peut être filtré sur les conversations rattachées à un événement

##### API

- `GET /conversations` — Query params : `?event_id=...`

##### Validations

- Utilisateur authentifié
- Si `event_id` est fourni : identifiant valide

##### Tests

- 401 si non connecté
- 400 si `event_id` invalide
- 200 + liste filtrée automatiquement

#### Rattacher une conversation à un événement

##### Règles métier

- Le tag lie la conversation à un événement ; l’omettre le retire
- Seuls les participants de la conversation peuvent modifier le tag

##### API

- `PUT /conversations/{conversation_id}`
- Corps attendu : `{ "event_id": "..." }` (omettre `event_id` retire le tag)

##### Validations

- Utilisateur authentifié
- Utilisateur participant à la conversation
- Si `event_id` est fourni : événement existant

##### Tests

- 401 si non connecté
- 403 si non participant
- 404 si conversation ou événement inexistant
- 200 + conversation avec son tag à jour

#### Envoi d’un message

##### Règles métier

- L’expéditeur doit participer à la conversation

##### API

- `POST /conversations/{conversation_id}/messages`
- Corps attendu : `{ "content": "..." }`
- `Envoi sur socket aussi`

##### Validations

- Content obligatoire
- Utilisateur participant

##### Tests

- 403 si non participant
- 401 si non connecté
- 404 si conversation non existante
- Message créé
- status = `sent`

#### Réception/Lecture d’un message

##### Règles métier

- Marque les messages comme `read` si destinataire

##### API

- `GET /conversations/{conversation_id}/messages`

##### Validations

- Utilisateur authentifié
- Utilisateur participant à la conversation

##### Tests

- 403 si non participant
- Message marqué comme `read`

#### Suivi des messages

##### Règles métier

- Seul le receiver peut marquer comme lu

##### API

- `PUT /conversations/{conversation_id}/messages`
- Corps attendu : `{ "message_ids": ["..."] }`

##### Validations

- Utilisateur authentifié
- Utilisateur participant à la conversation

##### Tests

- 403 si non participant
- Message marqué comme `read`

### Notification des messages

#### Notifications dans l’app

##### Règles métier

- Retourne uniquement les notifications de l’utilisateur connecté
- Types: `message`, `event`, `photo` (à changer)

##### API

- `GET /notifications`

##### Validations

- Utilisateur authentifié

##### Tests

- Infos de la notif

#### Notifications externes

##### API (webhook interne)

- `POST /internal/notifications/send`
- Corps attendu : `{ "user_id": "...", "type": "message|event|photo", "target_id": "..." }`
