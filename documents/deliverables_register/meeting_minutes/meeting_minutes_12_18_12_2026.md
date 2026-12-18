# Compte Rendu de Réunion

**Date :** 18 décembre 2026
**Heure :** 11:30
**Participants :** Mehdi Bouydarne, Pierre-Alexis Thiebot, Serge Gaba, Grégoire Vaillant, Paul Decauchy, Kesavan Nagendran, Lucas Guiard
**Absent :** Aucun absent

---

## Objectif de la réunion

Follow-up 2 (FU 2) avec le référent ESP Lucas Guiard : point d'avancement du sprint 2 (en cours jusqu'au 7 février), revue du PLD et des risques identifiés, et préparation de la keynote.

---

## Points abordés

### Avancement par membre

- **Mehdi** :
  - Présente un document de synthèse (écran partagé) qui réunit les points identifiés par Paul et lui côté back et infra.
  - Beaucoup de points étaient déjà prévus pour plus tard.
  - Le point avec la juriste a surtout mis en évidence la partie IA de Pierre-Alexis.
  - Côté infra et flux : les échanges de données sont chiffrés par défaut, donc rien de compliqué à mettre en place.
  - Les écarts repérés par Paul (CGU, etc.) seront mis en place au prochain sprint, ou au suivant.
  - Aucun point bloquant de son côté.
- **Pierre-Alexis** :
  - Développeur back-end et IA. La partie IA est quasiment terminée.
  - Corrige les retours remontés dans 2 à 3 reviews.
  - Boucle légale sur l'IA remontée par Mehdi : les personnes doivent donner leur accord pour que leurs photos soient traitées, mais pour savoir qui a donné son accord, il faut déjà traiter les photos.
  - Prévoit d'étudier les autres applications qui ont cette fonctionnalité (leur modèle légal) pour voir comment elles font.
- **Serge** :
  - Développeur mobile.
  - Tâches d'authentification faites, écrans compris. L'API n'est pas encore intégrée : ce sont pour l'instant des pages vierges pour suivre le flow.
  - Reste à valider (pull request).
  - À venir : les pages des events (détails à confirmer).
- **Grégoire** :
  - Écrans d'authentification mergés sur develop.
  - Beaucoup de gestion de projet, ce qui a pris beaucoup de temps.
  - Le projet est « clean » : chacun a son flow, les tâches sont prêtes, ça avance bien.
  - Encore pas mal de tâches pour février, mais tout le monde est lancé.
  - Précise que beaucoup de tâches sont en review (Serge en aurait environ 7).
- **Paul** :
  - Toute la partie authentification du back est faite, avec les e-mails pour pouvoir tester.
  - API en schema first : toutes les routes sont documentées en YAML. Les types sont disponibles, ce qui permet au front d'avancer sans attendre le back.
  - La base est saine : il peut maintenant avancer sur les parties plus business (organisation d'events), et ça devrait aller beaucoup plus vite.
  - Côté légal : quelques points sur les paiements (selon le prestataire utilisé, transcrit « try », à confirmer). Rien d'impossible ni de bloquant.
  - A fait les reviews sur la partie IA. Avec la partie IA presque finie, Pierre-Alexis pourra aider sur le back.
- **Kesavan** :
  - Développeur cybersécurité.
  - Partie IAM du plan qualité complétée : groupes, droits par défaut, identités des machines, secrets, cycles des accès.
  - Audit des routes d'authentification commencé. Deux failles identifiées et remontées à Paul : absence de limitation des tentatives de connexion, et possibilité d'énumération par e-mail (un compte peut être recréé avec un e-mail déjà existant).

### Rôle de Kesavan (précision de Mehdi)

- Kesavan ne gère pas toute la sécurité : chaque développeur gère la sécurité de sa partie (notamment Paul sur le back).
- Son rôle : tester l'infra et toutes les routes pour trouver des failles et faire des retours, afin d'avoir une sécurité active dans l'équipe.

### Revue du PLD et des risques

- Après le passage de la juriste, l'équipe s'est répartie le travail :
  - Mehdi : infra, devenir des données.
  - Paul : back-end, base de données.
  - Grégoire : vision globale du projet.
- Lucas demande s'ils ont identifié d'autres risques que ceux liés aux photos : rien de bloquant, hormis la question du consentement pour les photos à documenter.
- Paul : tout est faisable, pas de contre-indication.
- Attention soulevée par Lucas sur la réglementation des paiements : une nouvelle régulation sur les factures existerait depuis septembre dernier (facturation électronique, confirmée par Mehdi). À vérifier.
- Lucas : pas de blocage, ce sont des petits points à corriger maintenant avant qu'ils deviennent un problème.
- PLD : rien à redire sur les documents.

### Avancement global et entraide

- Lucas : le pourcentage d'avancement des tâches assignées n'est pas forcément bien réparti, mais l'équipe a maintenant toutes les bases pour accélérer (surtout pour Paul, Serge, Pierre-Alexis et Kesavan).
- Certaines tâches quasi terminées ne sont sans doute pas encore marquées terminées dans le PLD (beaucoup sont en review), donc l'avancement va augmenter.
- Lucas encourage à devenir transverse : si un membre prend plus de temps sur ses tâches, les autres l'aident pour ne pas ralentir.
- L'équipe en avait déjà parlé : si Pierre-Alexis termine plus tôt, il rejoint le back ; idem pour le mobile.

### Demande de Lucas sur le PLD

- La prochaine fois, mettre le tableau de bord résumé par membre en haut du document plutôt qu'en bas. Grégoire est d'accord.

### Démo et prototype

- L'équipe n'a pas de démo à montrer : Grégoire n'a que des écrans Figma. Mehdi ne savait pas qu'une démo était attendue.
- Lucas : une démo n'était pas forcément demandée pour ce follow-up, mais à la keynote une V1 fonctionnelle sera présentée si des éléments sont déjà visibles. Il aurait aimé voir un petit proto, mais ce n'est pas grave.
- Paul : l'équipe prévoit de connecter bientôt les briques pour pouvoir faire des démos, mais pour l'instant tout est encore de leur côté.
- Lucas : quand tout sera connecté, lui envoyer ce qu'il peut tester et il fera des retours.

### Keynote

- Un message avec les attentes sera envoyé avant la fin de la semaine prochaine, avant que l'équipe parte en vacances.
- Attentes : une V1 fonctionnelle, puis surtout une présentation business. Le côté technique sera abordé pendant les questions si besoin.
- Démo : montrer un parcours utilisateur qui donne envie d'utiliser l'appli. Pas de déploiement d'infra devant tout le monde, pas de passage dans les settings.
- Intervenants (question de Kesavan) : au choix de l'équipe.
  - Lucas recommande plutôt un seul speaker, car un changement de speaker casse le rythme.
  - Plusieurs speakers restent possibles s'ils sont bien entraînés, et ça peut ajouter du dynamisme. Mal fait, ça pénalise.
  - Les autres membres peuvent être en support pour compléter un oubli.
  - Pour les questions, tout le monde devra répondre.
- Mehdi : l'organisation convient, car Grégoire porte toute la vision produit.
- Grégoire : la dernière fois, tout le monde avait présenté car le sujet était technique.

### Inscriptions aux follow-ups et keynotes

- Lucas fait le point pour ceux qui sont en IA/Data (pour Grégoire) :
  - Les notes d'« Ompedia » (probablement Homepedia) ont été saisies.
  - Les notes du follow-up de Crash and Learn sont en cours de saisie.
  - Le follow-up 3 et la keynote d'Ompedia sont déjà instanciés ; Crash and Learn le sera aussi, pour pouvoir s'inscrire.
- Pour ceux en cloud sécurité : tout ce qui est follow-up est normalement déjà instancié, inscription possible (Lucas n'est pas sûr).
- Lucas pense qu'il n'y aura peut-être pas d'autre follow-up avant la soutenance (un follow-up aurait « sauté », à confirmer).

### Calendrier de présence

- Paul avait été marqué absent un vendredi après-midi alors qu'il était présent. Lucas vérifie et confirme : Paul est présent.

---

## Décisions prises

- Le PLD est validé par Lucas, sans remarque sur les documents.
- Aucun risque bloquant identifié ; les points légaux (paiements, photos, CGU) sont à traiter maintenant ou aux prochains sprints.
- Un vrai document sur les risques et la viabilité devra être produit.
- Dans les prochains PLD, le tableau de bord résumé par membre sera placé en haut.
- Les membres de l'équipe peuvent devenir transverses pour s'entraider et ne pas ralentir.
- La démo de la keynote sera un parcours utilisateur orienté business (pas d'infra ni de settings).

---

## Répartition des actions

- **Mehdi :**
  - Mettre en place les écarts légaux repérés par Paul (CGU, etc.) au prochain sprint ou au suivant.
  - Vérifier la réglementation sur la facturation électronique (à confirmer, action déduite).

- **Pierre-Alexis :**
  - Terminer les corrections issues des 2 à 3 reviews sur la partie IA.
  - Étudier le modèle légal des autres applications qui traitent des photos (consentement).
  - Rejoindre ensuite le back-end pour aider Paul.

- **Kesavan :**
  - Poursuivre l'audit des routes d'authentification.
  - Suivre les corrections des failles remontées (limitation des connexions, énumération par e-mail) (déduit).

- **Serge :**
  - Valider la pull request de l'authentification mobile.
  - Intégrer l'API.
  - Passer aux pages des events.

- **Paul :**
  - Avancer sur les parties business (organisation d'events).
  - Traiter les failles remontées par Kesavan (limitation des tentatives de connexion, énumération par e-mail) (déduit).
  - Vérifier les points légaux sur les paiements.

- **Grégoire :**
  - Placer le tableau de bord résumé par membre en haut du prochain PLD.
  - Continuer la gestion de projet et les tâches de février.
  - S'inscrire aux follow-ups et keynotes de ses autres projets une fois instanciés (déduit).

---

## Prochaines étapes

- Lucas envoie le message avec les attentes de la keynote avant la fin de la semaine prochaine.
- Rédiger un vrai document sur les risques et la viabilité (responsable non précisé).
- Connecter front, mobile et back pour pouvoir faire des démos, puis envoyer à Lucas de quoi tester pour ses retours.
- Préparer un parcours utilisateur pour la démo de la keynote et s'entraîner (choix du ou des speakers par l'équipe).
- Sprint 2 : poursuite jusqu'au 7 février.
- Lucas part en vacances 2 semaines mais reste joignable par message pour des questions ou une réunion.

---

**Fin de réunion**
