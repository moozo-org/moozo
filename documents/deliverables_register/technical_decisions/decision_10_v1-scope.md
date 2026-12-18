# Décision technique 10 — Infrastructure : périmètre des versions V1, V2, V2.5 et VFinale

**Date :** 27 novembre 2026
**Statut :** Appliquée en V1, à valider en équipe
**Décideurs :** Mehdi (responsable infrastructure)

> **En bref :** la V1 n'a qu'un environnement `dev`, sans Application Gateway, WAF, VNet ni endpoints privés. Ces briques payantes sont repoussées à la VFinale, hors périmètre du projet. Raison : le coût.

---

## Contexte

Le Plan Qualité (`07_choix_technologiques.md`) décrit l'architecture cible : environnements staging et prod, Application Gateway avec WAF comme seule entrée publique, VNet et endpoints privés pour la base, le stockage et le Key Vault.

Le tableau des ressources (`08_pilotage.md`) prévoit déjà l'ingress natif au lancement et le WAF plus tard.

## Décision

| Version | Date | Contenu |
|---|---|---|
| V1 | 27/11/2026 | Environnement `dev` en Terraform, déployé par scripts ; HTTPS, identités managées, secrets dans Key Vault |
| V2 | 07/02/2027 (fin du Sprint 2) | Environnement `prod`, CI/CD GitHub Actions avec OIDC, sauvegardes (Atlas Flex), alertes de base ; pas de staging |
| V2.5 | Fin du Sprint 3 | Ce qui est gratuit : biométrie conforme (AIPD, consentement, purge, clé gérée par le client), effacement testé, Application Insights, HSTS sur l'API, Defender, MFA, revue des rôles, règles de détection, déploiement progressif |
| VFinale | Hors projet | Briques payantes : Application Gateway + WAF, VNet et endpoints privés, Atlas M10, HSTS sur le front |

## Justification

- **Coût :** l'Application Gateway WAF (plus de 50 € par mois) coûte plus que tout le reste de l'infrastructure.
- **Simplicité :** une V1 reproductible avant d'ajouter des briques.
- **Sécurité suffisante en développement :** chiffrement en transit, aucun secret en clair, identités managées.

## Alternatives considérées

| Option | Avantages | Inconvénients |
|---|---|---|
| **Architecture cible complète dès la V1** | Conforme au Plan Qualité | Coût hors budget ; délai |
| **Montée par versions** (retenu) | Coût faible ; livrée et reproductible | Atlas ouvert à toutes les IP en V1 ; pas de WAF |
| **Dev + staging + prod dès la V1** | Proche de la cible | Triple coût ; un seul environnement Container Apps autorisé par région |

## Conséquences

- La liste d'accès Atlas reste ouverte à toutes les IP (protégée par TLS et un utilisateur limité) : Container Apps en Consumption n'a pas d'adresse de sortie fixe.
- La protection contre la purge du Key Vault est désactivée en `dev`, pour pouvoir le détruire et le reconstruire sous le même nom. Elle sera activée en `prod`.
- Documents mis à jour : `07_choix_technologiques.md` (encadrés et tableau des versions), `08_pilotage.md`.
