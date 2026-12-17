# Infrastructure version finale — cible durcie (juin 2027)

Cible de la version finale du 30 juin 2027, d'après le [schéma d'architecture technique](technical_architecture.md), le Plan Qualité (`07_choix_technologiques.md`) et le plan de déploiement Azure. Elle part de la [V2](infra_v2.md). Le réseau privé (VNet, private endpoints, Application Gateway) n'est ajouté que si le second pentest ou une exigence de conformité le justifie ; la décision sera écrite.

```mermaid
flowchart TD
    web["Front web - React TS"]
    mobile["App mobile - Flutter"]
    dns["Registrar - DNS"]

    host["Hébergement du front<br/>Static Web Apps ou Front Door · HSTS"]

    dns --> host
    host --> web
    web --> gw
    mobile --> gw
    dns --> gw

    gw["Application Gateway + WAF · conditionnel<br/>TLS · OWASP · seule entrée publique"]

    subgraph vnet["VNet privé Azure · Belgium Central · conditionnel"]
        subgraph apps["Subnet apps"]
            api["API Go - Ogen"]
            ia["Microservice IA Python<br/>reconnaissance faciale · interne"]
            api --> ia
        end
        subgraph pe["Subnet private endpoints"]
            pemongo["PE MongoDB"]
            peblob["PE Blob Storage"]
            pekv["PE Key Vault"]
        end
    end

    gw --> api
    api --> pemongo
    api --> peblob
    api --> pekv

    mongo["MongoDB Atlas · Pays-Bas<br/>M10 ou plus pour le private endpoint"]
    blob["Blob Storage<br/>photos · vecteurs chiffrés par clé client<br/>(ou Atlas M10, à décider)"]
    kv["Key Vault<br/>secrets · clé client"]
    pemongo --> mongo
    peblob --> blob
    pekv --> kv

    monitor["Azure Monitor · Log Analytics<br/>App Insights · règles de détection"]
    defender["Defender for Cloud"]
    slack["Slack - alertes"]
    api -.-> monitor
    ia -.-> monitor
    defender -.-> monitor
    monitor --> slack

    subgraph ext["Intégrations externes"]
        comm["Brevo<br/>email"]
        stripe["Stripe - paiements"]
    end
    api --> comm
    api --> stripe
    comm ~~~ stripe

    style vnet fill:#ffffff,stroke:#8a7a72,stroke-dasharray:6 4
    style apps fill:#f5fbf8,stroke:#2f9e73,stroke-dasharray:6 4
    style pe fill:#f7f6fd,stroke:#5b4fc4,stroke-dasharray:6 4
    style ext fill:#ffffff,stroke:#8a7a72,stroke-dasharray:6 4

    classDef public fill:#f1ede4,stroke:#8a7a72,color:#2b2420
    classDef gateway fill:#fbe9e3,stroke:#d9644a,color:#2b2420
    classDef app fill:#e2f4ec,stroke:#2f9e73,color:#0d4a33
    classDef private fill:#ecebfa,stroke:#5b4fc4,color:#2a2470
    classDef obs fill:#e3eefa,stroke:#3b8be0,color:#1b3a63
    class web,mobile,dns,host,slack,comm,stripe public
    class gw gateway
    class api,ia app
    class pemongo,peblob,pekv,mongo,blob,kv private
    class monitor,defender obs
```

## Composants

| Composant | Rôle |
|---|---|
| Application Gateway + WAF | Seule entrée publique : termine le TLS, filtre les attaques courantes (OWASP), route vers l'API |
| VNet privé | Subnet des applications et subnet des private endpoints ; aucun autre service n'a d'adresse publique |
| Private endpoints | Accès privé à MongoDB, au stockage et au Key Vault, sans passer par Internet ; le private endpoint Atlas demande un cluster M10 ou plus |
| Hébergement du front | Static Web Apps ou Front Door, pour le domaine et l'en-tête HSTS |
| Microservice IA Python | Reconnaissance faciale, appelé seulement par l'API, activé avec consentement explicite |
| Clé gérée par le client | Chiffre les vecteurs biométriques (Blob chiffré par notre clé, ou Atlas M10 : décision à prendre en mars avec l'IA) ; purge automatique à la fin de l'événement |
| Defender for Cloud | Recommandations de sécurité traitées ou refusées par écrit |
| Règles de détection | Cinq règles KQL (authentification, coffre, 5xx, blob, rôles), vérifiées avec le pentest |
| Déploiement progressif | Révisions 10 % → 50 % → 100 %, avec retour arrière |

## Ce qui change par rapport à la V2

- La reconnaissance faciale est activée, après l'analyse d'impact RGPD, avec consentement, minimisation et effacement testé.
- La sécurité est renforcée : Defender for Cloud, MFA pour tous, revue des rôles, rotation des secrets, règles de détection.
- La chaîne de déploiement mûrit : déploiement progressif, analyse des images et du Terraform dans la CI.
- Le réseau devient privé derrière une Application Gateway avec WAF, si le second pentest le justifie.
