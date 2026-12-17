# Compte Rendu de Réunion

## Date et heure

**Date :** 4 décembre 2026
**Heure :** Non indiqué
**Lieu :** Réunion en présentiel

---

## Participants

**Présents :** Non indiqué
**Absent :** Non indiqué

---

## Points clés de la discussion

### Périmètre du MVP

- MVP prévu en février, fin de sprint le 7.
- À finir au minimum :
  - Users
  - Events
  - Prestations
  - Demandes de prestation (service requests)
- Également au périmètre :
  - Authentification (mobile, web, back)
  - Espace invité (web, back)
  - Architecture / DevOps : Docker, CI/CD, déploiement, monitoring

### Organisation des PR et de ClickUp

- Les PR sont structurées par feature (commits ou PR par feature), en partant des tickets ClickUp.
- Les branches suivent le nom du ticket (`MOOZO-CU-<id>_<Titre>`), récupéré depuis le logo GitHub dans la tâche ClickUp (voir la [décision technique 06](../technical_decisions/decision_06_branch-naming.md)).
- Chacun met ClickUp à jour en fonction de ce qui a été fait.

### Intervention de l'avocate

Le même jour, une avocate est intervenue sur la légalité et la faisabilité du projet (annoncée dans le [compte rendu du 9 octobre](meeting_minutes_09_09_10_2026.md)). Points relevés :

- **DPO** obligatoire si nous utilisons des données sensibles (biométrie).
- Rédaction d'un rapport « legal feasibility report ».
- Lire les licences (pas d'usage commercial).
- Politique de confidentialité : à rédiger en se basant sur les articles 12, 13 et 14 du RGPD.
- Page contact : purge automatique.
- Légalité des avis (Digital Services Act) : expliquer la notation et pourquoi un avis est au-dessus d'un autre (par défaut la date) ; pas d'injure, un avis peut être supprimé s'il ne respecte pas les conditions.
- Digital Fairness Act.
- Rapport de recherche d'antériorité INPI.
- Question à se poser : « est-ce que j'ai un SIA au sein de mon app ».

### Questions légales : répartition

- **Grégoire :** vision globale.
- **Paul :** identifier les points problématiques côté base de données (sessions, cookies, etc.).
- **Mehdi :** définir ce qu'on fait des données (durée de conservation, plan d'action, suppression) ; vérifier les protocoles de transfert des données entre le back (API) et le front, des deux côtés.

---

## Actions à mener

- **Mehdi :** Mettre en place les PR pour l'infra (PR et commits) ; mettre à jour ClickUp en fonction de ce qui a été fait. Questions légales : conservation et suppression des données, protocoles de transfert entre le back et le front.

- **Serge :** Reprendre toutes les PR et mieux les structurer (commits ou PR par feature, en partant des tickets, en suivant la structure des branches `MOOZO-CU-…`) ; mettre à jour ClickUp.

- **Kesavan :** Reprendre le point IAM avec le template créé par Grégoire (`quality_plan/08_iam.md`), puis mettre à jour ClickUp ; reprendre les informations sur le monitoring pour le MVP de février.

- **Paul :** Finir de reprendre les routes de l'API et partager le bundle. Questions légales : points problématiques côté base de données (sessions, cookies, etc.).

- **Grégoire :** Prendre le temps avec Pierre-Alexis pour récupérer les informations sur l'IA. Questions légales : vision globale.

---

**Fin de réunion**
