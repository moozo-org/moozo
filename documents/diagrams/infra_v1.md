# Infrastructure V1 — ce qui est déployé

État de l'environnement de développement en décembre 2026 : tout est décrit en Terraform dans le dépôt `infra` (racines `shared/` et `dev/`) et déployé dans la région **Belgium Central**. Correspond à l'état « V0 complète » du plan de déploiement, sans la CI/CD.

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

## Composants

| Composant | Rôle |
|---|---|
| Container Apps (`ca-moozo-api-dev`) | Héberge l'API Go, exposée en HTTPS public, CORS limité au front |
| Site statique Storage (`stmoozoweb89vb`) | Sert le front React ; Static Web Apps n'existe dans aucune région autorisée par la politique de l'abonnement |
| Container Registry (`crmoozoshared89vb`) | Stocke les images de l'API ; compte administrateur désactivé |
| Identité managée (`id-moozo-api-dev`) | Permet à l'API de lire le Key Vault, de tirer les images et d'écrire les photos, sans mot de passe |
| Key Vault (`kv-moozo-dev-89vb`) | Garde la chaîne de connexion MongoDB |
| Stockage photos (`stmoozodata89vb`) | Conteneurs privés `photos` et `floorplans`, HTTPS et TLS 1.2 obligatoires, passage en tier Cool à 30 jours, suppression réversible 7 jours |
| MongoDB Atlas M0 | Base de données gratuite en Europe West (Pays-Bas), sans sauvegarde, ouverte à toutes les adresses IP (connexion toujours en TLS) |
| Log Analytics (`law-moozo-dev`) | Logs de l'environnement Container Apps, conservés 30 jours, plafond de 0,15 Go par jour |
| Budget | 10 USD par mois sur l'abonnement, alertes par e-mail |
| État Terraform (`stmoozoshared89vb`) | État partagé, authentification Entra ID, versioning |

## Ce qui change par rapport à la version précédente

Première version déployée de façon reproductible : l'infrastructure montée à la main en octobre (V0 rapide) est remplacée par du Terraform. L'environnement `dev` a été détruit puis reconstruit entièrement pour le prouver. Les déploiements de l'API et du front se font encore depuis un poste, avec `scripts/deploy-api.sh` et `scripts/deploy-web.sh`.

Pas encore en place dans cette version : le microservice IA, la clé Brevo (prévue dans le Terraform comme variable facultative, mais pas renseignée : le Key Vault ne contient que la chaîne MongoDB), le paiement Stripe, les alertes et l'en-tête HSTS (impossible sur le site statique d'un compte de stockage).
