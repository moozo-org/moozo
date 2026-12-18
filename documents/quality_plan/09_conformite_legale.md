# Conformité légale (T-LAW)

Rapport de faisabilité légale de Moozo, demandé par l’avocate lors de son intervention du 4 décembre 2026 (voir le compte rendu du 04/12) : données traitées, textes applicables, propriété intellectuelle, RGPD sur la reconnaissance faciale, conservation et suppression, sécurité des transferts, risques juridiques, plan d’action et recommandation.

> **En bref :** Moozo est **viable légalement, sous deux conditions** : ne pas activer la reconnaissance faciale pour de vrais invités avant le consentement explicite et l’analyse d’impact (AIPD), et sauvegarder la base, ce que l’offre gratuite actuelle ne fait pas. Toutes les données sont hébergées dans l’UE et chiffrées en transit.

Statut : proposition à valider en équipe. Répartition décidée le 4/12 : Grégoire (vision globale), Paul (points côté base de données : sessions, cookies), Mehdi (conservation, suppression, transferts, infrastructure). Les points marqués **[à confirmer]** sont à valider avec le DPO ou l’avocate.

Versions : **V1** = infrastructure de développement déployée le 27/11/2026, **V2** = production du 07/02/2027 (fin du Sprint 2), **V2.5** = fin du Sprint 3 (date à fixer), dernière version du projet, **VFinale** = architecture cible pour une mise en production réelle avec des utilisateurs, hors périmètre du projet.

## 1. Données traitées et hébergement

| Domaine | Données | Où elles sont stockées (V1) | État dans le code |
|---|---|---|---|
| Compte | Email, mot de passe (haché bcrypt), rôle, statut, dates | MongoDB Atlas, collection `users` | En place |
| Sessions | Hash SHA-256 du token, utilisateur, rôle, dates | MongoDB Atlas, `sessions` (index TTL) | En place, 7 jours |
| Codes de vérification et de réinitialisation | Hash du code, essais, dates | MongoDB Atlas, `verification_codes` et `password_reset_codes` (index TTL) | En place, 15 et 30 min |
| Événements | Nom, dates, lieu, plan de salle, programmation, tâches | MongoDB Atlas ; plans de salle dans le Blob `floorplans` | Spécifié, pas encore codé |
| Invités | Nom, email, statut RSVP, lien sécurisé | MongoDB Atlas | Spécifié, pas encore codé |
| Photos | Photos, auteur, invités reconnus | Blob, conteneur privé `photos` | Spécifié ; gardées en mémoire par le service IA pour l’instant |
| Données biométriques | Selfie, empreintes faciales (vecteurs SFace) | Service IA, en mémoire (`FaceStorage`) ; cible en section 4 | Branches IA, non fusionnées |
| Messagerie | Messages entre organisateur et prestataire | MongoDB Atlas | Spécifié, pas encore codé |
| Prestations et avis | Fiches, prestations, avis, notes | MongoDB Atlas | Spécifié, pas encore codé |
| Paiements | Moyens de paiement, paiements, remboursements, litiges | Chez Stripe ; Moozo ne garde que les identifiants et l’historique | Spécifié, pas encore codé |
| Emails | Destinataire, contenu (codes, RSVP, relances) | Chez Brevo (journaux d’envoi) | En place pour les codes |
| Formulaire de contact | Nom, email, message | À définir | Non spécifié |
| Journaux techniques | Opération, durée, code de retour, erreurs | Log Analytics `law-moozo-dev` | En place, 30 jours |

| Service | Localisation | Société |
|---|---|---|
| Azure (Container Apps, Blob, Key Vault, Log Analytics, ACR) | Belgium Central (Belgique, UE) | Microsoft (États-Unis), entité contractante en Irlande |
| MongoDB Atlas (M0, hébergé sur Azure) | Europe West (Pays-Bas, UE) | MongoDB Inc. (États-Unis) |
| Brevo | UE | Brevo (France) |
| Stripe (pas encore intégré) | UE et États-Unis | Stripe (États-Unis), entité contractante en Irlande |

Toutes les données au repos sont dans l’Union européenne. Microsoft, MongoDB et Stripe restent des sociétés américaines (voir le Cloud Act, section 2).

## 2. Textes applicables

| Texte | Ce qu’il impose à Moozo | Statut |
|---|---|---|
| RGPD, art. 5 | Minimisation, limitation de la conservation, intégrité et confidentialité | Durées en section 5 ; purges à coder |
| RGPD, art. 9 | La reconnaissance faciale traite des données biométriques, interdites sauf consentement explicite | Démo seulement en V2 ; consentement explicite et AIPD en V2.5 |
| RGPD, art. 12 à 14 | Information des personnes : politique de confidentialité | À rédiger (Grégoire, avec le DPO) |
| RGPD, art. 17 | Droit à l’effacement, y compris dans les copies (sauvegardes, journaux) | Procédure à écrire et tester en V2.5 |
| RGPD, art. 28 | Contrat de sous-traitance (DPA) avec chaque prestataire | DPA standard de Microsoft, MongoDB, Brevo et Stripe ; à recenser **[à confirmer]** |
| RGPD, art. 32 | Sécurité adaptée au risque : chiffrement, contrôle d’accès, restauration testée | Chiffrement en place ; restauration pas encore testée |
| RGPD, art. 33 | Notification d’une violation à la CNIL sous 72 h | Alertes nécessaires pour détecter une violation |
| RGPD, art. 35 et 37 | AIPD obligatoire pour la biométrie ; DPO obligatoire pour des données sensibles | AIPD à rédiger avant activation (Kesavan) ; DPO à désigner |
| RGPD, art. 44 et suivants | Transferts hors UE encadrés | Pas de stockage hors UE ; accès possible depuis les États-Unis (Cloud Act) |
| Loi Informatique et Libertés et CNIL | Autorité compétente : la CNIL (équipe et utilisateurs en France), même avec des serveurs en Belgique | Suivre ses recommandations (durées, AIPD, biométrie) |
| AI Act (règlement UE 2024/1689) | L’identification biométrique est classée « à haut risque » : documentation, journalisation, contrôle humain | Classement exact de Moozo et calendrier **[à confirmer]** avec l’avocate |
| Cloud Act (États-Unis) | Les autorités américaines peuvent demander des données à Microsoft ou MongoDB, même hébergées dans l’UE | Risque résiduel, atténué par le Data Privacy Framework et le chiffrement **[à confirmer]** |
| DSA et LCEN | Moozo héberge des contenus d’utilisateurs (photos, avis) : signalement et retrait, transparence du classement des avis | Classement par date par défaut, avis supprimable s’il ne respecte pas les conditions ; durées **[à confirmer]** |
| Digital Fairness Act (en préparation) | Pratiques commerciales en ligne loyales | À suivre **[à confirmer]** |
| Code de commerce, art. L123-22 | Pièces comptables conservées 10 ans | Factures conservées par Stripe **[à confirmer]** |

## 3. Propriété intellectuelle

| Sujet | Point | Action |
|---|---|---|
| Photos et contenus des utilisateurs | Une photo appartient à son auteur, et chaque personne photographiée a un droit à l’image | CGU : licence d’usage limitée à l’événement, signalement et retrait (risque RJ-01) |
| Licences des dépendances et des modèles | Certaines licences interdisent l’usage commercial (remarque de l’avocate) | Lire la licence de chaque bibliothèque et du modèle de reconnaissance faciale **[à confirmer]** |
| Nom et concept | Antériorité à vérifier avant tout dépôt | Rapport de recherche d’antériorité INPI |

## 4. RGPD sur la fonction principale : la reconnaissance faciale

**En V1, aucune donnée biométrique ne passe par l’infrastructure** : le service IA n’est pas déployé.

Flux prévu à partir de la V2 :

1. L’invité envoie un selfie depuis le front, en HTTPS, à l’API.
2. L’API transmet le selfie au service IA (Container Apps, ingress interne, jamais exposé sur Internet).
3. L’IA calcule l’empreinte faciale (vecteur) et le selfie est supprimé aussitôt.
4. L’empreinte est comparée aux visages des photos de l’événement, stockées dans le Blob.
5. L’empreinte est supprimée à la fin de l’événement (30 jours au plus) ou dès que l’invité retire son consentement.

| Mesure | Mise en œuvre | Version |
|---|---|---|
| Consentement explicite et séparé | Distinct des CGU, révocable, horodaté en base | V2.5 (démo seulement avant) |
| Minimisation | Ne garder que les vecteurs, jamais le selfie | V2 |
| Chiffrement en transit | HTTPS / TLS 1.2 sur tous les flux, IA en ingress interne | V1 (en place), V2 pour l’IA |
| Chiffrement au repos | Chiffrement Azure et Atlas par défaut ; vecteurs dans un Blob chiffré par une clé gérée par le client (Key Vault) | V2 / V2.5 |
| Durée limitée | Purge automatique à la fin de l’événement | V2.5 |
| Traçabilité | Journalisation de tout accès aux données biométriques | V2.5 |
| Effacement | Procédure testée, pas seulement décrite | V2.5 |
| AIPD | Rédigée et validée avant activation | V2.5 |

Le chiffrement par clé client sur Atlas demande un cluster M10 ou plus (VFinale) : c’est pourquoi les vecteurs vont dans un Blob chiffré par notre propre clé.

## 5. Conservation, suppression et sauvegardes

Durées proposées, selon le principe de limitation de la conservation (RGPD, art. 5) :

| Donnée | Durée proposée | Justification | Mécanisme de suppression |
|---|---|---|---|
| Compte actif | Tant que le compte existe | Nécessaire au service | Suppression du compte par l’utilisateur |
| Compte inactif | 3 ans sans connexion, après un email de prévenance | Compte abandonné | Tâche planifiée à créer |
| Compte supprimé | Effacement immédiat ; anonymisation de ce qui doit rester (avis, historique) | Art. 17 ; anonymisation prévue dans `01_utilisateur.md` | Route de suppression à créer |
| Sessions | 7 jours | Durée du token | Index TTL (en place) |
| Codes de vérification / réinitialisation | 15 min / 30 min | Usage unique et court | Index TTL (en place) |
| Invités d’un événement | 6 mois après la fin de l’événement | Le temps de partager les photos | Purge planifiée à créer |
| Photos | 6 mois après la fin de l’événement (téléchargeables avant) | Partager les souvenirs | Règle de cycle de vie Blob à ajouter |
| Selfie | Aucune conservation : supprimé dès le calcul de l’empreinte | Minimisation ; art. 9 | À coder dans le service IA |
| Empreintes faciales | Fin de l’événement + 30 jours au plus, ou retrait du consentement | Donnée sensible (art. 9) **[à confirmer]** | Purge et retrait du consentement à coder |
| Messages | Durée de la prestation, puis 1 an | Preuve en cas de litige | Purge planifiée à créer |
| Avis | Tant que la prestation est en ligne ; anonymisés si l’auteur part | DSA : transparence des avis | Avec la suppression du compte |
| Paiements | Durées comptables légales (10 ans) **[à confirmer]** | Obligation légale | Chez Stripe ; Moozo ne garde que les références |
| Emails (Brevo) | Rétention des journaux Brevo, à vérifier | Sous-traitant | Paramètres Brevo |
| Formulaire de contact | 3 mois | Recommandation de l’avocate | Purge automatique à créer |
| Journaux techniques | 30 jours | Diagnostic ; aucune donnée personnelle ne doit y figurer | Rétention Log Analytics (en place) |

Ces durées sont à reporter dans la politique de confidentialité et dans le registre des traitements.

Copies et sauvegardes en V1 :

| Élément | En place (V1) | Point d’attention |
|---|---|---|
| Base Atlas M0 | **Aucune sauvegarde automatique** (non proposée sur M0) | Perte définitive en cas d’erreur ; corrigé en V2 (Atlas Flex) |
| Blob (photos, plans) | Suppression réversible 7 jours, passage en tier Cool à 30 jours | Une donnée effacée reste récupérable 7 jours : à mentionner dans la politique de confidentialité |
| Log Analytics | Rétention 30 jours | Pas d’adresses email ni de codes dans les journaux |
| Key Vault | Suppression réversible 7 jours | Secrets techniques uniquement |
| État Terraform | Versionné dans un Blob dédié | Pas de données utilisateurs, mais des noms et identifiants de ressources |

Les niveaux de stockage (hot, warm, cold) et leurs règles RGPD sont détaillés dans [10_stockage_hot_warm_cold.md](10_stockage_hot_warm_cold.md).

## 6. Sécurité des transferts

Tous les flux en place passent en TLS (HTTPS ou TLS MongoDB) ; aucun flux en clair n’a été trouvé. Vérifié dans le Terraform V1 (`shared/` et `dev/`) et le code du back, du front web et du mobile.

| Flux | Protocole | Où c’est imposé | Statut |
|---|---|---|---|
| Navigateur → front web | HTTPS, TLS 1.2 minimum | `dev/web.tf` | OK |
| Front web → API | HTTPS, TLS 1.2 minimum (1.0 et 1.1 refusés, testé le 18/12/2026) | `dev/api.tf` : `allow_insecure_connections = false` | OK |
| Mobile → API | HTTPS prévu | Application pas encore reliée à l’API | À vérifier |
| Navigateur et API ↔ Blob | HTTPS, TLS 1.2 minimum | `dev/storage.tf` | OK |
| API → MongoDB Atlas | TLS (`mongodb+srv`) | Chaîne de connexion dans Key Vault | OK |
| API → Key Vault, Container Apps → ACR | HTTPS, TLS 1.2 minimum | Imposé par Azure | OK |
| Terraform → état distant | HTTPS, TLS 1.2 minimum | `shared/state_storage.tf` | OK |
| API → Brevo | HTTPS | `pkg/brevo/client.go` | OK |
| API → Stripe | HTTPS | Paiements pas encore codés | À vérifier |
| API → service IA | HTTPS, ingress interne | Service IA pas encore déployé | V2 |

Il manque l’en-tête HSTS : sur l’API en V2.5 (ajouté par le backend), sur le front en VFinale (Front Door ou Static Web Apps).

## 7. Risques juridiques

Même méthode que le registre des risques (`deliverables_register/risk_management/`) : probabilité et impact de 1 à 5, score = probabilité × impact. Ils s’ajoutent à RJ-01 (photos sans droits) et RJ-02 (CGU absentes) de `06_juridique.md`, où ils seront reportés après validation.

| ID | Titre | Description | Probabilité | Impact | Score | Plan d’action |
|---|---|---|:-:|:-:|:-:|---|
| RJ-I1 | **Biométrie sans base légale** | La reconnaissance faciale est activée pour de vrais invités sans consentement explicite ni AIPD. | 2 | 5 | **10** | Démo sur nos propres visages en V2 ; consentement séparé et AIPD validée en V2.5, avant toute activation. |
| RJ-I2 | **Conservation au-delà des durées annoncées** | Photos, empreintes ou comptes gardés sans limite faute de purge automatique, y compris dans les sauvegardes. | 4 | 4 | **16** | Cycle de vie Blob, index TTL, purge à la fin de l’événement, durées des sauvegardes alignées (V2.5). |
| RJ-I3 | **Perte de données sans sauvegarde** | Atlas M0 n’a pas de sauvegarde automatique : une suppression ou une corruption est définitive (art. 32). | 3 | 4 | **12** | Atlas Flex en V2, restauration testée. |
| RJ-I4 | **Accès par une autorité étrangère** | Microsoft et MongoDB sont soumis au Cloud Act malgré un hébergement dans l’UE. | 1 | 4 | **4** | Hébergement UE, chiffrement, clé gérée par le client pour la biométrie en V2.5, mention dans la politique de confidentialité. |
| RJ-I5 | **Contrats de sous-traitance non recensés** | Pas de liste des DPA acceptés avec les prestataires. | 3 | 3 | **9** | Recenser les DPA (Microsoft, MongoDB, Brevo, Stripe) en V2. |
| RJ-I6 | **Violation de données non détectée** | Base ouverte à toutes les IP, pas d’alerte : une fuite passerait inaperçue et la notification sous 72 h serait impossible. | 2 | 4 | **8** | Alertes de base en V2, alertes complètes et règles de détection en V2.5, accès Atlas restreint en VFinale. |
| RJ-I7 | **Effacement incomplet** | Une demande d’effacement supprime le compte mais laisse des photos, des journaux ou des copies. | 3 | 3 | **9** | Procédure d’effacement couvrant base, Blob, journaux et sauvegardes, testée en V2.5. |

## 8. Plan d’action

| Version | Action | Qui |
|---|---|---|
| Maintenant | Valider ce document et les durées de conservation | Grégoire, toute l’équipe |
| Maintenant | Désigner le DPO ; lire les licences ; recherche d’antériorité INPI | Grégoire |
| Maintenant | Points côté base de données (sessions, cookies) | Paul |
| V2 | Base avec sauvegardes (Atlas Flex) et restauration testée | Mehdi |
| V2 | Service IA en ingress interne, appelé en HTTPS ; biométrie en démo seulement | Mehdi, Pierre-Alexis |
| V2 | Alertes de base ; liste des sous-traitants et de leurs DPA | Mehdi |
| V2 | Politique de confidentialité, CGU | Grégoire, avec le DPO |
| V2.5 | AIPD validée et consentement explicite avant d’activer la reconnaissance faciale | Kesavan, Pierre-Alexis |
| V2.5 | Suppression du selfie, purge des empreintes, retrait du consentement ; vecteurs dans un Blob chiffré par une clé gérée par le client | Pierre-Alexis, Mehdi |
| V2.5 | Route de suppression du compte, anonymisation, purges planifiées (invités, photos, messages, contact) | Paul, Mehdi |
| V2.5 | Cycle de vie Blob aligné sur les durées ; procédure d’effacement testée | Mehdi |
| V2.5 | Application Insights, alertes 5xx et temps de réponse, journalisation des accès biométriques, règles de détection validées avec le pentest | Mehdi, Kesavan |
| V2.5 | HSTS sur l’API | Paul |
| V2.5 | Defender for Cloud (gratuit), MFA pour tous, revue des rôles, rotation d’un secret | Mehdi |
| VFinale | Atlas M10 avec accès privé, réseau privé derrière une Application Gateway avec WAF, HSTS sur le front | Hors périmètre du projet |

## 9. Recommandation

Le projet est **viable légalement, sous conditions**. Les données sont hébergées dans l’UE, chiffrées en transit et au repos, sans secret en clair.

Deux conditions sont bloquantes : la reconnaissance faciale ne doit pas être activée pour de vrais invités avant le consentement explicite et l’AIPD (V2.5), et la base doit être sauvegardée (V2).

Le risque lié au Cloud Act est résiduel et accepté pour un projet de cette taille, à condition d’être mentionné dans la politique de confidentialité.
