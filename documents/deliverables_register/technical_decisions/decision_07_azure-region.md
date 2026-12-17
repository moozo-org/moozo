# Décision technique 07 — Infrastructure : région Azure Belgium Central

**Date :** 27 novembre 2026 (déploiement de la V1 ; note rédigée le 18 décembre 2026)
**Statut :** Appliquée en V1, à valider en équipe
**Décideurs :** Mehdi (responsable infrastructure)

> **En bref :** toutes les ressources Azure sont déployées en **Belgium Central** au lieu de France Central, prévue dans le Plan Qualité. Raison : la politique de l'abonnement Azure for Students refuse France Central.

---

## Contexte

Le Plan Qualité (`07_choix_technologiques.md`) et le registre des risques prévoient la région **France Central**, proche des utilisateurs et dans l'Union européenne.

Au déploiement de la V1, la politique Azure de l'abonnement étudiant (`sys.regionrestriction`) n'autorise que cinq régions : Spain Central, Poland Central, Switzerland North, Denmark East et Belgium Central. Toute création en France Central est refusée.

## Décision

Toutes les ressources Azure de Moozo sont créées en **Belgium Central**. La base MongoDB Atlas (offre M0) est hébergée sur Azure **Europe West** (Pays-Bas), la région la plus proche qui propose cette offre.

## Justification

- **Contrainte de l'abonnement :** France Central est refusée ; le choix se limite aux cinq régions autorisées.
- **Proximité :** Belgium Central est la région autorisée la plus proche de la France, donc la latence la plus faible.
- **Services disponibles :** elle propose tous les services utilisés (Container Apps, Container Registry, Key Vault, Storage, Log Analytics).
- **Localisation des données :** la Belgique et les Pays-Bas sont dans l'Union européenne ; le RGPD s'applique de la même façon.
- **Hors de l'UE exclue :** Switzerland North est hors de l'Union européenne.

## Alternatives considérées

| Option | Avantages | Inconvénients |
|---|---|---|
| **France Central** | Prévue dans le Plan Qualité ; données en France | Refusée par la politique de l'abonnement |
| **Belgium Central** (retenu) | La plus proche des régions autorisées ; UE ; tous les services disponibles | Écart avec la documentation à corriger |
| **Spain Central, Poland Central, Denmark East** | Autorisées ; UE | Plus éloignées |
| **Switzerland North** | Autorisée ; proche | Hors de l'Union européenne |

## Conséquences

- Documents mis à jour : `07_choix_technologiques.md` (encadré « Changement de plan »), `risk_management/01_technique.md` (RT-08).
- Un seul environnement Container Apps est autorisé par région sur l'abonnement.
- Si un autre abonnement ou une exemption de la politique est obtenu, un retour en France Central demande de recréer les ressources avec Terraform.
