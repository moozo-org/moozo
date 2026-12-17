# Décision technique 08 — Infrastructure : front web servi par le site statique d'un compte de stockage

**Date :** 27 novembre 2026 (déploiement de la V1 ; note rédigée le 18 décembre 2026)
**Statut :** Appliquée en V1, à valider en équipe
**Décideurs :** Mehdi (responsable infrastructure)

> **En bref :** le front React est servi par le **site statique d'un compte de stockage Azure** au lieu d'Azure Static Web Apps. Raison : Static Web Apps n'existe dans aucune des régions autorisées par l'abonnement.

---

## Contexte

Le Plan Qualité (`07_choix_technologiques.md`) et le tableau des ressources (`08_pilotage.md`) prévoient **Azure Static Web Apps** pour le front web.

Static Web Apps n'est proposé que dans les régions Central US, East US 2, West US 2, West Europe et East Asia. Aucune n'est autorisée par la politique de l'abonnement (voir [décision 07](decision_07_azure-region.md)).

## Décision

Le front est publié dans un compte de stockage dédié (`stmoozoweb`), avec la fonction « site statique », en HTTPS uniquement et TLS 1.2 minimum. La publication se fait avec `scripts/deploy-web.sh` du dépôt `infra`.

## Justification

- **Disponibilité :** c'est le seul hébergement statique managé disponible dans les régions autorisées.
- **Coût :** quasi nul (quelques centimes de stockage).
- **Simplicité :** un compte de stockage, décrit en Terraform, sans serveur à gérer.
- **Sécurité :** HTTPS imposé, TLS 1.2 minimum.

## Alternatives considérées

| Option | Avantages | Inconvénients |
|---|---|---|
| **Azure Static Web Apps** | Prévu ; déploiement depuis GitHub ; en-têtes configurables | Indisponible dans les régions autorisées |
| **Site statique Storage** (retenu) | Disponible ; quasi gratuit ; simple | Pas d'en-têtes de sécurité (HSTS) ; les routes profondes répondent avec le statut 404 |
| **Azure Front Door devant le stockage** | En-têtes, domaine, cache | Coût mensuel fixe, trop élevé pour la V1 |
| **Conteneur nginx sur Container Apps** | En-têtes configurables | Un conteneur de plus à construire et maintenir |

## Conséquences

- L'en-tête HSTS ne peut pas être ajouté sur le front tant qu'il est servi par le stockage.
- Les routes de l'application (`/login`, `/register`…) sont publiées comme fichiers pour répondre 200.
- Documents mis à jour : `07_choix_technologiques.md`, `08_pilotage.md`.
- Static Web Apps ou Front Door restent envisagés plus tard, si une région ou un budget le permet.
