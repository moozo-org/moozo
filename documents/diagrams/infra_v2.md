# Infrastructure V2

```mermaid
flowchart TD
    user["Navigateur · app mobile"]
    dns["Registrar - DNS<br/>www · api"]
    gh["GitHub Actions<br/>connexion OIDC · aucun secret Azure"]

    subgraph shared["rg-moozo-shared"]
        state["État Terraform"]
        acr["Container Registry"]
    end

    subgraph envs["rg-moozo-dev et rg-moozo-prod · Belgium Central · même code Terraform"]
        web["Front statique Storage<br/>HTTPS"]
        subgraph cae["Container Apps Environment"]
            api["API Go<br/>ingress public HTTPS"]
            ia["Microservice IA Python<br/>ingress interne · désactivé pour les vrais utilisateurs"]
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

    atlas["MongoDB Atlas · Pays-Bas<br/>dev M0 · prod Flex avec sauvegarde"]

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
    api -->|HTTPS interne| ia
    api -->|TLS| atlas
    api --> brevo
    stripe -->|webhook| api
    api -.-> ai
    ia -.-> ai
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
    class api,ia app
    class state,acr,id,kv,blob,atlas private
    class law,ai,alert obsc
```
