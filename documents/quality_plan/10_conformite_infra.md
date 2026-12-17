# Conformité légale de l’infrastructure

Section « Infra » du T-LAW : textes applicables à l’hébergement de Moozo, risques juridiques côté infrastructure, données biométriques, sauvegardes et conservation, et ce qu’il reste à mettre en place par version.

Statut : proposition de l’équipe infra (Mehdi). Les points marqués **[à confirmer]** sont à valider avec le DPO et l’avocate.

Versions : **V1** = infrastructure de développement déployée le 27/11/2026, **V2** = production du 07/02/2027 (fin du Sprint 2), **V2.5** = fin du Sprint 3 (date à fixer), dernière version du projet, **VFinale** = architecture cible pour une mise en production réelle avec des utilisateurs, hors périmètre du projet.

## Où sont hébergées les données

| Service | Données | Localisation | Société |
|---|---|---|---|
| Azure (Container Apps, Blob, Key Vault, Log Analytics, ACR) | API, photos, plans de salle, secrets, journaux | Belgium Central (Belgique, UE) | Microsoft (États-Unis), entité contractante en Irlande |
| MongoDB Atlas (M0, hébergé sur Azure) | Comptes, événements, invités, sessions | Europe West (Pays-Bas, UE) | MongoDB Inc. (États-Unis) |
| Brevo | Adresse email, contenu des emails transactionnels | UE | Brevo (France) |
| Stripe (pas encore intégré) | Paiements | UE et États-Unis | Stripe (États-Unis), entité contractante en Irlande |

Toutes les données au repos sont dans l’Union européenne. Microsoft, MongoDB et Stripe restent des sociétés américaines.

## 1. Textes applicables à l’infrastructure

| Texte | Ce qu’il impose à l’infra | Statut |
|---|---|---|
| RGPD, art. 5 | Minimisation, limitation de la conservation, intégrité et confidentialité | Durées proposées dans la note données ; à appliquer techniquement (purges) |
| RGPD, art. 9 | La reconnaissance faciale traite des données biométriques, interdites sauf consentement explicite | Démo seulement en V2 ; consentement explicite et AIPD en V2.5 |
| RGPD, art. 17 | Droit à l’effacement, y compris dans les copies (sauvegardes, journaux) | Procédure à écrire et tester |
| RGPD, art. 28 | Contrat de sous-traitance (DPA) avec chaque hébergeur | DPA standard de Microsoft, MongoDB, Brevo et Stripe ; à recenser **[à confirmer]** |
| RGPD, art. 32 | Sécurité adaptée au risque : chiffrement, contrôle d’accès, restauration testée | Chiffrement en transit et au repos en place ; restauration pas encore testée |
| RGPD, art. 33 | Notification d’une violation à la CNIL sous 72 h | Journaux et alertes nécessaires pour détecter une violation |
| RGPD, art. 35 | Analyse d’impact (AIPD) obligatoire pour la biométrie | À rédiger avant activation (Kesavan, avec les flux fournis par l’infra et l’IA) |
| RGPD, art. 44 et suivants | Transferts hors UE encadrés | Pas de stockage hors UE ; accès possible depuis les États-Unis (voir Cloud Act) |
| Loi Informatique et Libertés (n° 78-17) et CNIL | Autorité de contrôle compétente : la CNIL (équipe et utilisateurs en France), même si les serveurs sont en Belgique | Suivre les recommandations CNIL (durées, AIPD, biométrie) |
| AI Act (règlement UE 2024/1689) | Les systèmes d’identification biométrique sont classés « à haut risque » ; obligations de documentation, de journalisation et de contrôle humain | Classement exact de Moozo et calendrier d’application **[à confirmer]** avec l’avocate |
| Cloud Act (États-Unis) | Les autorités américaines peuvent demander des données à Microsoft ou MongoDB, même hébergées dans l’UE | Risque résiduel ; atténué par le Data Privacy Framework UE–États-Unis et le chiffrement **[à confirmer]** |
| DSA et LCEN | Moozo héberge des contenus d’utilisateurs (photos, avis) : signalement et retrait, conservation de données d’identification des auteurs | Durée de conservation des avis et des données d’identification **[à confirmer]** avec l’avocate |
| Code de commerce (art. L123-22) | Pièces comptables conservées 10 ans | Factures conservées par Stripe ; rien à archiver côté Moozo **[à confirmer]** |

## 2. Risques juridiques de l’infrastructure

Même méthode que le registre des risques (`deliverables_register/risk_management/`) : probabilité et impact de 1 à 5, score = probabilité × impact. Identifiants à reporter dans `06_juridique.md` après validation.

| ID | Titre | Description | Probabilité | Impact | Score | Plan d’action |
|---|---|---|:-:|:-:|:-:|---|
| RJ-I1 | **Biométrie sans base légale** | La reconnaissance faciale est activée pour de vrais invités sans consentement explicite ni AIPD. | 2 | 5 | **10** | Démo sur nos propres visages en V2 ; consentement séparé et AIPD validée en V2.5, avant toute activation. |
| RJ-I2 | **Conservation au-delà des durées annoncées** | Photos, empreintes faciales ou comptes gardés sans limite faute de purge automatique, y compris dans les sauvegardes et le stockage « soft delete ». | 4 | 4 | **16** | Règles de cycle de vie Blob, index TTL dans MongoDB, purge à la fin de l’événement, durées des sauvegardes alignées. |
| RJ-I3 | **Perte de données sans sauvegarde** | Atlas M0 n’a pas de sauvegarde automatique : une suppression ou une corruption est définitive (manquement à l’art. 32). | 3 | 4 | **12** | Passer sur une offre avec sauvegardes (Flex ou M10) avant la V2, tester une restauration. |
| RJ-I4 | **Accès par une autorité étrangère** | Microsoft et MongoDB sont soumis au Cloud Act malgré un hébergement dans l’UE. | 1 | 4 | **4** | Hébergement UE, chiffrement, clé gérée par le client pour la biométrie en VFinale, mention dans la politique de confidentialité. |
| RJ-I5 | **Contrats de sous-traitance non recensés** | Pas de liste des DPA signés ou acceptés avec les hébergeurs. | 3 | 3 | **9** | Recenser les DPA (Microsoft, MongoDB, Brevo, Stripe) et les citer dans le registre des traitements. |
| RJ-I6 | **Violation de données non détectée** | Base ouverte à toutes les IP, pas d’alerte : une fuite pourrait passer inaperçue et la notification sous 72 h serait impossible. | 2 | 4 | **8** | Alertes et règles de détection (V2, VFinale), restriction de l’accès Atlas, revue des accès. |
| RJ-I7 | **Effacement incomplet** | Une demande d’effacement supprime le compte mais laisse des photos, des journaux ou des copies. | 3 | 3 | **9** | Procédure d’effacement couvrant base, Blob, journaux et sauvegardes, testée en VFinale. |

## 3. Données biométriques dans l’infrastructure

**En V1, aucune donnée biométrique ne passe par l’infrastructure** : le microservice IA n’est pas déployé.

Flux prévu à partir de la V2 :

1. L’invité envoie un selfie depuis le front, en HTTPS, à l’API.
2. L’API transmet le selfie au microservice IA (Container Apps, ingress interne, jamais exposé sur Internet).
3. L’IA calcule l’empreinte faciale (vecteur) et le selfie est supprimé aussitôt.
4. L’empreinte est comparée aux visages détectés dans les photos de l’événement, stockées dans le Blob `stmoozodata`.
5. L’empreinte est supprimée à la fin de l’événement (30 jours au plus).

| Mesure | Traduction dans l’infra | Version |
|---|---|---|
| Consentement explicite et séparé | Distinct des CGU, révocable, horodaté en base | V2.5 (démo seulement avant) |
| Minimisation | Ne garder que les vecteurs, jamais le selfie | V2 |
| Chiffrement en transit | HTTPS / TLS 1.2 sur tous les flux, IA en ingress interne | V1 (en place), V2 pour l’IA |
| Chiffrement au repos | Chiffrement Azure et Atlas par défaut ; clé gérée par le client dans Key Vault pour les vecteurs (Blob) | V2 / V2.5 |
| Durée limitée | Purge automatique à la fin de l’événement | V2.5 |
| Traçabilité | Journalisation de tout accès aux données biométriques | V2.5 |
| Effacement | Procédure testée, pas seulement décrite | V2.5 |
| AIPD | Rédigée et validée avant activation | V2.5 |

Décision à prendre avec Pierre-Alexis : où stocker les vecteurs. Le chiffrement par clé client sur Atlas demande un cluster M10 ou plus ; l’alternative est un conteneur Blob chiffré par notre propre clé.

## 4. Sauvegardes et conservation

| Élément | En place (V1) | Point d’attention |
|---|---|---|
| Base Atlas M0 | **Aucune sauvegarde automatique** (non proposée sur M0) | Perte définitive en cas d’erreur ; à corriger avant la V2 |
| Blob `stmoozodata` (photos, plans) | Suppression réversible (soft delete) 7 jours, passage en tier Cool à 30 jours | Une donnée effacée reste récupérable 7 jours : à mentionner dans la politique de confidentialité |
| Log Analytics | Rétention 30 jours | Les journaux ne doivent pas contenir de données personnelles inutiles (adresses email, codes) |
| Key Vault | Suppression réversible 7 jours | Ne contient que des secrets techniques |
| État Terraform | Versionné dans un Blob dédié | Ne contient pas de données utilisateurs, mais des noms de ressources et identifiants |

Durées de conservation proposées (à valider en équipe et avec le DPO) : selfie supprimé après calcul de l’empreinte ; empreinte faciale à la fin de l’événement, 30 jours au plus ; photos et invités 6 mois après l’événement ; formulaire de contact 3 mois ; compte inactif 3 ans ; sessions 7 jours ; journaux 30 jours.

## 5. Ce qu’il faut mettre en place

### V2 (07/02/2027, fin du Sprint 2)

- Base avec sauvegardes automatiques (Atlas Flex) et une restauration testée.
- Microservice IA en ingress interne uniquement, appelé en HTTPS par l’API.
- Reconnaissance faciale en démonstration seulement, sur nos propres visages avec consentement.
- Alertes de base (disponibilité, erreurs).
- Liste des sous-traitants et de leurs DPA.

### V2.5 (fin du Sprint 3, dernière version du projet)

Tout ce qui est gratuit ou presque :

- AIPD validée et consentement explicite avant d’activer la reconnaissance faciale.
- Purge automatique des selfies et des vecteurs ; vecteurs stockés dans un Blob chiffré par une clé gérée par le client (Key Vault Standard : quelques centimes par mois).
- Règles de conservation appliquées (cycle de vie Blob, index TTL, purge par le backend) et procédure d’effacement testée (base, Blob, journaux, sauvegardes).
- Alertes complètes avec Application Insights (5xx, temps de réponse), journalisation des accès aux données biométriques, règles de détection KQL validées avec le pentest.
- En-tête HSTS sur l’API (ajouté par le backend).
- Defender for Cloud (niveau gratuit), MFA pour tous, revue des rôles, rotation d’un secret.

### VFinale (mise en production réelle, hors périmètre du projet)

Les briques payantes, à ajouter avant d’ouvrir l’application à un vrai public :

- Accès à Atlas restreint (Atlas M10 et liaison privée) et réseau privé derrière une Application Gateway avec WAF.
- En-tête HSTS sur le front (Front Door ou Static Web Apps).

## 6. Recommandation infra

Le projet est **viable sur le plan de l’infrastructure, sous conditions** : toutes les données sont hébergées dans l’UE, chiffrées en transit et au repos, sans secret en clair.

Les deux conditions bloquantes sont la biométrie, qui ne doit pas être activée pour de vrais utilisateurs avant le consentement explicite et l’AIPD, et la sauvegarde de la base, absente sur l’offre gratuite actuelle.

Le risque lié au Cloud Act est résiduel et accepté pour un projet de cette taille, à condition d’être mentionné dans la politique de confidentialité.
