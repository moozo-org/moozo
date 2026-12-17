# Architecture technique cible (version finale)

Cible du 30/06/2027, en région Belgium Central. L'Application Gateway, le WAF, le VNet et les private endpoints ne sont ajoutés que si le pentest ou une exigence de conformité le justifie ([décision technique 10](../deliverables_register/technical_decisions/decision_10_v1-scope.md)). Ce qui est déployé en V1 est décrit dans `07_choix_technologiques.md`.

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
