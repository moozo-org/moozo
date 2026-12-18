# Infrastructure V1

```mermaid
flowchart TD
    dev["Développeur<br/>Terraform · scripts de déploiement"]
    user["Navigateur"]

    subgraph shared["rg-moozo-shared"]
        state["Stockage de l'état Terraform<br/>stmoozoshared89vb · versioning"]
        acr["Azure Container Registry<br/>crmoozoshared89vb · Basic"]
    end

    subgraph rgdev["rg-moozo-dev · Belgium Central"]
        web["Site statique Storage<br/>stmoozoweb89vb · front React"]
        subgraph cae["Container Apps Environment · cae-moozo-dev"]
            api["API Go<br/>ca-moozo-api-dev · ingress public HTTPS · 0 à 2 réplicas"]
        end
        id["Identité managée<br/>id-moozo-api-dev"]
        kv["Key Vault<br/>kv-moozo-dev-89vb · secret mongodb-uri"]
        blob["Stockage photos<br/>stmoozodata89vb · photos · floorplans<br/>Cool à 30 jours · suppression réversible 7 jours"]
        law["Log Analytics<br/>law-moozo-dev · 30 jours · 0,15 Go par jour"]
    end

    atlas["MongoDB Atlas<br/>M0 gratuit · Europe West (Pays-Bas)<br/>accès ouvert 0.0.0.0/0 · sans sauvegarde"]
    budget["Budget d'abonnement<br/>10 USD · alertes 50/80/100 %"]

    dev --> state
    dev --> acr
    dev --> web
    user -->|HTTPS · TLS 1.2| web
    user -->|HTTPS · CORS front| api
    user -->|HTTPS · CORS front| blob
    acr -->|image| api
    api --- id
    id -->|lecture des secrets| kv
    id -->|pull des images| acr
    id -->|lecture/écriture| blob
    api -->|TLS| atlas
    cae -.->|logs| law

    style shared fill:#ffffff,stroke:#8a7a72,stroke-dasharray:6 4
    style rgdev fill:#ffffff,stroke:#8a7a72,stroke-dasharray:6 4
    style cae fill:#f5fbf8,stroke:#2f9e73,stroke-dasharray:6 4

    classDef public fill:#f1ede4,stroke:#8a7a72,color:#2b2420
    classDef app fill:#e2f4ec,stroke:#2f9e73,color:#0d4a33
    classDef private fill:#ecebfa,stroke:#5b4fc4,color:#2a2470
    classDef obs fill:#e3eefa,stroke:#3b8be0,color:#1b3a63
    class dev,user,web,budget public
    class api app
    class state,acr,id,kv,blob,atlas private
    class law obs
```
