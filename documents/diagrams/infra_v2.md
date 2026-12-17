# Infrastructure V2 — cible de production (février 2027)

Cible de la livraison du 28 février 2027 d'après le plan de déploiement Azure (jalon « V1 » de ce plan). Elle part de la [V1](infra_v1.md) déployée et ajoute la chaîne de déploiement automatique, un environnement de production, l'e-mail, le paiement, la supervision et des sauvegardes testées.

```mermaid
flowchart TD
    user["Navigateur · app mobile"]
    dns["Registrar - DNS<br/>www · api"]
    gh["GitHub Actions<br/>connexion OIDC · aucun secret Azure"]

    subgraph shared["rg-moozo-shared"]
        state["État Terraform"]
        acr["Container Registry"]
    end

    subgraph envs["rg-moozo-dev et rg-moozo-prod · même code Terraform"]
        web["Front statique"]
        subgraph cae["Container Apps Environment"]
            api["API Go"]
        end
        id["Identité managée"]
        kv["Key Vault<br/>MongoDB · Brevo · Stripe"]
        blob["Stockage photos<br/>versioning · suppression réversible"]
    end

    subgraph obs["Supervision"]
        law["Log Analytics"]
        ai["Application Insights"]
        alert["Alertes<br/>5xx · temps de réponse"]
    end

    atlas["MongoDB Atlas<br/>dev M0 · prod payant avec sauvegarde"]

    subgraph ext["Intégrations externes"]
        brevo["Brevo<br/>email"]
        stripe["Stripe<br/>paiements · webhook signé"]
    end

    gh -->|plan puis apply| envs
    gh -->|image| acr
    gh -->|publication| web
    user --> dns
    dns --> web
    dns --> api
    acr --> api
    api --- id
    id --> kv
    id --> blob
    api --> atlas
    api --> brevo
    stripe -->|webhook| api
    api -.-> ai
    ai --> law
    law --> alert

    style shared fill:#ffffff,stroke:#8a7a72,stroke-dasharray:6 4
    style envs fill:#ffffff,stroke:#8a7a72,stroke-dasharray:6 4
    style cae fill:#f5fbf8,stroke:#2f9e73,stroke-dasharray:6 4
    style obs fill:#ffffff,stroke:#3b8be0,stroke-dasharray:6 4
    style ext fill:#ffffff,stroke:#8a7a72,stroke-dasharray:6 4

    classDef public fill:#f1ede4,stroke:#8a7a72,color:#2b2420
    classDef ci fill:#fbe9e3,stroke:#d9644a,color:#2b2420
    classDef app fill:#e2f4ec,stroke:#2f9e73,color:#0d4a33
    classDef private fill:#ecebfa,stroke:#5b4fc4,color:#2a2470
    classDef obsc fill:#e3eefa,stroke:#3b8be0,color:#1b3a63
    class user,dns,web,brevo,stripe public
    class gh ci
    class api app
    class state,acr,id,kv,blob,atlas private
    class law,ai,alert obsc
```

## Composants

| Composant | Rôle |
|---|---|
| GitHub Actions + OIDC | Un commit sur `develop` part en ligne sans intervention ; une PR sur `infra` affiche le `terraform plan`, appliqué au merge ; aucun secret Azure stocké dans GitHub |
| Environnements `dev` et `prod` | Même code Terraform, variables différentes ; la production demande une approbation manuelle |
| Atlas payant (prod) | Base de production séparée, avec sauvegarde automatique |
| Brevo | E-mails transactionnels (codes, invitations RSVP) ; clé API dans le Key Vault |
| Stripe | Paiement des prestations ; webhook avec vérification de signature |
| Application Insights + alertes | Erreurs 5xx, temps de réponse dégradé, notification par e-mail |
| Sauvegardes | Atlas, versioning des photos, suppression réversible des secrets ; restauration testée et procédure écrite |
| Azure Policy | Blobs publics refusés, tags obligatoires, régions autorisées |
| Domaine | `www` pour le front, `api` pour l'API |

## Ce qui change par rapport à la V1

- Les déploiements passent par GitHub Actions au lieu des scripts lancés depuis un poste.
- Un environnement de production apparaît à côté du `dev`, avec sa propre base et son propre domaine.
- Brevo, Stripe et Application Insights sont ajoutés ; les nouveaux secrets vont dans le Key Vault.
- Les sauvegardes sont mises en place et une restauration est testée.
- La reconnaissance faciale reste désactivée pour les utilisateurs réels, en attendant les mesures RGPD de la version finale.
