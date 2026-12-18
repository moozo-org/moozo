# Faisabilité légale du backend Moozo

Dec 18, 2026 · @paul

## Résumé

Le backend Moozo est légalement faisable : aucune dépendance ni fonctionnalité prévue n’est interdite par principe. La reconnaissance faciale sur les photos (filtre « tagged » de l’API) traite toutefois des données biométriques : elle ne doit pas être mise en service sans consentement explicite ni analyse d’impact. En revanche, Moozo est une **plateforme d’intermédiation avec paiement**, ce qui ajoute des obligations au-delà du seul RGPD.

Les cinq points à traiter avant une mise en production :

1. **Paiements** : Moozo ne doit jamais encaisser l’argent des organisateurs pour le reverser aux prestataires. Il faut passer par un prestataire agréé en mode marketplace (Stripe Connect), sinon c’est une activité de service de paiement réservée aux établissements agréés.
2. **Plateforme en ligne** : la modération des prestataires, services et avis entre dans le DSA, le règlement P2B et le Code de la consommation. Ces textes imposent des CGU claires, une motivation des refus et suspensions et une information sur les avis.
3. **Preuve du consentement** : l’API exige `terms_accepted` et `privacy_policy_accepted` à l’inscription, mais ni ces valeurs ni la version acceptée ne sont stockées. Moozo ne peut donc pas prouver l’acceptation.
4. **Données des invités et photos** : Moozo traite les données de personnes qui n’ont pas de compte. Le rôle de chacun (organisateur responsable de traitement, Moozo sous-traitant) et le droit à l’image doivent être réglés dans les CGU.
5. **Propriété du code** : le dépôt n’a ni licence ni accord entre contributeurs. Il faut décider qui détient les droits (étudiants, école, future société) avant toute exploitation.

## Périmètre analysé

L’analyse porte sur le dépôt `backend` (branche `MOOZO-auth-codes-rate-limits`) : le code en place et l’API décrite dans `internal/api/openapi/server.yaml`. Aujourd’hui, seule l’authentification est implémentée ; le reste est spécifié mais pas encore codé.

| Domaine | État | Données personnelles concernées |
| --- | --- | --- |
| Comptes et authentification | Implémenté | E-mail, mot de passe (haché bcrypt), rôle, statut, sessions, codes à 6 chiffres (hachés SHA-256), adresse IP (limitation de débit) |
| Profil | Spécifié | Nom, prénom, téléphone |
| Prestataires | Spécifié | Justificatifs officiels envoyés en fichiers, statut de modération, motif de refus, historique des actions admin |
| Événements et invités | Spécifié | Nom, e-mail, téléphone et réponse RSVP des invités, placement à table, programme, tâches |
| Photos | Spécifié | Photos envoyées par les invités et l’organisateur (images de personnes) |
| Paiements | Spécifié | Carte via jeton Stripe (marque, 4 derniers chiffres, expiration), montants, remboursements, litiges |
| Avis et signalements | Spécifié | Note, texte, auteur, signalements et leurs motifs |
| Messagerie et notifications | Spécifié | Contenu des messages entre organisateurs et prestataires |
| Sanctions | Spécifié | Bannissements, suspensions d’avis, motifs |

Les services tiers identifiés sont **MongoDB** (base de données), **Brevo** (e-mails transactionnels, SMS prévus) et **Stripe** (paiements). L’hébergeur de production n’est pas encore choisi dans le dépôt.

## Propriété intellectuelle

Les dépendances ne posent aucun problème : toutes sont sous licence permissive. Les vrais sujets sont la titularité du code, la marque et les contenus envoyés par les utilisateurs.

### Licences des dépendances

Licences relevées dans les fichiers `LICENSE` du cache de modules Go et de `node_modules`, le 18 décembre 2026.

| Dépendance | Usage | Licence | Obligation |
| --- | --- | --- | --- |
| ogen | Génération du serveur HTTP | Apache-2.0 | Conserver la licence et le fichier NOTICE s’il existe |
| mongo-driver v2 | Accès MongoDB | Apache-2.0 | Idem |
| OpenTelemetry | Traces | Apache-2.0 | Idem |
| zap, testify, jx, envconfig, regexp2, decimal, pkcs8 | Logs, tests, JSON, configuration | MIT | Conserver la mention de copyright |
| google/uuid, golang.org/x/\* | UUID, bcrypt, texte, réseau | BSD-3-Clause | Conserver la mention ; ne pas utiliser le nom Google pour promouvoir le produit |
| yaml v3 | Lecture YAML | MIT + Apache-2.0 | Conserver les mentions |
| @redocly/cli | Outil de build uniquement | MIT | Aucune, il n’est pas distribué |

Aucune licence copyleft (GPL, AGPL) n’apparaît. Ces obligations ne s’appliquent que si le binaire ou l’image Docker est distribué à des tiers ; un service hébergé n’en déclenche aucune. Une bonne pratique reste de générer un fichier `THIRD_PARTY_NOTICES` dans la CI, par exemple avec `go-licenses`.

**MongoDB** (le serveur) est sous SSPL. L’utiliser comme base de données de Moozo est libre ; seule la revente de MongoDB lui-même en tant que service impose de publier son code.

### Titularité du code Moozo

Le dépôt n’a pas de fichier `LICENSE`. Par défaut, chaque développeur est auteur de ce qu’il écrit (Code de la propriété intellectuelle, art. L111-1 et L113-2). Un logiciel écrit à plusieurs est une œuvre de collaboration : toute exploitation exige l’accord de tous les co-auteurs.

- **Projet étudiant** : les étudiants ne sont pas salariés, donc l’art. L113-9 (droits du logiciel dévolus à l’employeur) ne s’applique pas. Le règlement pédagogique de l’école ou une convention peut toutefois prévoir une cession ou une licence : il faut le relire.
- **Exploitation commerciale** : si une société est créée, chaque contributeur doit lui céder ses droits par un contrat écrit détaillant les droits cédés, l’étendue, la durée et le territoire (art. L131-3).
- **Dépôt privé** : en attendant, ajouter un fichier `LICENSE` « Tous droits réservés » clarifie que le code n’est pas libre de réutilisation.
- **Code généré par IA** : le code écrit avec un assistant reste exploitable, mais sa protection par le droit d’auteur suppose un apport créatif humain. Garder la revue humaine systématique, ce que fait déjà le flux de pull requests.

### Marque « Moozo »

Avant d’investir dans le nom, il faut vérifier sa disponibilité sur les bases [INPI](https://data.inpi.fr), EUIPO et WIPO, dans les classes 9 (logiciel), 35 (place de marché) et 41 (organisation d’événements). Un dépôt français coûte 190 € pour une classe, plus 40 € par classe supplémentaire (tarif INPI en ligne). Réserver aussi le nom de domaine.

### Contenus des utilisateurs

Photos d’événement, images de services, avis et messages restent la propriété de leurs auteurs. Les CGU doivent accorder à Moozo une licence limitée : héberger, afficher et redimensionner ces contenus pour faire fonctionner le service, pour la durée de leur présence sur la plateforme.

- **Droit à l’image** : une photo d’invité montre des personnes (Code civil, art. 9). Les CGU doivent rendre l’auteur de la photo responsable d’avoir l’accord des personnes photographiées. Il faut aussi une voie pour demander le retrait d’une photo ; l’API prévoit déjà une suppression (`DELETE /guest/events/{event_id}/photos/{photo_id}`).
- **Mineurs** : une photo d’enfant nécessite l’accord des titulaires de l’autorité parentale ; le préciser dans les CGU.
- **Images de services** : le prestataire garantit qu’il détient les droits sur les visuels qu’il publie.

## Réglementations applicables

Au-delà du RGPD, Moozo relève de six régimes, parce qu’il met en relation des organisateurs et des prestataires professionnels, encaisse des paiements et publie des avis. Aucun n’empêche le projet ; la plupart se traitent dans les CGU et dans quelques champs de l’API.

| Texte | Pourquoi Moozo est concerné | Ce qu’il impose au backend ou aux CGU | Priorité |
| --- | --- | --- | --- |
| Services de paiement (directive DSP2, Code monétaire et financier, art. L521-1 et suivants) | `POST /events/{event_id}/services/{service_id}/pay` débite l’organisateur au profit d’un prestataire | Ne jamais détenir les fonds : utiliser Stripe Connect (comptes connectés, Stripe agréé porte le régime). Vérification d’identité (KYC) des prestataires faite par Stripe. Paiement fort (3-D Secure) géré par Stripe | Bloquant |
| Règlement sur les services numériques (DSA, UE 2022/2065) | Moozo héberge des contenus de tiers : avis, photos, services, messages | Point de contact unique (obligatoire pour tout intermédiaire), mécanisme de signalement (déjà amorcé avec `reviews/{id}/reports`), exposer les motifs de chaque retrait ou sanction à l’utilisateur visé, voie de recours interne. Pour une place de marché : identifier les prestataires professionnels (traçabilité, art. 30). Les micro et petites entreprises sont exemptées d’une partie des obligations (moins de 50 personnes et 10 M€ : art. 15 §2, 19 et 29) et du rapport de transparence | Élevée |
| Règlement P2B (UE 2019/1150) | Les prestataires sont des professionnels utilisant la plateforme | CGU prestataires claires, préavis de 15 jours avant modification, motif écrit pour toute suspension (à l’avance pour une résiliation : 30 jours), critères de classement du catalogue publiés, système de réclamation | Élevée |
| Code de la consommation, art. L111-7 et L111-7-2, D111-16 et suivants | Plateforme en ligne qui classe des offres et publie des avis | Indiquer la qualité du prestataire (pro ou particulier) et les droits qui en découlent ; expliquer si et comment les avis sont vérifiés, leur ordre de tri, leur durée de conservation ; ne pas supprimer les avis négatifs sans motif | Élevée |
| DAC7 (directive UE 2021/514, CGI art. 1649 ter A) | Plateforme où des vendeurs fournissent des services rémunérés | Collecter l’identité fiscale des prestataires (nom, adresse, n° SIREN ou fiscal, IBAN) et déclarer chaque année leurs revenus à la DGFiP avant le 31 janvier. Seuil d’exclusion : moins de 30 ventes et moins de 2 000 € par an et par vendeur particulier | Moyenne |
| LCEN (loi 2004-575) | Service en ligne | Mentions légales : éditeur (dénomination, forme, capital, siège, e-mail, téléphone), hébergeur, et directeur de la publication pour un service de communication au public en ligne dans les applications ; conserver un an les données d’identification des créateurs de contenus (décret 2021-1362) | Moyenne |
| Accessibilité (directive 2019/882, en vigueur depuis le 28 juin 2025) | Services de commerce en ligne | Concerne surtout les fronts ; exemption des microentreprises non confirmée sur les sites officiels | Faible pour le backend |

Deux points méritent une attention particulière dans l’API :

- **Factures** : `users/me/payments/{payment_id}/invoice` laisse entendre que Moozo émet des factures. Il faut décider qui facture qui : le prestataire facture l’organisateur, et Moozo facture sa commission. Les factures se conservent 10 ans à compter de la clôture de l’exercice (Code de commerce, art. L123-22). Depuis le 1er septembre 2026, toute entreprise doit pouvoir recevoir des factures électroniques, et les grandes entreprises et ETI doivent les émettre via une plateforme agréée.
- **Sanctions admin** : `admin/users/{id}/ban`, `admin/providers/{id}/suspend` et `admin/reviews/{id}/hide` portent déjà un champ `reason`. Pour le DSA et le P2B, ce motif doit être communiqué à la personne concernée (e-mail ou notification), avec la possibilité de contester.

## RGPD

La base technique est déjà bonne : mots de passe en bcrypt, jetons et codes stockés seulement sous forme de haché, expiration automatique des sessions et des codes, pas d’énumération des comptes. Il reste à documenter les traitements, fixer les durées de conservation et ouvrir les droits des personnes.

### Rôles

- **Moozo responsable de traitement** pour les comptes, les prestataires, les paiements, les avis, la messagerie, la modération et la sécurité.
- **Moozo sous-traitant de l’organisateur** pour la liste d’invités, le plan de table, les RSVP et les photos : c’est l’organisateur qui décide qui inviter et pourquoi. Les CGU organisateurs doivent contenir les clauses de l’art. 28 RGPD (instructions, confidentialité, sous-traitants ultérieurs, suppression en fin de service). L’organisateur qui invite à titre privé (un mariage) bénéficie de l’exemption domestique ; Moozo reste alors responsable pour ses propres usages.
- Les invités n’ont pas de compte et n’ont pas accepté les CGU : le premier e-mail d’invitation doit renvoyer vers la politique de confidentialité (information art. 14).

### Registre des traitements

| Traitement | Personnes | Données | Base légale (art. 6) | Durée de conservation proposée |
| --- | --- | --- | --- | --- |
| Gestion des comptes | Organisateurs, prestataires, admins | E-mail, nom, prénom, téléphone, mot de passe haché, rôle | Contrat (CGU) | Durée du compte, puis suppression 30 jours après la clôture ; comptes inactifs supprimés après 3 ans, avec un e-mail de prévenance |
| Inscription non confirmée | Personnes inscrites | E-mail, mot de passe haché | Mesures précontractuelles | 7 jours sans vérification, puis suppression |
| Authentification et sessions | Utilisateurs | Haché du jeton, rôle, dates | Contrat | 7 jours (déjà en place par index TTL) |
| Codes de vérification et de réinitialisation | Utilisateurs | Haché du code, tentatives | Contrat | 15 et 30 minutes (déjà en place) |
| Limitation de débit | Tout client de l’API | Adresse IP (IPv6 tronquée en /64) dans la clé du compteur | Intérêt légitime : sécurité | Durée de la fenêtre, au plus 1 heure (déjà en place) |
| Journaux techniques | Utilisateurs | Opération, statut, durée, identifiants de trace | Intérêt légitime : sécurité | 6 mois à 1 an (recommandation CNIL) |
| Validation des prestataires | Prestataires | Justificatifs officiels, motifs de refus, historique | Contrat et obligation légale (DSA, DAC7) | Durée du compte + 5 ans pour l’historique ; supprimer les pièces d’identité dès la vérification faite |
| Invités et RSVP | Invités | Nom, e-mail, téléphone, réponse, table | Pour le compte de l’organisateur | Jusqu’à 3 mois après l’événement, puis suppression |
| Photos d’événement | Invités, personnes photographiées | Photo, auteur, date | Pour le compte de l’organisateur | Jusqu’à 12 mois après l’événement, ou durée choisie par l’organisateur |
| Paiements et factures | Organisateurs, prestataires | Montant, carte (via Stripe : marque, 4 derniers chiffres), factures | Contrat, obligation légale | Factures et pièces comptables : 10 ans après la clôture de l’exercice. Moozo ne stocke jamais le numéro complet de carte |
| Avis et signalements | Auteurs d’avis, prestataires | Note, texte, auteur, motifs | Intérêt légitime : information des clients | Tant que le service est en ligne, au plus 5 ans |
| Messagerie | Organisateurs, prestataires | Contenu des messages | Contrat | Durée de la relation + 1 an |
| Modération et sanctions | Utilisateurs sanctionnés | Type, motif, durée | Intérêt légitime, obligation légale (DSA) | 5 ans maximum (prescription civile) |
| Prévention d’usurpation d’inscription | Titulaires d’un compte actif | E-mail, compteur | Intérêt légitime : sécurité | 1 minute (déjà en place) |

La CNIL ne fixe pas de durée générale : chaque durée doit être justifiée par sa finalité et documentée. Seules les factures (10 ans, Code de commerce) et les journaux (6 mois à 1 an, recommandation CNIL de 2021) reposent sur un texte ; les autres durées, dont les 3 ans d’inactivité, sont des propositions ; elles restent un choix de l’équipe à valider.

### Données sensibles

Le filtre « tagged » des photos repose sur la reconnaissance faciale : il suppose un traitement de données biométriques, sensibles au sens de l’art. 9. Il exige le consentement explicite des personnes reconnues, une alternative sans biométrie et la suppression des gabarits faciaux dès qu’ils ne servent plus. Aucun autre champ ne demande de donnée sensible, mais les champs libres (`rsvp_mail_body`, tâches, messages, programme) et les photos peuvent en révéler : régime alimentaire lié à la santé ou à la religion, cérémonie religieuse. Ne jamais ajouter de champ « allergies » ou « régime » sans consentement explicite des invités, et interdire dans les CGU la saisie de données sensibles dans les champs libres.

### Droits des personnes

| Droit | Prévu dans l’API | À faire |
| --- | --- | --- |
| Accès, portabilité (art. 15, 20) | Non | Ajouter un export JSON des données du compte, par exemple `GET /users/me/export` |
| Rectification (art. 16) | Oui : `PATCH /users/me`, `users/me/email` | Rien |
| Effacement (art. 17) | Partiel : `users/me/delete` fait une suppression logique | Purger ou anonymiser réellement après 30 jours, sauf factures et données sous obligation légale ; anonymiser l’auteur des avis plutôt que les supprimer |
| Opposition (art. 21) | Non | Formulaire ou adresse de contact ; désinscription des e-mails non transactionnels |
| Invités | Non | Lien de retrait dans chaque e-mail d’invitation ; réponse sous 1 mois via l’organisateur ou Moozo |

### Sécurité (art. 32)

- Déjà en place : bcrypt, jetons de 256 bits, hachés SHA-256 en base, révocation des sessions après changement de mot de passe, limitation de débit, réponses identiques pour un compte existant ou non.
- À prévoir : authentification MongoDB et chiffrement au repos en production (le `MONGODB_URI` par défaut est sans authentification), HTTPS obligatoire, sauvegardes chiffrées, stockage des justificatifs et photos dans un espace privé servi par URL signée et expirante (les schémas `Document.url` et `Photo.url` ne doivent pas être des liens publics permanents), journalisation des accès admin aux justificatifs.
- Violation de données : notification à la CNIL dans les meilleurs délais, si possible sous 72 heures, dès qu’elle présente un risque pour les personnes (art. 33), en justifiant tout retard ; tenir un registre des incidents.

### Sous-traitants et transferts hors UE

| Sous-traitant | Rôle | Localisation | Encadrement |
| --- | --- | --- | --- |
| Brevo | E-mails et SMS transactionnels | France (UE) | DPA Brevo à accepter |
| Stripe | Paiements, KYC des prestataires | Irlande, avec transferts aux États-Unis | DPA Stripe ; Data Privacy Framework et clauses contractuelles types |
| Hébergeur et MongoDB | Serveurs, base de données | À choisir | Privilégier un hébergement dans l’UE (OVHcloud, Scaleway, ou MongoDB Atlas région UE) |

### AIPD

Une analyse d’impact (art. 35) est obligatoire quand le traitement remplit au moins deux des neuf critères du G29 retenus par la CNIL. Les personnes vulnérables, dont les enfants, en forment un : les photos d’invités mineurs en remplissent un. La reconnaissance faciale en ajoute un second, les données sensibles. L’AIPD est donc à considérer comme obligatoire, et à réaliser avant la mise en service du filtre « tagged ».

## Mentions RGPD prêtes à intégrer

Les textes ci-dessous sont des modèles à compléter : les crochets `[...]` désignent les informations que l’équipe doit fournir. Ils couvrent les quatre points de contact où la loi impose une information.

### Formulaire d’inscription (organisateur et prestataire)

Sous le bouton d’inscription, en clair et sans case précochée :

> Les informations saisies sont traitées par \[raison sociale\], éditeur de Moozo, pour créer et gérer votre compte, sur la base de l’exécution des conditions d’utilisation. Les champs marqués d’un astérisque sont obligatoires. Vos données sont conservées pendant la durée de votre compte, puis supprimées 30 jours après sa clôture, sauf obligation légale. Vous pouvez accéder à vos données, les rectifier, les effacer, les exporter ou vous opposer à leur traitement en écrivant à \[adresse de contact\]. Vous pouvez aussi saisir la CNIL. En savoir plus : \[lien vers la politique de confidentialité\].

Deux cases distinctes, non précochées : « J’accepte les \[conditions d’utilisation\] » et « J’ai lu la \[politique de confidentialité\] ».

### Premier e-mail à un invité

En pied de chaque invitation et rappel RSVP :

> Vous recevez ce message car \[nom de l’organisateur\] vous a invité à son événement via Moozo. Votre nom, votre adresse e-mail et, le cas échéant, votre numéro de téléphone ont été fournis par l’organisateur et ne servent qu’à gérer votre invitation. Ils sont supprimés 3 mois après l’événement. Pour exercer vos droits ou ne plus recevoir de messages pour cet événement : \[lien de retrait\] ou \[adresse de contact\]. En savoir plus : \[lien vers la politique de confidentialité\].

### Envoi d’une photo par un invité

> En publiant cette photo, vous confirmez que les personnes qui y figurent sont d’accord pour qu’elle soit partagée avec les invités de l’événement, et pour un mineur, ses parents. Elle sera visible par l’organisateur et les invités jusqu’au \[date ou durée\]. Toute personne qui y figure peut en demander le retrait : \[lien\].

### Dépôt des justificatifs prestataire

> Ces documents servent uniquement à vérifier que vous exercez une activité professionnelle, conformément à nos obligations légales (règlement européen sur les services numériques). Ils ne sont consultés que par l’équipe de modération de Moozo et supprimés \[dès la vérification / X mois après la fermeture de votre compte\].

### Plan de la politique de confidentialité

La politique complète, accessible depuis toutes les applications et chaque e-mail, reprend ces rubriques :

1. Identité et coordonnées du responsable de traitement : \[raison sociale, adresse, SIREN, e-mail de contact\].
2. Délégué à la protection des données : obligatoire seulement dans les trois cas de l’art. 37 RGPD (autorité publique, suivi régulier et systématique à grande échelle, données sensibles à grande échelle), quelle que soit la taille de l’entreprise ; avec la reconnaissance faciale, l’avocate consultée le 4 décembre 2026 considère le DPO comme obligatoire (le critère de grande échelle reste à lui faire confirmer). Indiquer ses coordonnées.
3. Traitements, finalités, bases légales et durées : reprendre le registre ci-dessus, en langage simple.
4. Données des invités : rôle de l’organisateur, rôle de Moozo, comment demander une suppression.
5. Destinataires : équipe Moozo habilitée, autres utilisateurs (profil prestataire public, avis), sous-traitants (Brevo, Stripe, hébergeur), administrations sur réquisition, DGFiP (DAC7).
6. Transferts hors UE : Stripe aux États-Unis, garanties (Data Privacy Framework, clauses contractuelles types).
7. Droits : accès, rectification, effacement, limitation, portabilité, opposition, directives post mortem (loi Informatique et Libertés, art. 85), réclamation à la CNIL ; délai de réponse d’un mois.
8. Sécurité : mesures principales, sans détail exploitable.
9. Cookies et traceurs : l’API utilise un jeton dans l’en-tête `Authorization`, strictement nécessaire : la CNIL exempte de consentement les traceurs destinés à l’authentification. Toute mesure d’audience ou publicité ajoutée dans les fronts exigera un bandeau.
10. Mineurs : le service s’adresse aux adultes ; inscription réservée aux plus de 18 ans (paiement et contrat).
11. Date de mise à jour et historique des versions.

## Plan d’action

Les tâches sont classées de la plus urgente à la moins urgente. Les quatre premières touchent le code déjà écrit.

### Écarts relevés dans le code actuel

- [ ] **Stocker la preuve du consentement.** `RegisterRequest` exige `terms_accepted` et `privacy_policy_accepted`, mais `command.RegisterUser` ne garde que l’e-mail, le mot de passe et le rôle, et `users.json` n’a aucun champ pour eux. Ajouter `terms_accepted_at`, `terms_version`, `privacy_policy_version` au document utilisateur, et refuser l’inscription si l’une des cases vaut `false`.
- [ ] **Stocker nom, prénom et téléphone, ou ne plus les demander.** Le schéma d’inscription les exige mais ils ne sont pas enregistrés. Une donnée collectée sans être utilisée contredit le principe de minimisation (art. 5).
- [ ] **Purger les comptes jamais vérifiés.** Un compte `pending` reste indéfiniment. Ajouter une suppression après 7 jours, par exemple un index TTL partiel sur `created_at` filtré sur `status: pending`.
- [ ] **Sécuriser MongoDB en production.** Le `MONGODB_URI` par défaut est sans authentification ; exiger des identifiants et TLS quand `PRODUCTION=true`, comme c’est déjà fait pour `BREVO_API_KEY`.
- [ ] **Interdire le mailer de journalisation en production.** `internal/mail/log.go` écrit l’e-mail et le code en clair dans les logs ; c’est déjà refusé en production, garder un test qui le vérifie.

### Avant l’ouverture au public

- [ ] Brancher les paiements sur Stripe Connect, sans jamais faire transiter les fonds par un compte Moozo.
- [ ] Rédiger les CGU organisateurs (avec clauses de sous-traitance art. 28), les CGU prestataires (P2B), la politique de confidentialité et les mentions légales.
- [ ] Implémenter l’export des données du compte et transformer la suppression logique en purge ou anonymisation après 30 jours.
- [ ] Notifier le motif de chaque sanction, refus ou masquage d’avis à la personne concernée, avec un moyen de contester.
- [ ] Servir justificatifs et photos par URL signée et expirante, depuis un stockage privé dans l’UE.
- [ ] Supprimer automatiquement invités et photos après l’événement, selon les durées retenues.
- [ ] Accepter les DPA de Brevo, de Stripe et de l’hébergeur ; tenir le registre des traitements.

### Avant une exploitation commerciale

- [ ] Signer un accord de cession des droits sur le code entre les contributeurs et la structure qui exploitera Moozo ; vérifier le règlement de l’école.
- [ ] Ajouter un fichier `LICENSE` et générer les mentions des dépendances dans la CI.
- [ ] Vérifier puis déposer la marque « Moozo ».
- [ ] Prévoir la collecte des données fiscales des prestataires et la déclaration DAC7 annuelle.
- [ ] Décider du schéma de facturation (qui facture qui) et de la conservation des factures pendant 10 ans.

## Vérification des sources

Sur 24 points contrôlés le 18 décembre 2026 sur les sites officiels, 8 sont confirmés, 7 ont été corrigés ou précisés dans le document et 9 restent non vérifiés. Légifrance, economie.gouv.fr (DGCCRF) et EUR-Lex refusent les lectures automatisées : les points qui n’ont pas d’autre source officielle sont à contrôler à la main.

| Point | Statut | Ce que dit la source | Source |
| --- | --- | --- | --- |
| Conservation des factures | Corrigé | 10 ans à compter de la clôture de l’exercice | [service-public F10029](https://entreprendre.service-public.gouv.fr/vosdroits/F10029) |
| Facturation électronique | Corrigé | Depuis le 1er septembre 2026 : réception pour toutes les entreprises, émission pour les grandes entreprises et ETI. Date pour les PME non trouvée | [impots.gouv.fr](https://www.impots.gouv.fr/actualite/facturation-electronique) |
| DSA : obligations et exemptions | Corrigé | Point de contact pour tout intermédiaire ; signalement (art. 16), motivation (art. 17), réclamations (art. 20), traçabilité (art. 30) ; exemption partielle sous 50 personnes et 10 M€ | [Arcom](https://www.arcom.fr/espace-professionnel/reglement-sur-les-services-numeriques-ou-dsa-obligations-et-services-concernes) |
| Mentions légales (LCEN) | Corrigé | Éditeur et hébergeur toujours ; directeur de la publication pour un service de communication au public en ligne | [service-public F37351](https://entreprendre.service-public.gouv.fr/vosdroits/F37351) |
| Accessibilité : 28 juin 2025 | Corrigé | Date confirmée ; exemption des microentreprises non trouvée | [service-public F37351](https://entreprendre.service-public.gouv.fr/vosdroits/F37351) |
| Tarif de la marque | Confirmé | 190 € pour une classe, 40 € par classe supplémentaire | [INPI](https://www.inpi.fr/realiser-demarches/propriete-intellectuelle/deposant-et-cout-dune-marque) |
| Durées de conservation | Corrigé | Pas de durée générale : fixée par finalité et documentée. Aucune règle de 3 ans pour les comptes inactifs | [CNIL](https://www.cnil.fr/fr/passer-laction/les-durees-de-conservation-des-donnees) |
| Journaux : 6 mois à 1 an | Confirmé | « une durée comprise entre six mois et un an » ; jusqu’à 3 ans pour le contrôle interne | [CNIL](https://www.cnil.fr/fr/la-cnil-publie-une-recommandation-relative-aux-mesures-de-journalisation) |
| Violation de données | Corrigé | Dans les meilleurs délais, notification initiale sous 72 heures si possible, si risque pour les personnes | [CNIL](https://www.cnil.fr/fr/notifier-une-violation-de-donnees-personnelles) |
| AIPD | Confirmé | Obligatoire si 2 des 9 critères ; les enfants sont un critère | [CNIL](https://www.cnil.fr/fr/ce-quil-faut-savoir-sur-lanalyse-dimpact-relative-la-protection-des-donnees-aipd) |
| DPO | Confirmé | Dépend de la nature du traitement (art. 37), pas de la taille | [CNIL](https://www.cnil.fr/fr/passer-laction/le-delegue-la-protection-des-donnees-dpo) |
| Directives post mortem (art. 85) | Confirmé | Droit confirmé | [CNIL](https://www.cnil.fr/fr/le-cadre-national/la-loi-informatique-et-libertes) |
| Majorité numérique à 15 ans (art. 45) | Confirmé | Accord du parent et de l’enfant sous 15 ans | [CNIL](https://www.cnil.fr/fr/recommandation-4-rechercher-le-consentement-dun-parent-pour-les-mineurs-de-moins-de-15-ans) |
| Exemption des traceurs d’authentification | Confirmé | « les traceurs destinés à l’authentification auprès d’un service » sont exemptés | [CNIL](https://www.cnil.fr/fr/cookies-et-autres-traceurs/regles/cookies/lignes-directrices-modificatives-et-recommandation) |
| Guide RGPD du développeur | Confirmé | Page en ligne | [CNIL](https://www.cnil.fr/fr/guide-rgpd-du-developpeur) |
| Encaissement pour compte de tiers (CMF L521-1 et suivants) | Non vérifié | Aucune page ACPR lisible sur les places de marché | — |
| Règlement P2B (préavis de 15 et 30 jours) | Non vérifié | Aucune page officielle française trouvée | — |
| Avis en ligne et plateformes (Code de la consommation, L111-7, L111-7-2) | Non vérifié | DGCCRF et Légifrance inaccessibles | — |
| DAC7 (seuils, date, données) | Non vérifié | Aucune page impots.gouv.fr trouvée | — |
| Code de la propriété intellectuelle (L111-1, L113-2, L113-9, L131-3) | Non vérifié | Légifrance inaccessible | — |
| Code civil, art. 9 | Non vérifié | Légifrance inaccessible | — |
| Décret 2021-1362 (conservation 1 an) | Non vérifié | Non trouvé | — |
| Exemption des microentreprises (accessibilité) | Non vérifié | Non trouvée | — |
| Comptes inactifs supprimés après 3 ans | Non vérifié | Choix de l’équipe, sans source officielle | — |

## Limites de cette analyse

Ce document est une analyse technique et réglementaire du dépôt, pas un avis juridique. Il ne remplace pas la relecture des CGU et de la politique de confidentialité par un avocat ou un juriste avant la mise en ligne.

- Les points ont été vérifiés le 18 décembre 2026 sur les sites officiels accessibles (voir Vérification des sources). Les points non vérifiés sont à contrôler sur [Légifrance](https://www.legifrance.gouv.fr), [EUR-Lex](https://eur-lex.europa.eu) et le site de la DGCCRF.
- Les licences des dépendances, elles, ont été lues dans leurs fichiers `LICENSE`.
- L’analyse ne couvre que le backend : les applications mobiles ou web (cookies, accessibilité, mentions affichées) sont à examiner séparément.
- Elle part du principe que Moozo est édité depuis la France et vise des utilisateurs dans l’UE.

Ressources utiles : le [guide RGPD du développeur de la CNIL](https://www.cnil.fr/fr/guide-rgpd-du-developpeur) et ses référentiels de durées de conservation.
