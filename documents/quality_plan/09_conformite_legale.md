# Conformité légale (T-LAW)

Rapport de faisabilité légale demandé par l’avocate le 4 décembre 2026. Répartition : Grégoire (vision globale), Paul (base de données), Mehdi (données, transferts, infrastructure). Les points **[à confirmer]** sont à valider avec le DPO ou l’avocate.

> **En bref :** Moozo est **viable légalement, sous deux conditions** : ne pas activer la reconnaissance faciale pour de vrais invités avant le consentement explicite et l’AIPD (V2.5), et sauvegarder la base (V2).

## 1. Hébergement

| Service | Données | Localisation | Société |
|---|---|---|---|
| Azure | API, photos, plans de salle, secrets, journaux | Belgium Central (UE) | Microsoft (États-Unis), contrat en Irlande |
| MongoDB Atlas | Comptes, événements, invités, sessions, messages, avis | Europe West, Pays-Bas (UE) | MongoDB Inc. (États-Unis) |
| Brevo | Emails transactionnels | UE | Brevo (France) |
| Stripe (pas encore intégré) | Paiements | UE et États-Unis | Stripe (États-Unis), contrat en Irlande |

Toutes les données au repos sont dans l’UE.

## 2. Textes applicables

| Texte | Ce qu’il impose | Statut |
|---|---|---|
| RGPD, art. 5 | Minimisation, durées limitées, sécurité | Durées en section 5 |
| RGPD, art. 9 | Biométrie interdite sauf consentement explicite | Démo en V2, consentement en V2.5 |
| RGPD, art. 12 à 14 | Politique de confidentialité | À rédiger |
| RGPD, art. 17 | Effacement, copies comprises | Procédure testée en V2.5 |
| RGPD, art. 28 | Contrat (DPA) avec chaque sous-traitant | À recenser en V2 |
| RGPD, art. 32 et 33 | Sécurité, notification d’une violation sous 72 h | Chiffrement en place ; alertes en V2 |
| RGPD, art. 35 et 37 | AIPD et DPO obligatoires pour la biométrie | AIPD en V2.5 ; DPO à désigner |
| CNIL | Autorité compétente (équipe et utilisateurs en France) | Suivre ses recommandations |
| AI Act | Identification biométrique classée « à haut risque » | Classement de Moozo **[à confirmer]** |
| Cloud Act | Accès possible des autorités américaines aux données de Microsoft et MongoDB | Risque résiduel **[à confirmer]** |
| DSA et LCEN | Signalement et retrait des contenus ; classement des avis expliqué | Avis classés par date par défaut |
| Code de commerce, art. L123-22 | Pièces comptables gardées 10 ans | Chez Stripe **[à confirmer]** |

## 3. Propriété intellectuelle

- **Photos :** droit d’auteur du photographe et droit à l’image des personnes. Les CGU donnent une licence limitée à l’événement, avec signalement et retrait (risque RJ-01).
- **Licences :** vérifier que les bibliothèques et le modèle de reconnaissance faciale autorisent un usage commercial **[à confirmer]**.
- **Nom et concept :** recherche d’antériorité INPI.

## 4. RGPD sur la reconnaissance faciale

Aucune donnée biométrique ne passe par l’infrastructure en V1. Flux prévu à partir de la V2 :

1. L’invité envoie un selfie à l’API en HTTPS.
2. L’API le transmet au service IA, joignable seulement en interne.
3. L’IA calcule l’empreinte faciale et supprime le selfie.
4. L’empreinte est comparée aux photos de l’événement.
5. L’empreinte est supprimée à la fin de l’événement (30 jours au plus) ou au retrait du consentement.

| Mesure | Version |
|---|---|
| Démo sur nos propres visages uniquement | V2 |
| Selfie jamais stocké, empreinte seule gardée | V2 |
| Chiffrement en transit (TLS 1.2), IA non exposée | V2 |
| Consentement explicite, séparé des CGU, révocable | V2.5 |
| AIPD validée avant activation | V2.5 |
| Empreintes dans un Blob chiffré par notre propre clé (Key Vault) | V2.5 |
| Purge automatique, accès journalisés, effacement testé | V2.5 |

## 5. Conservation et suppression

| Donnée | Durée proposée | Suppression |
|---|---|---|
| Compte inactif | 3 ans, après un email de prévenance | Tâche planifiée à créer |
| Compte supprimé | Immédiat ; avis et historique anonymisés | Route à créer |
| Sessions, codes | 7 jours ; 15 et 30 min | Index TTL (en place) |
| Invités, photos | 6 mois après l’événement | Purge et cycle de vie Blob à créer |
| Selfie | Aucune conservation | À coder dans le service IA |
| Empreintes faciales | Fin de l’événement + 30 jours au plus **[à confirmer]** | À coder |
| Messages | Durée de la prestation + 1 an | Purge à créer |
| Formulaire de contact | 3 mois | Purge à créer |
| Paiements | 10 ans **[à confirmer]** | Chez Stripe |
| Journaux | 30 jours | Log Analytics (en place) |

Copies : Atlas M0 n’a aucune sauvegarde (Atlas Flex en V2) ; une photo effacée reste récupérable 7 jours dans le Blob. Niveaux de stockage : voir [10_stockage_hot_warm_cold.md](10_stockage_hot_warm_cold.md).

## 6. Sécurité des transferts

Tous les flux déployés passent en TLS 1.2 minimum (TLS 1.0 et 1.1 refusés, testé le 18/12/2026) ; aucun flux en clair. Il reste l’en-tête HSTS : sur l’API en V2.5, sur le front en VFinale. Le mobile, Stripe et le service IA seront vérifiés quand ils seront branchés.

## 7. Risques juridiques

Même méthode que le registre des risques ; à reporter dans `06_juridique.md`, à côté de RJ-01 et RJ-02.

| ID | Titre | Probabilité | Impact | Score | Plan d’action |
|---|---|:-:|:-:|:-:|---|
| RJ-I1 | **Biométrie sans consentement ni AIPD** | 2 | 5 | **10** | Démo seulement en V2 ; consentement et AIPD en V2.5 |
| RJ-I2 | **Données gardées au-delà des durées** | 4 | 4 | **16** | Purges automatiques en V2.5 |
| RJ-I3 | **Perte de la base sans sauvegarde** | 3 | 4 | **12** | Atlas Flex et restauration testée en V2 |
| RJ-I4 | **Accès par une autorité américaine (Cloud Act)** | 1 | 4 | **4** | Hébergement UE, clé propre pour la biométrie, mention dans la politique de confidentialité |
| RJ-I5 | **Contrats de sous-traitance non recensés** | 3 | 3 | **9** | Liste des DPA en V2 |
| RJ-I6 | **Violation de données non détectée** | 2 | 4 | **8** | Alertes en V2, règles de détection en V2.5 |
| RJ-I7 | **Effacement incomplet** | 3 | 3 | **9** | Procédure couvrant base, Blob, journaux et sauvegardes, testée en V2.5 |

## 8. Plan d’action

| Quand | Action | Qui |
|---|---|---|
| Maintenant | Valider ce document ; désigner le DPO ; licences ; recherche INPI | Grégoire |
| Maintenant | Sessions et cookies côté base de données | Paul |
| V2 | Politique de confidentialité et CGU | Grégoire |
| V2 | Sauvegardes, service IA interne, alertes, liste des DPA | Mehdi |
| V2.5 | AIPD et consentement | Kesavan, Pierre-Alexis |
| V2.5 | Suppression du selfie, purge des empreintes | Pierre-Alexis |
| V2.5 | Suppression du compte, purges planifiées, HSTS sur l’API | Paul |
| V2.5 | Cycle de vie Blob, clé propre, effacement testé, règles de détection | Mehdi, Kesavan |
| VFinale | Atlas M10 privé, WAF, HSTS sur le front | Hors projet |

## 9. Recommandation

Le projet est viable légalement sous les deux conditions de l’en-tête. Le risque Cloud Act est accepté s’il est mentionné dans la politique de confidentialité.
