# Capture-The-Flag
Projet base de données
choix du sujet 1

# Projet de base de données – Plateforme CTF

## 1. Présentation du projet

Ce projet consiste à concevoir une base de données pour une plateforme de compétitions de cybersécurité de type Capture The Flag (CTF).

La plateforme doit permettre de gérer les participants, les équipes, les événements, les épreuves, les soumissions de flags ainsi que les indices. Elle doit également permettre de calculer les scores et d'établir le classement des équipes pour chaque événement.

## 2. Modèle conceptuel de données (MCD)

### 2.1. Représentation du MCD

<img width="1730" height="1496" alt="image" src="https://github.com/user-attachments/assets/d2e77636-7dd2-472b-a6f0-e5288e219be6" />


Le modèle conceptuel de données a été réalisé à l'aide du logiciel Looping, en respectant les règles de gestion définies dans le cahier des charges.

### 2.2. Justification des choix de modélisation

#### Héritage entre Participant, Joueur et Organisateur

L'utilisation de l'héritage permet de centraliser les informations communes aux joueurs et aux organisateurs, tout en distinguant leurs responsabilités au sein de la plateforme.
La contrainte d'exclusion et de totalité (XT) permet de respecter la règle selon laquelle chaque participant possède obligatoirement un seul rôle : joueur ou organisateur.
Cette modélisation évite la duplication des attributs communs.

#### Appartenance à une équipe

L'utilisation d'une association avec l'attribut date_adhesion permet de représenter la date à laquelle un joueur rejoint une équipe.
Cette date caractérise la relation entre le joueur et son équipe.
Les cardinalités (0,1) du côté Joueur et (1,5) du côté Équipe permettent de respecter les contraintes relatives à la composition des équipes.

#### Distinction entre membre et capitaine

La séparation entre les associations APPARTENIR et ETRE_CAPITAINE permet de distinguer le rôle de capitaine de celui de simple membre.
Une contrainte supplémentaire doit garantir que le capitaine appartient effectivement à l'équipe qu'il dirige.

#### Inscription aux événements

L'utilisation d'une association avec attributs entre Équipe et Événement permet de représenter les inscriptions sans créer d'entité supplémentaire.
La date d'inscription dépend à la fois de l'équipe et de l'événement concerné. Elle appartient donc à cette association.

#### Disqualification d'une équipe

L'utilisation d'une association ternaire entre Organisateur, Équipe et Événement permet d'identifier l'organisateur responsable de la disqualification, l'équipe concernée ainsi que l'événement auquel elle se rapporte.
Cette association permet également de conserver la date et le motif de la disqualification.
Une contrainte supplémentaire doit garantir qu'une équipe est inscrite à l'événement avant de pouvoir en être disqualifiée.

#### Modélisation des soumissions

L'utilisation d'une entité plutôt que d'une association avec attributs permet de distinguer plusieurs tentatives effectuées par un même joueur sur une même épreuve.
Chaque soumission possède ainsi sa propre identité, ce qui permet de conserver l'historique des tentatives, qu'elles soient valides ou invalides.
L'association entre Soumission et Équipe permet également de conserver l'équipe représentée au moment de la tentative, même si le joueur change ultérieurement d'équipe.

#### Modélisation des domaines

L'utilisation d'une entité Domaine plutôt que d'un simple attribut de l'épreuve permet de centraliser les domaines de la cybersécurité.
Ce choix évite la répétition des noms de domaines, facilite leur gestion et garantit une classification cohérente des épreuves.

#### Modélisation des indices

L'utilisation d'une entité Indice permet d'associer plusieurs indices à une même épreuve, chacun possédant son propre texte et son propre coût en points.
L'association DEBLOQUER entre Équipe et Indice permet de conserver la date de déblocage et d'identifier les indices utilisés par chaque équipe.

#### Calcul des scores et du classement

Le score et le classement ne sont pas directement stockés dans la base de données, car ils peuvent être calculés à partir des soumissions valides, des indices débloqués et des disqualifications.
Ce choix permet d'éviter la redondance des données et les incohérences liées à la mise à jour des scores.
Le calcul doit garantir qu'une épreuve validée plusieurs fois par une même équipe ne rapporte des points qu'une seule fois.
En cas d'égalité, la date et l'heure auxquelles les équipes ont atteint leur score permettent de les départager.


