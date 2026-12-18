# Décision technique 04 — E-mail transactionnel : Brevo à la place d'Azure Communication Services

**Date :** 6 novembre 2026
**Statut :** Acceptée
**Décideurs :** Équipe Moozo

> **En bref :** les e-mails transactionnels passent par **Brevo** au lieu d'Azure Communication Services. Raison : le back l'utilise déjà et l'offre gratuite suffit.

---

## Contexte

Le tableau des ressources (`08_pilotage.md`) et le schéma d'architecture prévoyaient **Azure Communication Services (ACS)** pour l'e-mail et les SMS. Le back a été écrit avec **Brevo** (client `pkg/brevo`, envoi des codes de vérification). Rien n'est encore déployé : changer de fournisseur ne coûte aucune migration. L'équipe a demandé cette note le 6 novembre.

## Décision

L'e-mail transactionnel passe par **Brevo**, offre gratuite au départ. Aucune ressource ACS n'est créée. Moozo n'envoie pas de SMS.

## Justification

- **Code déjà écrit :** revenir à ACS imposerait de réécrire l'envoi des codes.
- **Gratuit :** 300 e-mails par jour sans carte bancaire [1].
- **Limites d'ACS :** 10 e-mails par heure avec un domaine géré par Azure, 100 avec un domaine personnalisé [2].
- **Coût proche de 0 € dans les deux cas** à nos volumes [3].

## Alternatives considérées

| Option                                   | Avantages                                                                  | Inconvénients                                                                                                |
| ---------------------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| **Azure Communication Services Email**   | Tout dans Azure ; ressource créée par Terraform ; facturation à l'usage    | Code back à réécrire ; 10 e-mails/heure avec un domaine Azure [2] |
| **Brevo** (retenu)                       | Déjà intégré au back ; 300 e-mails/jour gratuits [1] | Fournisseur hors Azure ; clé API à gérer |

## Conséquences

- La clé API Brevo est gardée dans Azure Key Vault et donnée à l'API comme référence de secret.
- Avec `PRODUCTION=true`, l'API refuse de démarrer sans clé ; sans clé, les codes sont écrits dans les logs.
- L'adresse d'envoi doit être vérifiée dans Brevo, puis le domaine authentifié par DNS quand il existera.
- Au-delà de 300 e-mails par jour, le forfait Starter coûte 14 € par mois [1].

## Sources

Pages lues le 27 novembre 2026 ; les tarifs et limites de ces services évoluent.

1. Brevo, page Tarifs (facturation mensuelle, EUR, FAQ) : <https://www.brevo.com/fr/pricing/>
2. Microsoft Learn, « Limites de service pour Azure Communication Services », section E-mail : <https://learn.microsoft.com/fr-fr/azure/communication-services/concepts/service-limits#email>
3. Microsoft Azure, « Tarification d'Azure Communication Services », exemple 2 (devise EUR, région Central US) : <https://azure.microsoft.com/fr-fr/pricing/details/communication-services/>
