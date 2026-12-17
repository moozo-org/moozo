# Décision technique 10 — Infrastructure : périmètre de la V1 (environnement dev seul, réseau privé conditionnel)

**Date :** 27 novembre 2026 (déploiement de la V1 ; note rédigée le 18 décembre 2026)
**Statut :** Appliquée en V1, à valider en équipe
**Décideurs :** Mehdi (responsable infrastructure)

> **En bref :** la V1 comporte un **seul environnement, `dev`**, exposé par l'ingress HTTPS natif de Container Apps, **sans** Application Gateway, WAF, VNet ni endpoints privés. La production arrive en V2 (28/02/2027). Le réseau privé n'est ajouté en version finale (30/06/2027) que si le pentest ou une exigence de conformité le justifie.

---

## Contexte

Le Plan Qualité (`07_choix_technologiques.md`) décrit l'architecture cible : environnements staging et prod, Application Gateway avec WAF comme seule entrée publique, VNet et endpoints privés pour la base, le stockage et le Key Vault.

Le tableau des ressources (`08_pilotage.md`) prévoit déjà l'ingress natif au lancement et le WAF en phase de croissance. Le coût d'une Application Gateway WAF (plus de 50 € par mois) dépasse le budget de l'abonnement étudiant.

## Décision

- **V1 (27/11/2026) :** un environnement `dev`, décrit en Terraform (racines `shared/` et `dev/`), déployé par scripts depuis un poste. Sécurité : HTTPS et TLS 1.2 partout, identités managées, secrets dans Key Vault.
- **V2 (28/02/2027) :** ajout d'un environnement `prod` issu du même code Terraform, et déploiement automatique par GitHub Actions avec OIDC. Pas d'environnement staging : le `dev` joue ce rôle.
- **Version finale (30/06/2027) :** Application Gateway, WAF, VNet et endpoints privés seulement si le second pentest ou une exigence de conformité le justifie. La décision sera écrite.

## Justification

- **Coût :** l'Application Gateway WAF et les endpoints privés coûtent plus que tout le reste de l'infrastructure.
- **Simplicité :** une V1 reproductible (détruite puis reconstruite avec succès) avant d'ajouter des briques.
- **Sécurité suffisante pour un environnement de développement :** chiffrement en transit, aucun secret en clair, accès par identités managées.
- **Besoin prouvé :** ajouter le réseau privé à partir d'un constat de pentest plutôt que par principe.

## Alternatives considérées

| Option | Avantages | Inconvénients |
|---|---|---|
| **Architecture cible complète dès la V1** | Conforme au Plan Qualité | Coût hors budget ; délai |
| **V1 dev seul, réseau privé conditionnel** (retenu) | Coût faible ; livrée et reproductible | Atlas ouvert à toutes les IP en V1 ; pas de WAF |
| **Dev + staging + prod dès la V1** | Proche de la cible | Triple coût ; un seul environnement Container Apps autorisé par région |

## Conséquences

- La liste d'accès Atlas reste ouverte à toutes les IP (protégée par TLS et un utilisateur limité) : Container Apps en Consumption n'a pas d'adresse de sortie fixe.
- La CI/CD (mission prête, non lancée) devient un objectif de la V2.
- La protection contre la purge du Key Vault est désactivée en V1 (dev), avec une suppression réversible de 7 jours, pour pouvoir détruire puis reconstruire l'environnement sous le même nom. Le plan de déploiement Azure (§3.2) la prévoyait activée : elle le sera sur le Key Vault de production en V2.
- Documents mis à jour : `07_choix_technologiques.md` (encadrés et tableau V1 / V2 / version finale), `08_pilotage.md`.
