# Stockage hot, warm et cold conforme

Guide court pour comprendre où ranger les données de Moozo selon leur fraîcheur, sans sortir du RGPD. Complète [conformite_rgpd_et_risques.md](conformite_rgpd_et_risques.md).

## Les trois niveaux

| Niveau | Idée | Accès | Coût |
|---|---|---|---|
| **Hot** (chaud) | Données utilisées tous les jours | Immédiat | Stockage cher, lecture bon marché |
| **Warm** (tiède) | Données consultées de temps en temps | Immédiat | Stockage moins cher, lecture plus chère |
| **Cold** (froid) | Données gardées « au cas où » ou par obligation | Lent (de quelques minutes à quelques heures) | Stockage très bon marché, lecture chère |

Plus une donnée est froide, moins elle coûte à garder, mais plus elle est lente et chère à relire.

## Correspondance dans Azure et Atlas

| Service | Hot | Warm | Cold |
|---|---|---|---|
| Blob Storage | Tier **Hot** | Tier **Cool** (30 jours minimum) | Tier **Cold** (90 jours minimum) et **Archive** (180 jours minimum, hors ligne, réhydratation en heures) |
| MongoDB Atlas | Le cluster lui-même | — | Sauvegardes : **aucune sur M0** ; snapshots sur Flex ; sauvegardes paramétrables et restauration à un instant précis à partir de M10 |
| Log Analytics | Rétention interactive (30 jours chez nous, 31 jours inclus sans frais) | — | Rétention longue (archive), jusqu’à 12 ans |

Outils utiles :

- **Gestion du cycle de vie (lifecycle management)** : règles qui déplacent ou suppriment automatiquement les blobs selon leur âge. C’est ce qui applique les durées de conservation sans intervention.
- **Suppression réversible (soft delete)** : un blob effacé reste récupérable pendant N jours (7 chez nous). Protège des erreurs, mais retarde l’effacement réel.
- **Immutabilité (WORM)** : un blob ne peut plus être modifié ni supprimé pendant une durée fixée. **À ne pas utiliser sur des données personnelles**, car elle empêche l’effacement demandé par un utilisateur, sauf obligation légale de conservation.

## Les données de Moozo

| Donnée | Niveau | Durée (proposée) | En place aujourd’hui |
|---|---|---|---|
| Selfie de l’invité | Aucun (jamais stocké) | Supprimé dès que l’empreinte est calculée | IA non déployée |
| Empreinte faciale (vecteur) | Hot uniquement | Fin de l’événement, 30 jours au plus | IA non déployée |
| Photos d’événement | Hot, puis Cool | Hot pendant l’événement et 30 jours, Cool jusqu’à 6 mois après, puis suppression | Passage en Cool à 30 jours ; suppression à ajouter |
| Plans de salle | Hot, puis Cool | Comme les photos | Comme les photos |
| Comptes, événements, invités | Hot (base) | Compte inactif 3 ans, invités 6 mois après l’événement | Pas de purge automatique |
| Sessions, codes de vérification | Hot (base) | 7 jours, 15 à 30 minutes | Index TTL en place |
| Journaux | Hot | 30 jours | 30 jours |
| Sauvegardes de la base | Cold | Courte (quelques jours à quelques semaines) | Aucune (M0) |

## Les règles RGPD à respecter

- **Minimisation** : ne stocker que ce qui sert. Le froid n’est pas une excuse pour tout garder.
- **Durée limitée** : chaque donnée a une durée, appliquée automatiquement (cycle de vie Blob, index TTL), pas à la main.
- **Effacement partout** : une suppression doit atteindre les copies. Les sauvegardes peuvent être gardées si leur durée est courte et connue, et si une donnée restaurée qui devait être effacée l’est à nouveau.
- **Localisation UE** : toutes les copies, sauvegardes comprises, restent dans l’UE (Belgium Central, Atlas Europe West).
- **Biométrie** : jamais en Cool, Cold ou Archive, jamais dans une sauvegarde longue. Elle vit en Hot et disparaît à la fin de l’événement.

## Check-list

- [ ] Chaque type de donnée a un niveau et une durée validés.
- [ ] Une règle de cycle de vie supprime les photos à la fin de leur durée.
- [ ] La base a des sauvegardes (Flex ou M10) et une restauration a été testée.
- [ ] La durée des sauvegardes est écrite et compatible avec l’effacement.
- [ ] Aucune immutabilité sur des données personnelles.
- [ ] Aucune donnée biométrique hors du niveau Hot.
- [ ] Toutes les copies sont dans l’UE.
- [ ] Les journaux ne contiennent pas de données personnelles inutiles.

## Pour aller plus loin

- Microsoft : [niveaux d’accès des blobs (Hot, Cool, Cold, Archive)](https://learn.microsoft.com/azure/storage/blobs/access-tiers-overview)
- Microsoft : [gestion du cycle de vie du stockage Blob](https://learn.microsoft.com/azure/storage/blobs/lifecycle-management-overview)
- CNIL : [les durées de conservation des données](https://www.cnil.fr/fr/passer-laction/les-durees-de-conservation-des-donnees)
