# Décision technique 09 — Infrastructure : Azure Container Registry dès la V1

**Date :** 27 novembre 2026 (déploiement de la V1 ; note rédigée le 18 décembre 2026)
**Statut :** Appliquée en V1, à valider en équipe
**Décideurs :** Mehdi (responsable infrastructure)

> **En bref :** les images Docker sont stockées dans **Azure Container Registry** (offre Basic) dès la V1, au lieu de GitHub Container Registry prévu pour le MVP. Raison : Container Apps tire les images avec son identité managée, sans mot de passe ni jeton stocké.

---

## Contexte

Le Plan Qualité (`07_choix_technologiques.md`) prévoit **GitHub Container Registry** pour le développement et le MVP, puis Azure Container Registry si l'application devient un produit exploité.

Pour tirer une image privée de GitHub Container Registry, Container Apps a besoin d'un jeton GitHub stocké dans Azure, ce qui va contre la règle « aucun secret en clair » de la V1.

## Décision

Les images de l'API sont poussées dans **Azure Container Registry** (`crmoozoshared`, offre Basic), dans le groupe de ressources partagé. Le compte administrateur est désactivé ; Container Apps tire les images avec son identité managée (rôle AcrPull).

## Justification

- **Sécurité :** aucun mot de passe ni jeton ; accès par identité managée et rôles Azure.
- **Cohérence :** l'objectif « toutes les applications utilisent une identité managée » du plan de déploiement est atteint.
- **Coût :** environ 5 € par mois, acceptable.
- **Persistance :** le registre est dans `rg-moozo-shared` et survit à la destruction de l'environnement `dev`.

## Alternatives considérées

| Option | Avantages | Inconvénients |
|---|---|---|
| **GitHub Container Registry** | Gratuit ; proche du code | Jeton GitHub à stocker dans Azure ; pas d'identité managée |
| **Azure Container Registry Basic** (retenu) | Identité managée ; aucun secret ; intégré à Azure | Environ 5 € par mois ; 10 Go maximum |

## Conséquences

- Une règle de rétention des images devra éviter de dépasser les 10 Go de l'offre Basic (prévue avec la CI/CD).
- La CI/CD poussera les images dans ce registre avec une connexion OIDC.
- Documents mis à jour : `07_choix_technologiques.md`, `08_pilotage.md`.
