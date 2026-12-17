# Décision technique 04 — E-mail transactionnel : Brevo à la place d'Azure Communication Services

**Date :** 6 novembre 2026
**Statut :** Acceptée
**Décideurs :** Équipe Moozo

> **En bref :** les e-mails transactionnels (codes de vérification de compte, puis les autres notifications) passent par l'API de **Brevo** et non par Azure Communication Services. Aucune ressource Communication Services n'est créée ; la clé API Brevo est gardée dans Azure Key Vault.

---

## Contexte

Le tableau des ressources (`08_pilotage.md`) et le schéma d'architecture prévoyaient au départ **Azure Communication Services (ACS)** pour l'e-mail transactionnel et les SMS. En développant l'authentification, le back a été écrit avec **Brevo** pour sa praticité : un client générique `pkg/brevo` et l'envoi des codes de vérification par son API transactionnelle (dépôt `backend`, branche `MOOZO-CU-869fhgm46_Email-verification-code`).

Rien n'est encore déployé et toute l'infrastructure passe par Terraform : changer de fournisseur ne coûte aucune migration. L'équipe a demandé cette note avant tout déploiement (réunion du 6 novembre).

## Décision

L'e-mail transactionnel passe par **Brevo**, en commençant par l'offre gratuite. L'API reçoit trois variables : `BREVO_API_KEY`, `MAIL_FROM_EMAIL` (expéditeur vérifié dans Brevo) et `MAIL_FROM_NAME`. Aucune ressource Azure Communication Services n'est créée. L'e-mail est le seul canal de communication avec les utilisateurs : Moozo n'envoie pas de SMS.

## Justification

- **Code déjà écrit :** l'authentification et l'envoi des codes utilisent Brevo ; revenir à ACS imposerait de réécrire cette partie du back.
- **Gratuit au démarrage :** l'offre gratuite de Brevo permet d'envoyer jusqu'à 300 e-mails par jour, sans carte bancaire [1]. Tous les forfaits donnent accès à l'e-mail transactionnel, API et SMTP compris [1].
- **Limites d'ACS au démarrage :** avec un domaine géré par Azure, ACS limite l'envoi à 5 e-mails par minute et 10 par heure, sans augmentation possible ; avec un domaine personnalisé, la limite par défaut est de 30 par minute et 100 par heure [2].
- **Coût comparable à faible volume :** ACS facture environ 0,00023 € par e-mail envoyé et 0,00011 € par Mo transféré [3] ; pour nos volumes, les deux options restent proches de 0 €.
- **Une porte ouverte :** Brevo propose aussi les SMS (crédits vendus séparément) [1], si ce besoin revenait un jour.
- **Mode développement simple :** sans clé, l'API écrit les codes de vérification dans ses logs ; aucun compte n'est nécessaire en local.

## Alternatives considérées

| Option                                   | Avantages                                                                  | Inconvénients                                                                                                |
| ---------------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **Azure Communication Services Email**   | Tout dans Azure ; ressource créée par Terraform ; facturation à l'usage    | Code back à réécrire ; domaine géré par Azure limité à 10 e-mails/heure [2] ; ressources ACS à déployer      |
| **Brevo** (retenu)                       | Déjà intégré au back ; 300 e-mails/jour gratuits [1] ; SMS possibles plus tard [1] | Fournisseur hors Azure ; compte et clé API à gérer ; plafond quotidien de l'offre gratuite              |

## Conséquences

- **Infrastructure :** aucune ressource Azure Communication Services dans Terraform. La clé API Brevo est stockée dans **Azure Key Vault** et donnée au conteneur de l'API (Container Apps) comme référence de secret ; `MAIL_FROM_EMAIL` et `MAIL_FROM_NAME` sont des variables d'environnement simples.
- **Production :** avec `PRODUCTION=true`, l'API refuse de démarrer sans `BREVO_API_KEY`. Sans clé, les codes sont écrits dans les logs : une instance exposée doit donc toujours avoir une clé.
- **Expéditeur :** l'adresse d'envoi doit être vérifiée dans Brevo. Quand le domaine `.fr` existera, ses enregistrements DNS d'authentification seront ajoutés chez le registrar.
- **Coût :** 0 € en phases 0 et 1 avec l'offre gratuite, comme le prévoit `08_pilotage.md`. Si le plafond de 300 e-mails par jour devient gênant, le forfait Starter coûte 14 € par mois en facturation mensuelle, à partir de 5 000 e-mails par mois [1] ; le tableau prévoit en phase 2 un forfait Starter à 15 000 e-mails par mois (≈ 20 à 25 €).
- **SMS :** aucun ; l'e-mail est le seul canal (Plan Qualité, `07_choix_technologiques.md`).
- Documents concernés : `08_pilotage.md`, `07_choix_technologiques.md` et le schéma `technical_architecture.md` mentionnent déjà Brevo depuis la mise à jour du 3 décembre 2026 ; cette note en donne la justification.

## Sources

Pages lues le 27 novembre 2026 ; les tarifs et limites de ces services évoluent.

1. Brevo, page Tarifs (facturation mensuelle, EUR, FAQ) : <https://www.brevo.com/fr/pricing/>
2. Microsoft Learn, « Limites de service pour Azure Communication Services », section E-mail : <https://learn.microsoft.com/fr-fr/azure/communication-services/concepts/service-limits#email>
3. Microsoft Azure, « Tarification d'Azure Communication Services », exemple 2 (devise EUR, région Central US) : <https://azure.microsoft.com/fr-fr/pricing/details/communication-services/>
