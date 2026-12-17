# Infrastructure V2 — production (février 2027), puis V2.5

Cible de la livraison du 7 février 2027 (fin du Sprint 2), d'après le plan de déploiement Azure (jalon « V1 » de ce plan). La V2.5 (fin du Sprint 3) garde la même architecture et y ajoute le durcissement gratuit : c'est la dernière version du projet. Elle part de la [V1](infra_v1.md) déployée et ajoute la chaîne de déploiement automatique, un environnement de production, l'e-mail, le paiement, la supervision et des sauvegardes testées.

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

## Composants

| Composant | Rôle |
|---|---|
| GitHub Actions + OIDC | Un commit sur `develop` part en ligne sans intervention ; une PR sur `infra` affiche le `terraform plan`, appliqué au merge ; aucun secret Azure stocké dans GitHub |
| Environnements `dev` et `prod` | Même code Terraform, variables différentes ; la production demande une approbation manuelle |
| Atlas Flex (prod) | Base de production séparée, avec sauvegarde automatique ; le dev reste en M0 |
| Microservice IA | Déployé dans Container Apps avec un ingress interne, appelé seulement par l'API en HTTPS ; la reconnaissance faciale reste désactivée pour les vrais utilisateurs |
| Front | Toujours servi par le site statique Storage ; l'en-tête HSTS demande de passer par Front Door ou Static Web Apps |
| Brevo | E-mails transactionnels (codes, invitations RSVP) ; clé API dans le Key Vault |
| Stripe | Paiement des prestations ; webhook avec vérification de signature |
| Application Insights + alertes | Erreurs 5xx, temps de réponse dégradé, notification par e-mail |
| Sauvegardes | Atlas, versioning des photos, suppression réversible des secrets ; restauration testée et procédure écrite |
| Azure Policy | Blobs publics refusés, tags obligatoires, régions autorisées |
| Domaine | `www` pour le front, `api` pour l'API |

## Ce qui change par rapport à la V1

- Les déploiements passent par GitHub Actions au lieu des scripts lancés depuis un poste.
- Un environnement de production apparaît à côté du `dev`, avec sa propre base et son propre domaine.
- Le microservice IA est déployé, en interne seulement.
- Brevo, Stripe et Application Insights sont ajoutés ; les nouveaux secrets vont dans le Key Vault.
- Les sauvegardes sont mises en place et une restauration est testée.
- La reconnaissance faciale n'est montrée qu'en démonstration, sur nos propres visages avec consentement.

## V2.5 (fin du Sprint 3, dernière version du projet)

Même schéma, sans brique payante en plus :

- Biométrie conforme : AIPD, consentement explicite, purge automatique des selfies et des vecteurs, vecteurs dans un Blob chiffré par une clé gérée par le client (Key Vault).
- Suppression des données appliquée (règles de conservation) et procédure d'effacement testée.
- Alertes complètes avec Application Insights (5xx, temps de réponse) et règles de détection KQL validées avec le pentest de Kesavan.
- En-tête HSTS sur l'API (ajouté par le backend).
- Defender for Cloud (niveau gratuit), MFA pour tous, revue des rôles, rotation d'un secret.
- Déploiement progressif avec retour arrière.
