# Décision technique 10 — Infrastructure : périmètre de la V1 (environnement dev seul, architecture complète en VFinale)

**Date :** 27 novembre 2026
**Statut :** Appliquée en V1, à valider en équipe
**Décideurs :** Mehdi (responsable infrastructure)

> **En bref :** la V1 comporte un **seul environnement, `dev`**, exposé par l'ingress HTTPS natif de Container Apps, **sans** Application Gateway, WAF, VNet ni endpoints privés. La production arrive en V2 (07/02/2027, fin du Sprint 2), puis la V2.5 (fin du Sprint 3) ajoute tout ce qui est faisable sans coût notable : c'est la dernière version du projet. L'Application Gateway, le WAF, le VNet et les endpoints privés font partie de la **VFinale** : architecture cible pour une mise en production réelle avec des utilisateurs, hors périmètre du projet (qui s'arrête à la V2.5).

---

## Contexte

Le Plan Qualité (`07_choix_technologiques.md`) décrit l'architecture cible : environnements staging et prod, Application Gateway avec WAF comme seule entrée publique, VNet et endpoints privés pour la base, le stockage et le Key Vault.

Le tableau des ressources (`08_pilotage.md`) prévoit déjà l'ingress natif au lancement et le WAF en phase de croissance. Le coût d'une Application Gateway WAF (plus de 50 € par mois) dépasse le budget de l'abonnement étudiant.

## Décision

- **V1 (27/11/2026) :** un environnement `dev`, décrit en Terraform (racines `shared/` et `dev/`), déployé par scripts depuis un poste. Sécurité : HTTPS et TLS 1.2 partout, identités managées, secrets dans Key Vault.
- **V2 (07/02/2027, fin du Sprint 2) :** ajout d'un environnement `prod` issu du même code Terraform, et déploiement automatique par GitHub Actions avec OIDC. Pas d'environnement staging : le `dev` joue ce rôle. Sauvegardes de la base (Atlas Flex), alertes de base.
- **V2.5 (fin du Sprint 3, date à fixer), dernière version du projet :** ce qui est gratuit ou presque. Biométrie conforme (AIPD, consentement explicite, purge automatique des selfies et vecteurs, vecteurs dans un Blob chiffré par une clé gérée par le client), suppression des données appliquée et procédure d'effacement testée, alertes complètes (Application Insights, 5xx, temps de réponse), HSTS sur l'API, Defender for Cloud (niveau gratuit), MFA pour tous, revue des rôles, rotation d'un secret, règles de détection KQL validées avec le pentest, déploiement progressif avec retour arrière.
- **VFinale :** architecture cible pour une mise en production réelle avec des utilisateurs, hors périmètre du projet (qui s'arrête à la V2.5). Application Gateway + WAF, VNet privé, endpoints privés, Atlas M10 avec accès restreint et HSTS sur le front (Front Door ou Static Web Apps) y sont prévus : ce sont les briques payantes.

## Justification

- **Coût :** l'Application Gateway WAF et les endpoints privés coûtent plus que tout le reste de l'infrastructure.
- **Simplicité :** une V1 reproductible (détruite puis reconstruite avec succès) avant d'ajouter des briques.
- **Sécurité suffisante pour un environnement de développement :** chiffrement en transit, aucun secret en clair, accès par identités managées.
- **Périmètre :** le projet s'arrête à la V2.5 ; l'architecture complète n'a de sens que pour une exploitation réelle.

## Alternatives considérées

| Option | Avantages | Inconvénients |
|---|---|---|
| **Architecture cible complète dès la V1** | Conforme au Plan Qualité | Coût hors budget ; délai |
| **V1 dev seul, prod en V2, durcissement gratuit en V2.5, briques payantes en VFinale** (retenu) | Coût faible ; livrée et reproductible | Atlas ouvert à toutes les IP en V1 ; pas de WAF |
| **Dev + staging + prod dès la V1** | Proche de la cible | Triple coût ; un seul environnement Container Apps autorisé par région |

## Conséquences

- La liste d'accès Atlas reste ouverte à toutes les IP (protégée par TLS et un utilisateur limité) : Container Apps en Consumption n'a pas d'adresse de sortie fixe.
- La CI/CD (mission prête, non lancée) devient un objectif de la V2.
- La protection contre la purge du Key Vault est désactivée en V1 (dev), avec une suppression réversible de 7 jours, pour pouvoir détruire puis reconstruire l'environnement sous le même nom. Le plan de déploiement Azure (§3.2) la prévoyait activée : elle le sera sur le Key Vault de production en V2.
- Documents mis à jour : `07_choix_technologiques.md` (encadrés et tableau V1 / V2 / V2.5 / VFinale), `08_pilotage.md`.
