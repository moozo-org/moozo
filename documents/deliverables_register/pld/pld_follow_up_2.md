# MOOZO

## Project Log Document

### Sprint 2 (09/10/2026 → 07/02/2027)

**18/12/2026**

Grégoire Vaillant – Paul Decauchy – Serge Gaba – Pierre-Alexis Thiebot – Mehdi Bouydarne – Kesavan Nagendran

## Descriptif du document

| Titre | Project Log Document |
| ---| --- |
| Objet | Résumé de la répartition des tâches et de l'avancement du sprint |
| Auteurs | Grégoire Vaillant – Paul – Serge – Pierre-Alexis Thiebot – Mehdi Bouydarne – Kesavan |
| Responsable | Grégoire Vaillant |
| E-mail | [gregoire.vaillant@epitech.eu](mailto:gregoire.vaillant@epitech.eu) |
| Mots-clés | Project Log Document, PLD |
| Date de mise à jour | 18/12/2026 |
| Version du modèle | 1.0 |

## Tableau des révisions

| Date | Version | Auteurs | Section(s) | Commentaires |
| ---| ---| ---| ---| --- |
| 18/12/2026 | 1.0 | Grégoire Vaillant | Toutes | Première version (Follow up 2) |

## Résumé

Le Sprint 2 (09/10/2026 → 07/02/2027) porte le MVP prévu en février 2027. Ce PLD couvre les 149 tâches du sprint, état au 18/12/2026 : 47 terminées, 21 en revue, 12 en cours et 69 à faire, dont 35 dont le début était prévu avant le 18/12/2026. L’authentification est le chantier le plus avancé : côté back, inscription, vérification par code, connexion, déconnexion, garde de rôle et API de mot de passe sont terminées ; côté web, inscription, vérification, connexion et routage sont terminés, et les écrans de mot de passe, de déconnexion et d’inscription prestataire sont en cours ; côté mobile, quatre écrans d’authentification sont en revue. L’infrastructure V1 en Terraform est en revue (PR #3 à #7), SonarQube est en place avec la CI des dépôts back, web, documentation et IA, et le document de conformité légale (T-LAW) est rédigé. Côté IA, l’architecture, le choix de YuNet + SFace, l’init de l’API Python et la détection faciale sont terminés, et les endpoints de reconnaissance faciale sont en revue. Côté back, le middleware d’auth, le modèle Service, le middleware invité, la documentation OpenAPI et le seed de démo sont terminés (le modèle Event est en cours) ; les endpoints Événements et Services, l’espace invités, les photos et la phase V2 de l’infrastructure restent à faire.

## Tableau de bord – Résumé par membre

| Membre | Nb tâches | Terminées | En cours | À faire | Bloquées | % Avancement |
| ---| ---| ---| ---| ---| ---| --- |
| Grégoire Vaillant | 43 | 23 | 7 | 13 | 0 | 63 % |
| Paul Decauchy | 35 | 15 | 3 | 17 | 0 | 47 % |
| Serge Gaba | 25 | 0 | 6 | 19 | 0 | 20 % |
| Pierre-Alexis Thiebot | 10 | 4 | 6 | 0 | 0 | 90 % |
| Mehdi Bouydarne | 26 | 5 | 8 | 13 | 0 | 47 % |
| Kesavan Nagendran | 10 | 0 | 3 | 7 | 0 | 19 % |
| TOTAL | 149 | 47 | 33 | 69 | 0 | 48 % |

En cours inclut les tâches en revue. Bloquées : ClickUp n’a pas de statut « bloqué ».

## Tableau des cartes

| Membre | Cartes |
| ---| --- |
| Grégoire Vaillant | 1.1 – Comprendre SonarQube et choisir l’hébergement<br>1.2 – Créer l’instance SonarQube et les projets<br>1.3 – Quality gate et règles d’analyse<br>1.4 – Intégration CI backend Go<br>1.5 – Intégration CI frontend web<br>1.6 – Intégration CI mobile Flutter<br>1.7 – Quality gate obligatoire avant merge<br>1.8 – Documentation SonarQube et prise en main équipe<br>1.9 – Intégration CI moozo documentation<br>1.10 – Intégration CI IA Python<br>1.11 – Intégration CI INFRA<br>1.12 – Fix first SonarQube analysis (frontend-web)<br>1.13 – Fix sonar feedback and start coverage front<br>1.14 – Register screen (web)<br>1.15 – Verify code screen (web)<br>1.16 – Login screen (web)<br>1.17 – Routing<br>1.18 – Logout (web)<br>1.19 – Forgot password screen (web)<br>1.20 – Reset password screen (web)<br>1.21 – Change password screen (web)<br>1.22 – Register provider screen<br>1.23 – Auth API client (web)<br>1.24 – Auth e2e tests (web)<br>1.25 – Multilangue i18n<br>1.26 – Clean routing<br>1.27 – Clean start<br>1.28 – Multiple fixes after merge<br>1.29 – Guest access page<br>1.30 – Guest layout<br>1.31 – Guest home<br>1.32 – Guests list page<br>1.33 – Seating plan view<br>1.34 – Photo gallery<br>1.35 – Photo upload<br>1.36 – My photos page<br>1.37 – Faire les meeting minutes 09 10<br>1.38 – Préparer le ClickUp pour la suite<br>1.39 – Expliquer les technical decisions Jira vers ClickUp<br>1.40 – Organiser le meeting du 23/10/2026<br>1.41 – Meeting minutes du 23/10/2026<br>1.42 – Add technical decision api type<br>1.43 – Change meeting minutes format |
| Paul | 2.1 – Register API<br>2.2 – Email verification code<br>2.3 – Login API<br>2.4 – Logout API<br>2.5 – Role guard<br>2.6 – Forgot password API<br>2.7 – Reset password API<br>2.8 – Change password API<br>2.9 – Database seeding<br>2.10 – Auth integration tests<br>2.11 – Auth middleware<br>2.12 – Api design<br>2.13 – Event model<br>2.14 – Create event API<br>2.15 – List events API<br>2.16 – Get event API<br>2.17 – Update event API<br>2.18 – Delete event API<br>2.19 – Link service to event<br>2.20 – OpenAPI docs<br>2.21 – Demo seed<br>2.22 – Service model<br>2.23 – Service CRUD API<br>2.24 – Service soft delete<br>2.25 – Service validation status<br>2.26 – Pause service<br>2.27 – Services seed and docs<br>2.28 – Guest access token<br>2.29 – Guest verify API<br>2.30 – Guest middleware<br>2.31 – Guests list API<br>2.32 – Seating plan API<br>2.33 – Photo upload API<br>2.34 – Photo storage<br>2.35 – Gallery API |
| Serge | 3.1 – Register screen (mobile)<br>3.2 – Verify code screen (mobile)<br>3.3 – Login screen (mobile)<br>3.4 – Forgot password screen (mobile)<br>3.5 – Logout (mobile)<br>3.6 – Auth API client (mobile)<br>3.7 – Reset password screen (mobile)<br>3.8 – Change password screen (mobile)<br>3.9 – Navigation guards<br>3.10 – Role redirect<br>3.11 – Auth widget tests<br>3.12 – Atomic components<br>3.13 – Events API client<br>3.14 – Events list screen<br>3.15 – Event detail screen<br>3.16 – Create event form<br>3.17 – Edit event form<br>3.18 – Delete event<br>3.19 – Event services section<br>3.20 – Services API client<br>3.21 – Services list screen<br>3.22 – Service detail screen<br>3.23 – Create service form<br>3.24 – Edit and delete service<br>3.25 – Attach service to event |
| Pierre-Alexis Thiebot | 4.1 – Init Python api<br>4.2 – Design de l’architecture<br>4.3 – Recherche sur YuNet + SFace pour la face recognition<br>4.4 – Consultation des photos où j’apparais<br>4.5 – Détection et embeding facial avec YNet et SFace<br>4.6 – Appel à POST /api/guest/events/{eventId}/face<br>4.7 – Identification des invités à chaque upload de photo<br>4.8 – GET /api/guest/events/{eventId}/photos?filter=tagged<br>4.9 – Écran d’enregistrement du visage<br>4.10 – Bouton « photo où j’apparais » dans la galerie des photos |
| Mehdi Bouydarne | 5.1 – Créer le socle Terraform partagé (état distant, registre ACR)<br>5.2 – Préparer les variables Terraform et le modèle de secrets locaux<br>5.3 – Gérer les secrets avec Key Vault et des identités managées<br>5.4 – Déployer Atlas, le stockage photos, le Key Vault, Log Analytics et le budget en Terraform<br>5.5 – Construire l’image de l’API et la déployer sur Container Apps<br>5.6 – Publier le front sur un site statique Storage<br>5.7 – Rédiger le README du dépôt infra<br>5.8 – Vérifier la destruction et la reconstruction du dev<br>5.9 – Aligner la documentation sur l’infrastructure V1<br>5.10 – Ajouter les schémas d’infrastructure V1, V2 et VFinale<br>5.11 – Mettre à jour la décision technique 04 (Brevo)<br>5.12 – Rédiger le document de conformité légale (T-LAW)<br>5.13 – Meeting minutes du 04/12/2026<br>5.14 – Mettre en place la base de prod avec sauvegardes et tester une restauration<br>5.15 – Construire et pousser les images en CI (GitHub Actions, OIDC)<br>5.16 – Protéger les branches<br>5.17 – Déployer automatiquement le dev depuis develop<br>5.18 – Déployer le microservice IA en interne<br>5.19 – Structurer les logs<br>5.20 – Créer l’environnement de prod avec approbation manuelle<br>5.21 – Écrire la procédure de retour arrière<br>5.22 – Mettre en place les healthchecks<br>5.23 – Créer le tableau de bord de supervision<br>5.24 – Mettre en place les alertes de base<br>5.25 – Geler la version de démo<br>5.26 – Répéter la démo |
| Kesavan | 6.1 – Auth security review<br>6.2 – Rate limiting check<br>6.3 – IAM update<br>6.4 – Cookie and CSRF check<br>6.5 – Secrets rotation review<br>6.6 – Dependency scanning CI<br>6.7 – OWASP API audit<br>6.8 – Upload security audit<br>6.9 – GDPR biometric review<br>6.10 – GDPR register |

## Cartes de nos stories

« En tant que » et « Je veux » sont repris tels quels du cahier des charges (user stories) ou du plan qualité ; quand aucun des deux ne couvre la tâche, la carte l’indique et « En tant que » donne le rôle défini dans le plan qualité.

### Grégoire Vaillant

| 1.1 Comprendre SonarQube et choisir l’hébergement |  |
| ---| --- |
| En tant que : | PO / Développeur full stack |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : SonarQube. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Grégoire Vaillant |

| 1.2 Créer l’instance SonarQube et les projets |  |
| ---| --- |
| En tant que : | PO / Développeur full stack |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : SonarQube. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Grégoire Vaillant |

| 1.3 Quality gate et règles d’analyse |  |
| ---| --- |
| En tant que : | PO / Développeur full stack |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : SonarQube. Définir la quality gate à partir du plan qualité : couverture minimale 80 % back Go, 65 % front React, 65 % IA Python ; réf. : quality_plan_v1.0 – Couverture de code (par périmètre). |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 3 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Grégoire Vaillant |

| 1.4 Intégration CI backend Go |  |
| ---| --- |
| En tant que : | PO / Développeur full stack |
| Je veux : | « GitHub Actions est utilisé pour automatiser la CI/CD du projet. Il permet de lancer les tests, vérifier le formatage, construire les images Docker et déclencher les déploiements vers les environnements prévus. » |
| Description : | Projet : SonarQube. Source : plan qualité, choix technologiques. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Grégoire Vaillant |

| 1.5 Intégration CI frontend web |  |
| ---| --- |
| En tant que : | PO / Développeur full stack |
| Je veux : | « GitHub Actions est utilisé pour automatiser la CI/CD du projet. Il permet de lancer les tests, vérifier le formatage, construire les images Docker et déclencher les déploiements vers les environnements prévus. » |
| Description : | Projet : SonarQube. Ajouter sonar-project.properties au dépôt frontend-web (sources src, exclusion du rendu purement visuel) ; le dépôt n’a pas encore de workflow CI ni de runner de tests : créer d’abord l’analyse seule, sans couverture ; ajouter la couverture (lcov via sonar.javascript.lcov.reportPaths) dès que les tests unitaires existent ; brancher l’analyse sur le workflow créé par les tâches CI lint et CI tests ; token et URL via les secrets GitHub. Source : plan qualité, choix technologiques. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Grégoire Vaillant |

| 1.6 Intégration CI mobile Flutter |  |
| ---| --- |
| En tant que : | PO / Développeur full stack |
| Je veux : | « GitHub Actions est utilisé pour automatiser la CI/CD du projet. Il permet de lancer les tests, vérifier le formatage, construire les images Docker et déclencher les déploiements vers les environnements prévus. » |
| Description : | Projet : SonarQube. Source : plan qualité, choix technologiques. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 5 h |
| État d'avancement : | 90 % (En revue) |
| Responsable : | Grégoire Vaillant |

| 1.7 Quality gate obligatoire avant merge |  |
| ---| --- |
| En tant que : | PO / Développeur full stack |
| Je veux : | « Aucun merge n’est autorisé si la CI échoue. » |
| Description : | Projet : SonarQube. Afficher le résultat de la quality gate directement sur chaque pull request ; ajouter le check SonarQube aux required status checks de la protection de branche, avec lint et tests ; documenter la procédure pour débloquer un cas légitime (faux positif, exclusion justifiée). Source : plan qualité, choix technologiques. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 2 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Grégoire Vaillant |

| 1.8 Documentation SonarQube et prise en main équipe |  |
| ---| --- |
| En tant que : | PO / Développeur full stack |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : SonarQube. Guide court dans le README des dépôts : lancer l’analyse en local, lire un rapport, corriger ou marquer une issue. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 3 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Grégoire Vaillant |

| 1.9 Intégration CI moozo documentation |  |
| ---| --- |
| En tant que : | PO / Développeur full stack |
| Je veux : | « Les modifications passent par une pull request vers `main`, ce qui assure le versioning et la relecture. » |
| Description : | Projet : SonarQube. Source : plan qualité, outils. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Grégoire Vaillant |

| 1.10 Intégration CI IA Python |  |
| ---| --- |
| En tant que : | PO / Développeur full stack |
| Je veux : | « GitHub Actions est utilisé pour automatiser la CI/CD du projet. Il permet de lancer les tests, vérifier le formatage, construire les images Docker et déclencher les déploiements vers les environnements prévus. » |
| Description : | Projet : SonarQube. Source : plan qualité, choix technologiques. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Grégoire Vaillant |

| 1.11 Intégration CI INFRA |  |
| ---| --- |
| En tant que : | PO / Développeur full stack |
| Je veux : | « GitHub Actions est utilisé pour automatiser la CI/CD du projet. Il permet de lancer les tests, vérifier le formatage, construire les images Docker et déclencher les déploiements vers les environnements prévus. » |
| Description : | Projet : SonarQube. Source : plan qualité, choix technologiques. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 90 % (En revue) |
| Responsable : | Grégoire Vaillant |

| 1.12 Fix first SonarQube analysis (frontend-web) |  |
| ---| --- |
| En tant que : | PO / Développeur full stack |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : SonarQube. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Grégoire Vaillant |

| 1.13 Fix sonar feedback and start coverage front |  |
| ---| --- |
| En tant que : | PO / Développeur full stack |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : SonarQube. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Grégoire Vaillant |

| 1.14 Register screen (web) |  |
| ---| --- |
| En tant que : | organisateur |
| Je veux : | m’inscrire depuis la page d’inscription organisateur afin de créer un compte Moozo |
| Description : | Projet : Authentification web. Formulaire d’inscription, validation client, CGU. Source : cahier des charges, Utilisateur – Inscription d’un organisateur. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Grégoire Vaillant |

| 1.15 Verify code screen (web) |  |
| ---| --- |
| En tant que : | utilisateur |
| Je veux : | vérifier mon compte afin d’activer mon accès à la plateforme |
| Description : | Projet : Authentification web. Saisie du code + « renvoyer le code » ; route /verify-account, atteinte après l’inscription ; validation client du code, erreurs code invalide / expiré ; « renvoyer le code » avec délai avant un nouvel envoi ; succès : compte activé, redirection vers l’espace du rôle ; textes i18n (fr / en) ; réf. : specifications_v1.0 – Vérification du compte. Source : cahier des charges, Utilisateur – Vérification du compte. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Grégoire Vaillant |

| 1.16 Login screen (web) |  |
| ---| --- |
| En tant que : | utilisateur |
| Je veux : | me connecter afin d’accéder à mon espace Moozo |
| Description : | Projet : Authentification web. Connexion email ou téléphone, erreurs 401 / 403. Source : cahier des charges, Utilisateur – Connexion. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Grégoire Vaillant |

| 1.17 Routing |  |
| ---| --- |
| En tant que : | PO / Développeur full stack |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Authentification web. Après connexion, espace selon le rôle ; routes publiques / privées, redirection vers la connexion. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Grégoire Vaillant |

| 1.18 Logout (web) |  |
| ---| --- |
| En tant que : | utilisateur |
| Je veux : | me déconnecter afin de sécuriser mon compte |
| Description : | Projet : Authentification web. Bouton de déconnexion dans le profil, purge du store ; purge du token et remise à zéro de l’AuthContext ; redirection vers /login ; textes i18n (fr / en) ; réf. : specifications_v1.0 – Déconnexion. Source : cahier des charges, Utilisateur – Déconnexion. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 2 h |
| État d'avancement : | 50 % (En cours) |
| Responsable : | Grégoire Vaillant |

| 1.19 Forgot password screen (web) |  |
| ---| --- |
| En tant que : | utilisateur |
| Je veux : | réinitialiser mon mot de passe afin de retrouver l’accès à mon compte |
| Description : | Projet : Authentification web. Saisie de l’email, envoi du code ; route /forgot-password, lien depuis la page Login ; message de confirmation neutre (ne révèle pas si le compte existe) ; succès : redirection vers /reset-password ; textes i18n (fr / en) ; réf. : specifications_v1.0 – Mot de passe oublié. Source : cahier des charges, Utilisateur – Mot de passe oublié. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 50 % (En cours) |
| Responsable : | Grégoire Vaillant |

| 1.20 Reset password screen (web) |  |
| ---| --- |
| En tant que : | utilisateur |
| Je veux : | réinitialiser mon mot de passe afin de retrouver l’accès à mon compte |
| Description : | Projet : Authentification web. Code + nouveau mot de passe ; route /reset-password, atteinte depuis Forgot password ; erreurs code invalide / expiré ; succès : redirection vers /login avec un message de confirmation ; textes i18n (fr / en) ; réf. : specifications_v1.0 – Mot de passe oublié. Source : cahier des charges, Utilisateur – Mot de passe oublié. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 50 % (En cours) |
| Responsable : | Grégoire Vaillant |

| 1.21 Change password screen (web) |  |
| ---| --- |
| En tant que : | utilisateur |
| Je veux : | réinitialiser mon mot de passe afin de retrouver l’accès à mon compte |
| Description : | Projet : Authentification web. Ancien + nouveau mot de passe depuis le profil ; erreur si l’ancien mot de passe est incorrect (401 / 403) ; succès : message de confirmation, la session reste active ; textes i18n (fr / en) ; réf. : specifications_v1.0 – partie Utilisateur. Source : cahier des charges, Utilisateur – Mot de passe oublié. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 50 % (En cours) |
| Responsable : | Grégoire Vaillant |

| 1.22 Register provider screen |  |
| ---| --- |
| En tant que : | prestataire |
| Je veux : | m’inscrire depuis une page d’inscription dédiée afin de créer un compte prestataire et proposer mes services |
| Description : | Projet : Authentification web. Route /register/provider, accessible depuis le lien « Devenir prestataire » de la page Register ; page séparée du register utilisateur : mêmes champs + informations et documents du prestataire ; validation client, erreur 409 si le compte existe déjà ; succès : redirection vers /verify-account, le compte prestataire reste en attente de validation par un administrateur ; réf. : specifications_v1.0 – Inscription, Modération des prestataires. Source : cahier des charges, Utilisateur – Inscription d’un prestataire. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 50 % (En cours) |
| Responsable : | Grégoire Vaillant |

| 1.23 Auth API client (web) |  |
| ---| --- |
| En tant que : | PO / Développeur full stack |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Authentification web. Client HTTP avec cookies + store de l’utilisateur connecté. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Grégoire Vaillant |

| 1.24 Auth e2e tests (web) |  |
| ---| --- |
| En tant que : | PO / Développeur full stack |
| Je veux : | « Les contrats étant déjà couverts par Pact, les E2E sont volontairement peu nombreux : uniquement les parcours critiques (ex. login + reconnaissance faciale). » |
| Description : | Projet : Authentification web. Parcours inscription → vérification → connexion → déconnexion. Source : plan qualité, tests. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Grégoire Vaillant |

| 1.25 Multilangue i18n |  |
| ---| --- |
| En tant que : | PO / Développeur full stack |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Web : socle et divers. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Grégoire Vaillant |

| 1.26 Clean routing |  |
| ---| --- |
| En tant que : | PO / Développeur full stack |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Web : socle et divers. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Grégoire Vaillant |

| 1.27 Clean start |  |
| ---| --- |
| En tant que : | PO / Développeur full stack |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Web : socle et divers. Clean start of project docker and all. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Grégoire Vaillant |

| 1.28 Multiple fixes after merge |  |
| ---| --- |
| En tant que : | PO / Développeur full stack |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Web : socle et divers. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Grégoire Vaillant |

| 1.29 Guest access page |  |
| ---| --- |
| En tant que : | invité |
| Je veux : | vérifier mon identité lors de l’événement afin de confirmer que je suis bien la bonne personne |
| Description : | Projet : Espace invités web. Accès par lien ou code, invité introuvable / RSVP refusé. Source : cahier des charges, Utilisateur – Vérification de la personne lors de l’événement (invité). |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Grégoire Vaillant |

| 1.30 Guest layout |  |
| ---| --- |
| En tant que : | PO / Développeur full stack |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Espace invités web. Layout mobile-first, navigation basse. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Grégoire Vaillant |

| 1.31 Guest home |  |
| ---| --- |
| En tant que : | PO / Développeur full stack |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Espace invités web. Infos de l’événement. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Grégoire Vaillant |

| 1.32 Guests list page |  |
| ---| --- |
| En tant que : | organisateur |
| Je veux : | voir la liste de mes invités avec leur statut RSVP afin de suivre les réponses |
| Description : | Projet : Espace invités web. Liste des invités avec recherche. Source : cahier des charges, Événements – Voir les invités. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Grégoire Vaillant |

| 1.33 Seating plan view |  |
| ---| --- |
| En tant que : | invité |
| Je veux : | consulter le plan de table |
| Description : | Projet : Espace invités web. Plan de salle, sa table et ses voisins mis en avant. Source : cahier des charges, Événements – Visualisation du plan de table (invité). |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 10 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Grégoire Vaillant |

| 1.34 Photo gallery |  |
| ---| --- |
| En tant que : | participant à un événement |
| Je veux : | voir les photos partagées afin de consulter les souvenirs de l’événement |
| Description : | Projet : Espace invités web. Grille + lightbox. Source : cahier des charges, Photos – Visualisation des photos. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 8 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Grégoire Vaillant |

| 1.35 Photo upload |  |
| ---| --- |
| En tant que : | guest participant à un événement |
| Je veux : | ajouter une photo afin de la partager avec les autres invités |
| Description : | Projet : Espace invités web. Upload depuis le téléphone. Source : cahier des charges, Photos – Ajout de photo. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Grégoire Vaillant |

| 1.36 My photos page |  |
| ---| --- |
| En tant que : | participant à un événement |
| Je veux : | voir les photos partagées afin de consulter les souvenirs de l’événement |
| Description : | Projet : Espace invités web. Selfie + consentement, affichage des résultats IA. Source : cahier des charges, Photos – Visualisation des photos. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Grégoire Vaillant |

| 1.37 Faire les meeting minutes 09 10 |  |
| ---| --- |
| En tant que : | PO / Développeur full stack |
| Je veux : | « Compte-rendu de réunion (CR) afin de garder une trace des décisions et des points discutés » |
| Description : | Projet : Pilotage (PM). Source : plan qualité, methodologie. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Grégoire Vaillant |

| 1.38 Préparer le ClickUp pour la suite |  |
| ---| --- |
| En tant que : | PO / Développeur full stack |
| Je veux : | « ClickUp pour planifier les sprints et voir leurs statistiques : éléments effectués ou non, en avance ou en retard » |
| Description : | Projet : Pilotage (PM). Source : plan qualité, methodologie. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Grégoire Vaillant |

| 1.39 Expliquer les technical decisions Jira vers ClickUp |  |
| ---| --- |
| En tant que : | PO / Développeur full stack |
| Je veux : | « ClickUp remplace Jira, voir la [décision technique 02](../deliverables_register/technical_decisions/decision_02_org-software.md). » |
| Description : | Projet : Pilotage (PM). Source : plan qualité, outils. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Grégoire Vaillant |

| 1.40 Organiser le meeting du 23/10/2026 |  |
| ---| --- |
| En tant que : | PO / Développeur full stack |
| Je veux : | « Cette réunion permet également de planifier les objectifs du sprint suivant. » |
| Description : | Projet : Pilotage (PM). Source : plan qualité, methodologie. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Grégoire Vaillant |

| 1.41 Meeting minutes du 23/10/2026 |  |
| ---| --- |
| En tant que : | PO / Développeur full stack |
| Je veux : | « Compte-rendu de réunion (CR) afin de garder une trace des décisions et des points discutés » |
| Description : | Projet : Pilotage (PM). Source : plan qualité, methodologie. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Grégoire Vaillant |

| 1.42 Add technical decision api type |  |
| ---| --- |
| En tant que : | PO / Développeur full stack |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Pilotage (PM). |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Grégoire Vaillant |

| 1.43 Change meeting minutes format |  |
| ---| --- |
| En tant que : | PO / Développeur full stack |
| Je veux : | « Compte-rendu de réunion (CR) afin de garder une trace des décisions et des points discutés » |
| Description : | Projet : Pilotage (PM). Date hour ; participants ; points clés de la discussion ; et actions à mener. Source : plan qualité, methodologie. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Grégoire Vaillant |

### Paul Decauchy

| 2.1 Register API |  |
| ---| --- |
| En tant que : | organisateur |
| Je veux : | m’inscrire depuis la page d’inscription organisateur afin de créer un compte Moozo |
| Description : | Projet : Authentification back. POST /api/auth/register ; validation : nom, prénom, email ou téléphone, mot de passe ≥ 8 car. (majuscule + chiffre), CGU ; compte créé en PENDING, 409 si email déjà pris. Source : cahier des charges, Utilisateur – Inscription d’un organisateur. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 8 h |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Paul Decauchy |

| 2.2 Email verification code |  |
| ---| --- |
| En tant que : | utilisateur |
| Je veux : | vérifier mon compte afin d’activer mon accès à la plateforme |
| Description : | Projet : Authentification back. POST /api/auth/verify + /resend-verification ; code 6 chiffres, expire en 15 min, envoi par email ; PENDING → ACTIVE. Source : cahier des charges, Utilisateur – Vérification du compte. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 8 h |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Paul Decauchy |

| 2.3 Login API |  |
| ---| --- |
| En tant que : | utilisateur |
| Je veux : | me connecter afin d’accéder à mon espace Moozo |
| Description : | Projet : Authentification back. POST /api/auth/login (email ou téléphone) ; cookie httpOnly / secure / SameSite, rôle renvoyé ; rate limiting, 403 si PENDING ou BANNED. Source : cahier des charges, Utilisateur – Connexion. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Paul Decauchy |

| 2.4 Logout API |  |
| ---| --- |
| En tant que : | utilisateur |
| Je veux : | me déconnecter afin de sécuriser mon compte |
| Description : | Projet : Authentification back. POST /api/auth/logout : session détruite côté serveur. Source : cahier des charges, Utilisateur – Déconnexion. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 2 h |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Paul Decauchy |

| 2.5 Role guard |  |
| ---| --- |
| En tant que : | Développeur backend |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Authentification back. Contrôle du rôle par route (ORGANIZER, PRESTATAIRE, ADMIN), 403 sinon. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Paul Decauchy |

| 2.6 Forgot password API |  |
| ---| --- |
| En tant que : | utilisateur |
| Je veux : | réinitialiser mon mot de passe afin de retrouver l’accès à mon compte |
| Description : | Projet : Authentification back. POST /api/auth/forgot-password : code par email, expire en 30 min. Source : cahier des charges, Utilisateur – Mot de passe oublié. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 8 h |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Paul Decauchy |

| 2.7 Reset password API |  |
| ---| --- |
| En tant que : | utilisateur |
| Je veux : | réinitialiser mon mot de passe afin de retrouver l’accès à mon compte |
| Description : | Projet : Authentification back. POST /api/auth/reset-password : code à usage unique, mêmes règles de mot de passe. Source : cahier des charges, Utilisateur – Mot de passe oublié. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Paul Decauchy |

| 2.8 Change password API |  |
| ---| --- |
| En tant que : | utilisateur |
| Je veux : | réinitialiser mon mot de passe afin de retrouver l’accès à mon compte |
| Description : | Projet : Authentification back. Ancien + nouveau mot de passe, invalide les autres sessions. Source : cahier des charges, Utilisateur – Mot de passe oublié. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Paul Decauchy |

| 2.9 Database seeding |  |
| ---| --- |
| En tant que : | Développeur backend |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Authentification back. Add database seeding for each role. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Paul Decauchy |

| 2.10 Auth integration tests |  |
| ---| --- |
| En tant que : | Développeur backend |
| Je veux : | « Objectif : vérifier la communication entre les différents modules. » |
| Description : | Projet : Authentification back. Tests de tous les endpoints auth (cas 400 / 401 / 403 / 409 / 2xx). Source : plan qualité, tests. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 50 % (En cours) |
| Responsable : | Paul Decauchy |

| 2.11 Auth middleware |  |
| ---| --- |
| En tant que : | Développeur backend |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Authentification back. Hook Fastify qui valide la session sur les routes privées (401) ; GET /api/users/me. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Paul Decauchy |

| 2.12 Api design |  |
| ---| --- |
| En tant que : | Développeur backend |
| Je veux : | « Ogen adopte une approche *API First* : le fichier OpenAPI est la source de vérité unique à partir de laquelle le code serveur est entièrement généré (routing, validation, sérialisation). » |
| Description : | Projet : Pilotage (PM) : conception de l’API. Source : plan qualité, choix technologiques. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 100 % (Approuvé) |
| Responsable : | Paul Decauchy – Grégoire Vaillant |

| 2.13 Event model |  |
| ---| --- |
| En tant que : | Développeur backend |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Événements back. Schéma Event + migrations + index. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 50 % (En cours) |
| Responsable : | Paul Decauchy |

| 2.14 Create event API |  |
| ---| --- |
| En tant que : | organisateur |
| Je veux : | créer un événement à l’aide d’un formulaire |
| Description : | Projet : Événements back. POST /api/events, rôle ORGANIZER. Source : cahier des charges, Événements – Création d’un événement. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Paul Decauchy |

| 2.15 List events API |  |
| ---| --- |
| En tant que : | Développeur backend |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Événements back. GET /api/events paginé, filtré sur l’organisateur. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Paul Decauchy |

| 2.16 Get event API |  |
| ---| --- |
| En tant que : | Développeur backend |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Événements back. GET /api/events/:id, 403 / 404. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 2 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Paul Decauchy |

| 2.17 Update event API |  |
| ---| --- |
| En tant que : | organisateur |
| Je veux : | modifier un événement existant afin de mettre à jour ses informations |
| Description : | Projet : Événements back. PUT /api/events/:id, contrôle du propriétaire. Source : cahier des charges, Événements – Modification d’un événement. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Paul Decauchy |

| 2.18 Delete event API |  |
| ---| --- |
| En tant que : | organisateur |
| Je veux : | supprimer un événement afin de le retirer définitivement |
| Description : | Projet : Événements back. DELETE /api/events/:id. Source : cahier des charges, Événements – Suppression d’un événement. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 2 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Paul Decauchy |

| 2.19 Link service to event |  |
| ---| --- |
| En tant que : | prestataire |
| Je veux : | associer une prestation validée à un événement afin de proposer mes services dans le cadre de cet événement |
| Description : | Projet : Événements back. POST/DELETE /api/events/:id/services/:serviceId, table pivot event_service. Source : cahier des charges, Prestations – Ajout d’une prestation à un événement. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 8 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Paul Decauchy |

| 2.20 OpenAPI docs |  |
| ---| --- |
| En tant que : | Développeur backend |
| Je veux : | « Cela garantit une cohérence permanente entre la documentation et l’implémentation. » |
| Description : | Projet : Événements back. Swagger généré depuis les schémas Fastify, exposé sur /docs. Source : plan qualité, choix technologiques. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Paul Decauchy |

| 2.21 Demo seed |  |
| ---| --- |
| En tant que : | Développeur backend |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Événements back. Comptes par rôle + événements de démo, relançable. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Paul Decauchy |

| 2.22 Service model |  |
| ---| --- |
| En tant que : | Développeur backend |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Services back. Schéma Service + migrations. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Paul Decauchy |

| 2.23 Service CRUD API |  |
| ---| --- |
| En tant que : | prestataire connecté et validé |
| Je veux : | créer une nouvelle prestation afin de proposer mes services aux utilisateurs / modifier une prestation existante afin de mettre à jour mes informations / supprimer une prestation afin qu’elle ne soit plus visible publiquement |
| Description : | Projet : Services back. POST/GET/PUT /api/services, rôle PRESTATAIRE. Source : cahier des charges, Prestations – Ajout de prestation ; cahier des charges, Prestations – Modification de prestation ; cahier des charges, Prestations – Suppression de prestation. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 10 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Paul Decauchy |

| 2.24 Service soft delete |  |
| ---| --- |
| En tant que : | prestataire |
| Je veux : | supprimer une prestation afin qu’elle ne soit plus visible publiquement |
| Description : | Projet : Services back. Statut SUPPRIMEE, historique conservé. Source : cahier des charges, Prestations – Suppression de prestation. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 2 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Paul Decauchy |

| 2.25 Service validation status |  |
| ---| --- |
| En tant que : | Développeur backend |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Services back. BROUILLON → EN_ATTENTE_VALIDATION → VALIDEE / REFUSEE. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Paul Decauchy |

| 2.26 Pause service |  |
| ---| --- |
| En tant que : | prestataire |
| Je veux : | mettre en pause temporairement une prestation afin de la rendre indisponible sans la supprimer |
| Description : | Projet : Services back. Statut EN_PAUSE, réactivation sans revalidation. Source : cahier des charges, Prestations – Mise en pause d’une prestation. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 2 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Paul Decauchy |

| 2.27 Services seed and docs |  |
| ---| --- |
| En tant que : | Développeur backend |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Services back. Services de démo + OpenAPI à jour. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Paul Decauchy |

| 2.28 Guest access token |  |
| ---| --- |
| En tant que : | invité |
| Je veux : | répondre à un RSVP afin d’indiquer ma présence |
| Description : | Projet : Espace invités back. Lien signé / code par invité, durée limitée, révocable. Source : cahier des charges, Événements – Répondre à un RSVP (invité). |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 8 h |
| État d'avancement : | 50 % (En cours) |
| Responsable : | Paul Decauchy |

| 2.29 Guest verify API |  |
| ---| --- |
| En tant que : | invité |
| Je veux : | vérifier mon identité lors de l’événement afin de confirmer que je suis bien la bonne personne |
| Description : | Projet : Espace invités back. POST /api/events/:id/guests/verify, RSVP ACCEPTED. Source : cahier des charges, Utilisateur – Vérification de la personne lors de l’événement (invité). |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Paul Decauchy |

| 2.30 Guest middleware |  |
| ---| --- |
| En tant que : | Développeur backend |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Espace invités back. Accès limité à son seul événement. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Paul Decauchy |

| 2.31 Guests list API |  |
| ---| --- |
| En tant que : | organisateur |
| Je veux : | voir la liste de mes invités avec leur statut RSVP afin de suivre les réponses |
| Description : | Projet : Espace invités back. GET /api/events/:id/guests (vue invité). Source : cahier des charges, Événements – Voir les invités. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Paul Decauchy |

| 2.32 Seating plan API |  |
| ---| --- |
| En tant que : | invité |
| Je veux : | consulter le plan de table |
| Description : | Projet : Espace invités back. GET /api/events/:id/room, tables + voisins, lecture seule. Source : cahier des charges, Événements – Visualisation du plan de table (invité). |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 8 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Paul Decauchy |

| 2.33 Photo upload API |  |
| ---| --- |
| En tant que : | guest participant à un événement |
| Je veux : | ajouter une photo afin de la partager avec les autres invités |
| Description : | Projet : Espace invités back. Upload multipart, limites de taille et de format. Source : cahier des charges, Photos – Ajout de photo. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Paul Decauchy |

| 2.34 Photo storage |  |
| ---| --- |
| En tant que : | Développeur backend |
| Je veux : | « Azure Blob Storage est utilisé pour stocker les photos, les plans de salle et les médias liés aux événements. » |
| Description : | Projet : Espace invités back. Stockage S3 / MinIO, miniatures, URLs signées. Source : plan qualité, choix technologiques. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Paul Decauchy |

| 2.35 Gallery API |  |
| ---| --- |
| En tant que : | participant à un événement |
| Je veux : | voir les photos partagées afin de consulter les souvenirs de l’événement |
| Description : | Projet : Espace invités back. Liste paginée + événement « photo ajoutée » pour l’IA. Source : cahier des charges, Photos – Visualisation des photos. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Paul Decauchy |

### Serge Gaba

| 3.1 Register screen (mobile) |  |
| ---| --- |
| En tant que : | organisateur |
| Je veux : | m’inscrire depuis la page d’inscription organisateur afin de créer un compte Moozo |
| Description : | Projet : Authentification mobile. Formulaire d’inscription, validation, CGU. Source : cahier des charges, Utilisateur – Inscription d’un organisateur. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 90 % (En revue) |
| Responsable : | Serge Gaba |

| 3.2 Verify code screen (mobile) |  |
| ---| --- |
| En tant que : | utilisateur |
| Je veux : | vérifier mon compte afin d’activer mon accès à la plateforme |
| Description : | Projet : Authentification mobile. Saisie du code + « renvoyer le code ». Source : cahier des charges, Utilisateur – Vérification du compte. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 90 % (En revue) |
| Responsable : | Serge Gaba |

| 3.3 Login screen (mobile) |  |
| ---| --- |
| En tant que : | utilisateur |
| Je veux : | me connecter afin d’accéder à mon espace Moozo |
| Description : | Projet : Authentification mobile. Connexion email ou téléphone, gestion des erreurs. Source : cahier des charges, Utilisateur – Connexion. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 90 % (En revue) |
| Responsable : | Serge Gaba |

| 3.4 Forgot password screen (mobile) |  |
| ---| --- |
| En tant que : | utilisateur |
| Je veux : | réinitialiser mon mot de passe afin de retrouver l’accès à mon compte |
| Description : | Projet : Authentification mobile. Saisie de l’email, envoi du code. Source : cahier des charges, Utilisateur – Mot de passe oublié. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 90 % (En revue) |
| Responsable : | Serge Gaba |

| 3.5 Logout (mobile) |  |
| ---| --- |
| En tant que : | utilisateur |
| Je veux : | me déconnecter afin de sécuriser mon compte |
| Description : | Projet : Authentification mobile. Déconnexion depuis le profil. Source : cahier des charges, Utilisateur – Déconnexion. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 2 h |
| État d'avancement : | 50 % (En cours) |
| Responsable : | Serge Gaba |

| 3.6 Auth API client (mobile) |  |
| ---| --- |
| En tant que : | Développeur Frontend Mobile |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Authentification mobile. Client HTTP + stockage sécurisé de la session. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Serge Gaba |

| 3.7 Reset password screen (mobile) |  |
| ---| --- |
| En tant que : | utilisateur |
| Je veux : | réinitialiser mon mot de passe afin de retrouver l’accès à mon compte |
| Description : | Projet : Authentification mobile. Code + nouveau mot de passe. Source : cahier des charges, Utilisateur – Mot de passe oublié. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Serge Gaba |

| 3.8 Change password screen (mobile) |  |
| ---| --- |
| En tant que : | utilisateur |
| Je veux : | réinitialiser mon mot de passe afin de retrouver l’accès à mon compte |
| Description : | Projet : Authentification mobile. Ancien + nouveau mot de passe. Source : cahier des charges, Utilisateur – Mot de passe oublié. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Serge Gaba |

| 3.9 Navigation guards |  |
| ---| --- |
| En tant que : | Développeur Frontend Mobile |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Authentification mobile. Navigation publique / privée. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Serge Gaba |

| 3.10 Role redirect |  |
| ---| --- |
| En tant que : | Développeur Frontend Mobile |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Authentification mobile. Accueil selon le rôle après connexion. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Serge Gaba |

| 3.11 Auth widget tests |  |
| ---| --- |
| En tant que : | Développeur Frontend Mobile |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Authentification mobile. Tests widget des formulaires d’auth. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Serge Gaba |

| 3.12 Atomic components |  |
| ---| --- |
| En tant que : | Développeur Frontend Mobile |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Événements mobile. Atomes / molécules / organismes réutilisables, thème clair / sombre. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 10 h |
| État d'avancement : | 90 % (En revue) |
| Responsable : | Serge Gaba |

| 3.13 Events API client |  |
| ---| --- |
| En tant que : | Développeur Frontend Mobile |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Événements mobile. Appels CRUD événements. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Serge Gaba |

| 3.14 Events list screen |  |
| ---| --- |
| En tant que : | Développeur Frontend Mobile |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Événements mobile. Liste paginée, états vide / chargement / erreur. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 8 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Serge Gaba |

| 3.15 Event detail screen |  |
| ---| --- |
| En tant que : | Développeur Frontend Mobile |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Événements mobile. Détail d’un événement. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Serge Gaba |

| 3.16 Create event form |  |
| ---| --- |
| En tant que : | organisateur |
| Je veux : | créer un événement à l’aide d’un formulaire |
| Description : | Projet : Événements mobile. Formulaire de création (date picker, validation). Source : cahier des charges, Événements – Création d’un événement. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Serge Gaba |

| 3.17 Edit event form |  |
| ---| --- |
| En tant que : | organisateur |
| Je veux : | modifier un événement existant afin de mettre à jour ses informations |
| Description : | Projet : Événements mobile. Formulaire prérempli. Source : cahier des charges, Événements – Modification d’un événement. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Serge Gaba |

| 3.18 Delete event |  |
| ---| --- |
| En tant que : | organisateur |
| Je veux : | supprimer un événement afin de le retirer définitivement |
| Description : | Projet : Événements mobile. Confirmation avant suppression. Source : cahier des charges, Événements – Suppression d’un événement. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 2 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Serge Gaba |

| 3.19 Event services section |  |
| ---| --- |
| En tant que : | Développeur Frontend Mobile |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Événements mobile. Liste des services rattachés dans le détail. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Serge Gaba |

| 3.20 Services API client |  |
| ---| --- |
| En tant que : | Développeur Frontend Mobile |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Services mobile. Appels CRUD services. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 2 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Serge Gaba |

| 3.21 Services list screen |  |
| ---| --- |
| En tant que : | Développeur Frontend Mobile |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Services mobile. Liste filtrable par catégorie. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Serge Gaba |

| 3.22 Service detail screen |  |
| ---| --- |
| En tant que : | Développeur Frontend Mobile |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Services mobile. Détail d’un service. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Serge Gaba |

| 3.23 Create service form |  |
| ---| --- |
| En tant que : | prestataire connecté et validé |
| Je veux : | créer une nouvelle prestation afin de proposer mes services aux utilisateurs |
| Description : | Projet : Services mobile. Formulaire de création. Source : cahier des charges, Prestations – Ajout de prestation. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Serge Gaba |

| 3.24 Edit and delete service |  |
| ---| --- |
| En tant que : | prestataire |
| Je veux : | modifier une prestation existante afin de mettre à jour mes informations / supprimer une prestation afin qu’elle ne soit plus visible publiquement |
| Description : | Projet : Services mobile. Modification + suppression avec confirmation. Source : cahier des charges, Prestations – Modification de prestation ; cahier des charges, Prestations – Suppression de prestation. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Serge Gaba |

| 3.25 Attach service to event |  |
| ---| --- |
| En tant que : | prestataire |
| Je veux : | associer une prestation validée à un événement afin de proposer mes services dans le cadre de cet événement |
| Description : | Projet : Services mobile. Ajouter / retirer un service validé depuis un événement. Source : cahier des charges, Prestations – Ajout d’une prestation à un événement. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Serge Gaba |

### Pierre-Alexis Thiebot

| 4.1 Init Python api |  |
| ---| --- |
| En tant que : | Développeur IA / ALGO |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : IA photos (reconnaissance faciale). Le dépôt moozo-org/ai est encore vide (commentaire Jira du 07/10/2026) ; l’init repassera en Done une fois le code poussé sur l’organisation via PR. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Pierre-Alexis Thiebot |

| 4.2 Design de l’architecture |  |
| ---| --- |
| En tant que : | Développeur IA / ALGO |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : IA photos (reconnaissance faciale). |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Pierre-Alexis Thiebot |

| 4.3 Recherche sur YuNet + SFace pour la face recognition |  |
| ---| --- |
| En tant que : | Développeur IA / ALGO |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : IA photos (reconnaissance faciale). Valider que YuNet + SFace répondent à nos besoins ; valider qu’on puisse l’utiliser à des fins commerciales. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Pierre-Alexis Thiebot |

| 4.4 Consultation des photos où j’apparais |  |
| ---| --- |
| En tant que : | participant à un événement |
| Je veux : | voir les photos partagées afin de consulter les souvenirs de l’événement |
| Description : | Projet : IA photos (reconnaissance faciale). ETQ invité, je peux consulter les photos où j’apparais à l’aide de la reconnaissance faciale. Source : cahier des charges, Photos – Visualisation des photos. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 50 % (En cours) |
| Responsable : | Pierre-Alexis Thiebot |

| 4.5 Détection et embeding facial avec YNet et SFace |  |
| ---| --- |
| En tant que : | Développeur IA / ALGO |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : IA photos (reconnaissance faciale). Détection des faces avec YuNet ; alignement + embedding avec SFace. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Pierre-Alexis Thiebot |

| 4.6 Appel à POST /api/guest/events/{eventId}/face |  |
| ---| --- |
| En tant que : | Développeur IA / ALGO |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : IA photos (reconnaissance faciale). Enregistrement du visage du selfie (un seul visage) ; stockage de l’embedding (le vecteur avec guestId, pas la photo du selfie) ; identification sur les photos déjà publiées (en asynchrone). |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 90 % (En revue) |
| Responsable : | Pierre-Alexis Thiebot |

| 4.7 Identification des invités à chaque upload de photo |  |
| ---| --- |
| En tant que : | Développeur IA / ALGO |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : IA photos (reconnaissance faciale). Après le POST /api/guest/events/{eventId}/photos ; comparaison avec les vecteurs d’invités déjà existants ; enregistrement des guestId présents sur la photo ; en asynchrone. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 90 % (En revue) |
| Responsable : | Pierre-Alexis Thiebot |

| 4.8 GET /api/guest/events/{eventId}/photos?filter=tagged |  |
| ---| --- |
| En tant que : | participant à un événement |
| Je veux : | voir les photos partagées afin de consulter les souvenirs de l’événement |
| Description : | Projet : IA photos (reconnaissance faciale). Retourne uniquement les photos du guest connecté et identifié. Source : cahier des charges, Photos – Visualisation des photos. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 90 % (En revue) |
| Responsable : | Pierre-Alexis Thiebot |

| 4.9 Écran d’enregistrement du visage |  |
| ---| --- |
| En tant que : | Développeur IA / ALGO |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : IA photos (reconnaissance faciale). Capture du selfie (regarder RGPD pour le consentement). |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 90 % (En revue) |
| Responsable : | Pierre-Alexis Thiebot |

| 4.10 Bouton « photo où j’apparais » dans la galerie des photos |  |
| ---| --- |
| En tant que : | participant à un événement |
| Je veux : | voir les photos partagées afin de consulter les souvenirs de l’événement |
| Description : | Projet : IA photos (reconnaissance faciale). Fait apparaître l’écran de capture de selfie si le guest n’est pas encore identifié ; fait apparaître les photos dans la galerie avec pagination comme la galerie normale. Source : cahier des charges, Photos – Visualisation des photos. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 90 % (En revue) |
| Responsable : | Pierre-Alexis Thiebot |

### Mehdi Bouydarne

| 5.1 Créer le socle Terraform partagé (état distant, registre ACR) |  |
| ---| --- |
| En tant que : | Développeur opérationnel |
| Je veux : | « Le state Terraform est stocké à distance dans un Blob Azure dédié (verrouillage natif), jamais en local dans git. » |
| Description : | Projet : Architecture V1 : infra dev en Terraform. État Terraform distant et registre de conteneurs (ACR), partagés entre les environnements ; relecture dans la PR #3 · Socle Terraform. Source : plan qualité, choix technologiques. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 90 % (En revue) |
| Responsable : | Mehdi Bouydarne |

| 5.2 Préparer les variables Terraform et le modèle de secrets locaux |  |
| ---| --- |
| En tant que : | Développeur opérationnel |
| Je veux : | « Cela évite de mettre des secrets dans le code, dans des fichiers .env partagés ou dans les variables de pipeline sans contrôle. » |
| Description : | Projet : Architecture V1 : infra dev en Terraform. Fichier d’exemple des variables Terraform et des secrets locaux, sans aucune valeur réelle ; relecture dans la PR #3 · Socle Terraform. Source : plan qualité, choix technologiques. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 2 h |
| État d'avancement : | 90 % (En revue) |
| Responsable : | Mehdi Bouydarne |

| 5.3 Gérer les secrets avec Key Vault et des identités managées |  |
| ---| --- |
| En tant que : | Développeur opérationnel |
| Je veux : | « Azure Key Vault est utilisé pour stocker les secrets applicatifs : clés Stripe, URI MongoDB, clés API, clé API Brevo. » |
| Description : | Projet : Architecture V1 : infra dev en Terraform. Déclarer avec Terraform le Key Vault et l’identité managée de l’API dev ; l’API utilise cette identité pour lire ses secrets dans Key Vault et récupérer son image dans ACR ; relecture dans la PR #4 · Logs, identités et Atlas. Source : plan qualité, choix technologiques. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 90 % (En revue) |
| Responsable : | Mehdi Bouydarne |

| 5.4 Déployer Atlas, le stockage photos, le Key Vault, Log Analytics et le budget en Terraform |  |
| ---| --- |
| En tant que : | Développeur opérationnel |
| Je veux : | « Azure Blob Storage est utilisé pour stocker les photos, les plans de salle et les médias liés aux événements. » |
| Description : | Projet : Architecture V1 : infra dev en Terraform. MongoDB Atlas, stockage Blob des photos, Key Vault, Log Analytics et budget, déclarés en Terraform ; relecture dans les PR #4 · Logs, identités et Atlas et PR #5 · Stockage et budget. Source : plan qualité, choix technologiques. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 90 % (En revue) |
| Responsable : | Mehdi Bouydarne |

| 5.5 Construire l’image de l’API et la déployer sur Container Apps |  |
| ---| --- |
| En tant que : | Développeur opérationnel |
| Je veux : | « Azure Container Apps est utilisé pour exécuter l’API Go et le microservice IA Python. » |
| Description : | Projet : Architecture V1 : infra dev en Terraform. Multi-stage, non-root ; relecture dans la PR #6 · Déploiement API. Source : plan qualité, choix technologiques. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 90 % (En revue) |
| Responsable : | Mehdi Bouydarne |

| 5.6 Publier le front sur un site statique Storage |  |
| ---| --- |
| En tant que : | Développeur opérationnel |
| Je veux : | « Azure Static Web Apps est utilisé pour héberger le frontend web de Moozo. » |
| Description : | Projet : Architecture V1 : infra dev en Terraform. Build du front et publication sur un site statique Azure Storage, en HTTPS ; relecture dans la PR #7 · Publication du front et reconstruction. Source : plan qualité, choix technologiques. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 90 % (En revue) |
| Responsable : | Mehdi Bouydarne |

| 5.7 Rédiger le README du dépôt infra |  |
| ---| --- |
| En tant que : | Développeur opérationnel |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Architecture V1 : infra dev en Terraform. « Lancer le projet en 5 min » ; relecture dans la PR #7 · Publication du front et reconstruction. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 2 h |
| État d'avancement : | 90 % (En revue) |
| Responsable : | Mehdi Bouydarne |

| 5.8 Vérifier la destruction et la reconstruction du dev |  |
| ---| --- |
| En tant que : | Développeur opérationnel |
| Je veux : | « Détruire puis reconstruire : terraform destroy puis terraform apply recrée toute l’infra ; le pipeline GitHub Actions redéploie ensuite les images applicatives. » |
| Description : | Projet : Architecture V1 : infra dev en Terraform. Détruire puis recréer l’environnement dev avec Terraform, et vérifier que tout refonctionne ; relecture dans la PR #7 · Publication du front et reconstruction. Source : plan qualité, choix technologiques. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 90 % (En revue) |
| Responsable : | Mehdi Bouydarne |

| 5.9 Aligner la documentation sur l’infrastructure V1 |  |
| ---| --- |
| En tant que : | Développeur opérationnel |
| Je veux : | « La documentation (cahiers des charges, rapports, plan qualité, suivi, tableaux) est écrite en fichiers Markdown dans le dépôt GitHub, qui est la source unique de vérité. » |
| Description : | Projet : Architecture V1 : infra dev en Terraform. Décisions techniques 07 à 10, choix technologiques, pilotage, risques et RACI mis à jour selon l’infra V1 déployée. Source : plan qualité, outils. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Mehdi Bouydarne |

| 5.10 Ajouter les schémas d’infrastructure V1, V2 et VFinale |  |
| ---| --- |
| En tant que : | Développeur opérationnel |
| Je veux : | « Les diagrammes sont écrits en Mermaid, et les PDF (ainsi que le WBS et d’autres artefacts) sont générés automatiquement depuis les fichiers Markdown. » |
| Description : | Projet : Architecture V1 : infra dev en Terraform. Trois schémas Mermaid dans documents/diagrams, référencés dans le README. Source : plan qualité, outils. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Mehdi Bouydarne |

| 5.11 Mettre à jour la décision technique 04 (Brevo) |  |
| ---| --- |
| En tant que : | Développeur opérationnel |
| Je veux : | « Ce choix a été fait côté backend pour sa praticité : l’intégration se fait par API, sans serveur SMTP auto-hébergé. » |
| Description : | Projet : Pilotage (PM). Décision 04 réécrite : Brevo pour l’envoi des emails, au format des autres décisions. Source : plan qualité, choix technologiques. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Mehdi Bouydarne |

| 5.12 Rédiger le document de conformité légale (T-LAW) |  |
| ---| --- |
| En tant que : | Développeur opérationnel |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Pilotage (PM). quality_plan/09_conformite_legale.md, suite à l’intervention de la juriste du 04/12, et guide de stockage renuméroté en 10. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Mehdi Bouydarne |

| 5.13 Meeting minutes du 04/12/2026 |  |
| ---| --- |
| En tant que : | Développeur opérationnel |
| Je veux : | « Compte-rendu de réunion (CR) afin de garder une trace des décisions et des points discutés » |
| Description : | Projet : Pilotage (PM). Compte rendu de la réunion du 4 décembre 2026. Source : plan qualité, methodologie. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 100 % (Terminé) |
| Responsable : | Mehdi Bouydarne |

| 5.14 Mettre en place la base de prod avec sauvegardes et tester une restauration |  |
| ---| --- |
| En tant que : | Développeur opérationnel |
| Je veux : | « Les sauvegardes reposent sur les snapshots planifiés de MongoDB Atlas et le soft-delete avec versioning du Blob Storage. » |
| Description : | Projet : Architecture V2 : prod, CI/CD et supervision. Base de prod avec sauvegardes automatiques (Atlas Flex) et test d’une restauration. Source : plan qualité, choix technologiques. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Mehdi Bouydarne |

| 5.15 Construire et pousser les images en CI (GitHub Actions, OIDC) |  |
| ---| --- |
| En tant que : | Développeur opérationnel |
| Je veux : | « Si tout passe, les images Docker sont construites et poussées dans le registre, puis Terraform provisionne l’infrastructure Azure et le déploiement va sur staging, avec validation manuelle avant la production. » |
| Description : | Projet : Architecture V2 : prod, CI/CD et supervision. Build et push des images vers le registre depuis GitHub Actions, connexion à Azure par OIDC. Source : plan qualité, choix technologiques. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Mehdi Bouydarne |

| 5.16 Protéger les branches |  |
| ---| --- |
| En tant que : | Développeur opérationnel |
| Je veux : | « Toute fusion vers develop doit passer par une pull request validée par au moins un autre membre de l’équipe. » |
| Description : | Projet : Architecture V2 : prod, CI/CD et supervision. main : CI verte + 1 review, workflow review ClickUp. Source : plan qualité, normes. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 2 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Mehdi Bouydarne |

| 5.17 Déployer automatiquement le dev depuis develop |  |
| ---| --- |
| En tant que : | Développeur opérationnel |
| Je veux : | « Une pull request sur develop ou main déclenche GitHub Actions : tests (Go, Python, React) et scans de sécurité (Gitleaks, Trivy, Checkov). » |
| Description : | Projet : Architecture V2 : prod, CI/CD et supervision. Merge sur develop → déploiement automatique en dev. Source : plan qualité, choix technologiques. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 16 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Mehdi Bouydarne |

| 5.18 Déployer le microservice IA en interne |  |
| ---| --- |
| En tant que : | Développeur opérationnel |
| Je veux : | « Azure Container Apps est utilisé pour exécuter l’API Go et le microservice IA Python. » |
| Description : | Projet : Architecture V2 : prod, CI/CD et supervision. Container App du microservice IA Python, avec un ingress interne uniquement : seule l’API y accède, en HTTPS. Source : plan qualité, choix technologiques. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | Non estimée |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Mehdi Bouydarne |

| 5.19 Structurer les logs |  |
| ---| --- |
| En tant que : | Développeur opérationnel |
| Je veux : | « L’API et le microservice IA sont instrumentés via Application Insights (logs, métriques et traces), centralisés dans un espace de travail Log Analytics. » |
| Description : | Projet : Architecture V2 : prod, CI/CD et supervision. Logs JSON centralisés (back, IA). Source : plan qualité, choix technologiques. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Mehdi Bouydarne |

| 5.20 Créer l’environnement de prod avec approbation manuelle |  |
| ---| --- |
| En tant que : | Développeur opérationnel |
| Je veux : | « Si tout passe, les images Docker sont construites et poussées dans le registre, puis Terraform provisionne l’infrastructure Azure et le déploiement va sur staging, avec validation manuelle avant la production. » |
| Description : | Projet : Architecture V2 : prod, CI/CD et supervision. Environnement prod en Terraform ; tag de version → déploiement prod après approbation manuelle. Source : plan qualité, choix technologiques. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 12 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Mehdi Bouydarne |

| 5.21 Écrire la procédure de retour arrière |  |
| ---| --- |
| En tant que : | Développeur opérationnel |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Architecture V2 : prod, CI/CD et supervision. Procédure testée. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Mehdi Bouydarne |

| 5.22 Mettre en place les healthchecks |  |
| ---| --- |
| En tant que : | Développeur opérationnel |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Architecture V2 : prod, CI/CD et supervision. Endpoints de santé sur chaque service. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Mehdi Bouydarne |

| 5.23 Créer le tableau de bord de supervision |  |
| ---| --- |
| En tant que : | Développeur opérationnel |
| Je veux : | « Azure Monitor et Log Analytics sont utilisés pour centraliser les logs, suivre les erreurs et créer des alertes. » |
| Description : | Projet : Architecture V2 : prod, CI/CD et supervision. Uptime, erreurs, temps de réponse. Source : plan qualité, choix technologiques. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 8 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Mehdi Bouydarne |

| 5.24 Mettre en place les alertes de base |  |
| ---| --- |
| En tant que : | Développeur opérationnel |
| Je veux : | « Les alertes Azure Monitor sont routées vers Slack et réparties par catégorie : sécurité, ressources et disponibilité. » |
| Description : | Projet : Architecture V2 : prod, CI/CD et supervision. Alerte en cas de panne. Source : plan qualité, choix technologiques. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 2 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Mehdi Bouydarne |

| 5.25 Geler la version de démo |  |
| ---| --- |
| En tant que : | Développeur opérationnel |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Architecture V2 : prod, CI/CD et supervision. Gel de version + déploiement prod final. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Mehdi Bouydarne – Grégoire Vaillant |

| 5.26 Répéter la démo |  |
| ---| --- |
| En tant que : | Développeur opérationnel |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Architecture V2 : prod, CI/CD et supervision. Répétition complète + plan B vidéo. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Mehdi Bouydarne – Grégoire Vaillant |

### Kesavan Nagendran

| 6.1 Auth security review |  |
| ---| --- |
| En tant que : | Développeur Cyber sécurité et opérationnel |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Sécurité & qualité. Hash, codes à usage unique, messages d’erreur. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 8 h |
| État d'avancement : | 50 % (En cours) |
| Responsable : | Kesavan Nagendran |

| 6.2 Rate limiting check |  |
| ---| --- |
| En tant que : | Développeur Cyber sécurité et opérationnel |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Sécurité & qualité. Brute-force sur login / codes. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 2 h |
| État d'avancement : | 50 % (En cours) |
| Responsable : | Kesavan Nagendran |

| 6.3 IAM update |  |
| ---| --- |
| En tant que : | Développeur Cyber sécurité et opérationnel |
| Je veux : | « Cette partie décrit qui a accès à quoi sur le projet Moozo : les groupes, les dépôts GitHub, les ressources Azure, les bases de données et les outils collaboratifs. » |
| Description : | Projet : Sécurité & qualité. Accès repos, staging, prod, ClickUp. Source : plan qualité, iam. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 90 % (En revue) |
| Responsable : | Kesavan Nagendran |

| 6.4 Cookie and CSRF check |  |
| ---| --- |
| En tant que : | Développeur Cyber sécurité et opérationnel |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Sécurité & qualité. Flags des cookies + protection CSRF. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Kesavan Nagendran |

| 6.5 Secrets rotation review |  |
| ---| --- |
| En tant que : | Développeur Cyber sécurité et opérationnel |
| Je veux : | « Azure Key Vault est utilisé pour stocker les secrets applicatifs : clés Stripe, URI MongoDB, clés API, clé API Brevo. » |
| Description : | Projet : Sécurité & qualité. Avec Mehdi. Source : plan qualité, choix technologiques. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 2 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Kesavan Nagendran |

| 6.6 Dependency scanning CI |  |
| ---| --- |
| En tant que : | Développeur Cyber sécurité et opérationnel |
| Je veux : | « Une pull request sur develop ou main déclenche GitHub Actions : tests (Go, Python, React) et scans de sécurité (Gitleaks, Trivy, Checkov). » |
| Description : | Projet : Sécurité & qualité. Dependabot / npm audit / scan d’images. Source : plan qualité, choix technologiques. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Kesavan Nagendran |

| 6.7 OWASP API audit |  |
| ---| --- |
| En tant que : | Développeur Cyber sécurité et opérationnel |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Sécurité & qualité. Top 10 sur l’API + tickets dans le Backlog. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 10 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Kesavan Nagendran |

| 6.8 Upload security audit |  |
| ---| --- |
| En tant que : | Développeur Cyber sécurité et opérationnel |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Sécurité & qualité. Fichiers uploadés : type, taille, stockage. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 4 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Kesavan Nagendran |

| 6.9 GDPR biometric review |  |
| ---| --- |
| En tant que : | Développeur Cyber sécurité et opérationnel |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Sécurité & qualité. Consentement, conservation, effacement. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 6 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Kesavan Nagendran |

| 6.10 GDPR register |  |
| ---| --- |
| En tant que : | Développeur Cyber sécurité et opérationnel |
| Je veux : | Non défini dans le cahier des charges ni dans le plan qualité |
| Description : | Projet : Sécurité & qualité. Registre de traitement. |
| Definition Of Done : | Livrable terminé (tâche clôturée dans ClickUp) |
| Charge estimée : | 2 h |
| État d'avancement : | 0 % (À faire) |
| Responsable : | Kesavan Nagendran |

## Plan Alpha / Beta

Pas de phase alpha ou beta à ce stade : le MVP est prévu en février 2027 (compte rendu du 04/12/2026). L’environnement dev V1 (Terraform) est en revue ; l’environnement de prod, la CI/CD et la supervision (V2) ne sont pas encore démarrés.

## Rapport d'avancement

**Avancement global pour ce rendez-vous : 47 tâches sur 149 terminées (32 %)** — 21 en revue, 12 en cours, 69 à faire (dont 35 non démarrées alors que leur début était prévu avant le 18/12/2026). Fin du sprint : 07/02/2027.

| Membre | Travail (tâches détaillées finies, en revue ou en cours) |
| ---| --- |
| Grégoire Vaillant | 1.1 – Comprendre SonarQube et choisir l’hébergement (Terminé)<br>1.2 – Créer l’instance SonarQube et les projets (Terminé)<br>1.4 – Intégration CI backend Go (Terminé)<br>1.5 – Intégration CI frontend web (Terminé)<br>1.6 – Intégration CI mobile Flutter (En revue)<br>1.9 – Intégration CI moozo documentation (Terminé)<br>1.10 – Intégration CI IA Python (Terminé)<br>1.11 – Intégration CI INFRA (En revue)<br>1.12 – Fix first SonarQube analysis (frontend-web) (Terminé)<br>1.13 – Fix sonar feedback and start coverage front (Terminé)<br>1.14 – Register screen (web) (Terminé)<br>1.15 – Verify code screen (web) (Terminé)<br>1.16 – Login screen (web) (Terminé)<br>1.17 – Routing (Terminé)<br>1.18 – Logout (web) (En cours)<br>1.19 – Forgot password screen (web) (En cours)<br>1.20 – Reset password screen (web) (En cours)<br>1.21 – Change password screen (web) (En cours)<br>1.22 – Register provider screen (En cours)<br>1.25 – Multilangue i18n (Terminé)<br>1.26 – Clean routing (Terminé)<br>1.27 – Clean start (Terminé)<br>1.28 – Multiple fixes after merge (Terminé)<br>1.37 – Faire les meeting minutes 09 10 (Terminé)<br>1.38 – Préparer le ClickUp pour la suite (Terminé)<br>1.39 – Expliquer les technical decisions Jira vers ClickUp (Terminé)<br>1.40 – Organiser le meeting du 23/10/2026 (Terminé)<br>1.41 – Meeting minutes du 23/10/2026 (Terminé)<br>1.42 – Add technical decision api type (Terminé)<br>1.43 – Change meeting minutes format (Terminé) |
| Paul | 2.1 – Register API (Terminé)<br>2.2 – Email verification code (Terminé)<br>2.3 – Login API (Terminé)<br>2.4 – Logout API (Terminé)<br>2.5 – Role guard (Terminé)<br>2.6 – Forgot password API (Terminé)<br>2.7 – Reset password API (Terminé)<br>2.8 – Change password API (Terminé)<br>2.9 – Database seeding (Terminé)<br>2.10 – Auth integration tests (En cours)<br>2.11 – Auth middleware (Terminé)<br>2.12 – Api design (Approuvé)<br>2.13 – Event model (En cours)<br>2.20 – OpenAPI docs (Terminé)<br>2.21 – Demo seed (Terminé)<br>2.22 – Service model (Terminé)<br>2.28 – Guest access token (En cours)<br>2.30 – Guest middleware (Terminé) |
| Serge | 3.1 – Register screen (mobile) (En revue)<br>3.2 – Verify code screen (mobile) (En revue)<br>3.3 – Login screen (mobile) (En revue)<br>3.4 – Forgot password screen (mobile) (En revue)<br>3.5 – Logout (mobile) (En cours)<br>3.12 – Atomic components (En revue) |
| Pierre-Alexis Thiebot | 4.1 – Init Python api (Terminé)<br>4.2 – Design de l’architecture (Terminé)<br>4.3 – Recherche sur YuNet + SFace pour la face recognition (Terminé)<br>4.4 – Consultation des photos où j’apparais (En cours)<br>4.5 – Détection et embeding facial avec YNet et SFace (Terminé)<br>4.6 – Appel à POST /api/guest/events/{eventId}/face (En revue)<br>4.7 – Identification des invités à chaque upload de photo (En revue)<br>4.8 – GET /api/guest/events/{eventId}/photos?filter=tagged (En revue)<br>4.9 – Écran d’enregistrement du visage (En revue)<br>4.10 – Bouton « photo où j’apparais » dans la galerie des photos (En revue) |
| Mehdi Bouydarne | 5.1 – Créer le socle Terraform partagé (état distant, registre ACR) (En revue)<br>5.2 – Préparer les variables Terraform et le modèle de secrets locaux (En revue)<br>5.3 – Gérer les secrets avec Key Vault et des identités managées (En revue)<br>5.4 – Déployer Atlas, le stockage photos, le Key Vault, Log Analytics et le budget en Terraform (En revue)<br>5.5 – Construire l’image de l’API et la déployer sur Container Apps (En revue)<br>5.6 – Publier le front sur un site statique Storage (En revue)<br>5.7 – Rédiger le README du dépôt infra (En revue)<br>5.8 – Vérifier la destruction et la reconstruction du dev (En revue)<br>5.9 – Aligner la documentation sur l’infrastructure V1 (Terminé)<br>5.10 – Ajouter les schémas d’infrastructure V1, V2 et VFinale (Terminé)<br>5.11 – Mettre à jour la décision technique 04 (Brevo) (Terminé)<br>5.12 – Rédiger le document de conformité légale (T-LAW) (Terminé)<br>5.13 – Meeting minutes du 04/12/2026 (Terminé) |
| Kesavan | 6.1 – Auth security review (En cours)<br>6.2 – Rate limiting check (En cours)<br>6.3 – IAM update (En revue) |

**Tâches à faire (statut « À faire » dans ClickUp) :**

| Membre | Tâches |
| ---| --- |
| Grégoire Vaillant | 1.3 – Quality gate et règles d’analyse<br>1.7 – Quality gate obligatoire avant merge<br>1.8 – Documentation SonarQube et prise en main équipe<br>1.23 – Auth API client (web) (non démarrée : début prévu le 19/10/2026)<br>1.24 – Auth e2e tests (web) (non démarrée : début prévu le 04/11/2026)<br>1.29 – Guest access page (début prévu le 12/01/2027)<br>1.30 – Guest layout (début prévu le 14/01/2027)<br>1.31 – Guest home (début prévu le 16/01/2027)<br>1.32 – Guests list page (début prévu le 19/01/2027)<br>1.33 – Seating plan view (début prévu le 21/01/2027)<br>1.34 – Photo gallery (début prévu le 26/01/2027)<br>1.35 – Photo upload (début prévu le 28/01/2027)<br>1.36 – My photos page (début prévu le 29/01/2027) |
| Paul | 2.14 – Create event API (non démarrée : début prévu le 11/11/2026)<br>2.15 – List events API (non démarrée : début prévu le 12/11/2026)<br>2.16 – Get event API (non démarrée : début prévu le 13/11/2026)<br>2.17 – Update event API (non démarrée : début prévu le 16/11/2026)<br>2.18 – Delete event API (non démarrée : début prévu le 17/11/2026)<br>2.19 – Link service to event (non démarrée : début prévu le 18/11/2026)<br>2.23 – Service CRUD API (non démarrée : début prévu le 08/12/2026)<br>2.24 – Service soft delete (non démarrée : début prévu le 11/12/2026)<br>2.25 – Service validation status (non démarrée : début prévu le 14/12/2026)<br>2.26 – Pause service (non démarrée : début prévu le 16/12/2026)<br>2.27 – Services seed and docs (non démarrée : début prévu le 17/12/2026)<br>2.29 – Guest verify API (début prévu le 14/01/2027)<br>2.31 – Guests list API (début prévu le 16/01/2027)<br>2.32 – Seating plan API (début prévu le 19/01/2027)<br>2.33 – Photo upload API (début prévu le 21/01/2027)<br>2.34 – Photo storage (début prévu le 22/01/2027)<br>2.35 – Gallery API (début prévu le 23/01/2027) |
| Serge | 3.6 – Auth API client (mobile) (non démarrée : début prévu le 19/10/2026)<br>3.7 – Reset password screen (mobile) (non démarrée : début prévu le 28/10/2026)<br>3.8 – Change password screen (mobile) (non démarrée : début prévu le 29/10/2026)<br>3.9 – Navigation guards (non démarrée : début prévu le 02/11/2026)<br>3.10 – Role redirect (non démarrée : début prévu le 03/11/2026)<br>3.11 – Auth widget tests (non démarrée : début prévu le 04/11/2026)<br>3.13 – Events API client (non démarrée : début prévu le 19/11/2026)<br>3.14 – Events list screen (non démarrée : début prévu le 20/11/2026)<br>3.15 – Event detail screen (non démarrée : début prévu le 24/11/2026)<br>3.16 – Create event form (non démarrée : début prévu le 26/11/2026)<br>3.17 – Edit event form (non démarrée : début prévu le 30/11/2026)<br>3.18 – Delete event (non démarrée : début prévu le 02/12/2026)<br>3.19 – Event services section (non démarrée : début prévu le 03/12/2026)<br>3.20 – Services API client (non démarrée : début prévu le 14/12/2026)<br>3.21 – Services list screen (non démarrée : début prévu le 15/12/2026)<br>3.22 – Service detail screen (non démarrée : début prévu le 17/12/2026)<br>3.23 – Create service form (début prévu le 05/01/2027)<br>3.24 – Edit and delete service (début prévu le 07/01/2027)<br>3.25 – Attach service to event (début prévu le 08/01/2027) |
| Mehdi Bouydarne | 5.14 – Mettre en place la base de prod avec sauvegardes et tester une restauration (non démarrée : début prévu le 04/11/2026)<br>5.15 – Construire et pousser les images en CI (GitHub Actions, OIDC) (non démarrée : début prévu le 09/11/2026)<br>5.16 – Protéger les branches (non démarrée : début prévu le 12/11/2026)<br>5.17 – Déployer automatiquement le dev depuis develop (non démarrée : début prévu le 16/11/2026)<br>5.18 – Déployer le microservice IA en interne<br>5.19 – Structurer les logs (début prévu le 19/01/2027)<br>5.20 – Créer l’environnement de prod avec approbation manuelle (début prévu le 05/01/2027)<br>5.21 – Écrire la procédure de retour arrière (début prévu le 14/01/2027)<br>5.22 – Mettre en place les healthchecks (début prévu le 22/01/2027)<br>5.23 – Créer le tableau de bord de supervision (début prévu le 26/01/2027)<br>5.24 – Mettre en place les alertes de base (début prévu le 29/01/2027)<br>5.25 – Geler la version de démo (début prévu le 02/02/2027)<br>5.26 – Répéter la démo (début prévu le 04/02/2027) |
| Kesavan | 6.4 – Cookie and CSRF check (non démarrée : début prévu le 09/11/2026)<br>6.5 – Secrets rotation review (non démarrée : début prévu le 10/12/2026)<br>6.6 – Dependency scanning CI (début prévu le 05/01/2027)<br>6.7 – OWASP API audit (début prévu le 11/01/2027)<br>6.8 – Upload security audit (début prévu le 18/01/2027)<br>6.9 – GDPR biometric review (début prévu le 20/01/2027)<br>6.10 – GDPR register (début prévu le 28/01/2027) |

**Points bloquants :** ClickUp ne porte pas de statut « bloqué » : aucun point bloquant n’y est remonté. À traiter en réunion : les 35 tâches non démarrées dont le début était prévu avant le 18/12/2026 (statut peut-être non mis à jour, ou retard réel) et les 21 tâches en revue, dont les cinq PR d’infrastructure (#3 à #7).

**Commentaire général :** l’authentification (back, web, mobile) est le chantier le plus avancé ; les livrables Infrastructure V1 sont en revue ; le MVP de février 2027 suppose de démarrer rapidement les endpoints et écrans Événements et Services.

**Convention d’avancement :** ClickUp ne fournit pas de pourcentage. Avancement par tâche déduit du statut : Terminé / Approuvé = 100 %, En revue = 90 %, En cours = 50 %, À faire = 0 %.
