# Modélisation des données Arcadia

## Dictionnaire des données

### Rôle
- Identifiant du rôle
- Libellé : administrateur, employé ou vétérinaire

### Utilisateur
- Identifiant de l’utilisateur
- Adresse email
- Mot de passe haché
- Compte actif ou désactivé
- Rôle de l’utilisateur

### Habitat
- Identifiant de l’habitat
- Nom
- Description

### Animal
- Identifiant de l’animal
- Prénom
- Race
- Habitat auquel il appartient

### Rapport vétérinaire
- Identifiant du rapport
- État de l’animal
- Détail facultatif sur son état
- Nourriture proposée
- Grammage proposé, en grammes
- Date du passage
- Animal concerné
- Vétérinaire auteur

### Commentaire vétérinaire sur habitat
- Identifiant du commentaire
- Texte du commentaire
- Date du commentaire
- Habitat concerné
- Vétérinaire auteur

### Prise alimentaire
- Identifiant de la prise
- Date et heure
- Nourriture donnée
- Quantité, en grammes
- Animal concerné
- Employé auteur

### Avis
- Identifiant de l’avis
- Pseudo du visiteur
- Texte de l’avis
- Date de soumission
- Statut : en attente, validé ou refusé
- Date de modération, si l’avis a été traité
- Employé ayant modéré l’avis, si applicable

### Service
- Identifiant du service
- Nom
- Description
- Service actif ou désactivé

### Horaire
- Identifiant de l’horaire
- Jour de la semaine
- Heure d’ouverture
- Heure de fermeture

### Demande de contact
- Identifiant de la demande
- Titre
- Description
- Adresse email du visiteur
- Date d’envoi

### Image
- Identifiant de l’image
- Chemin ou URL du fichier
- Texte alternatif
- Ordre d’affichage
- Habitat associé, si l’image illustre un habitat
- Animal associé, si l’image illustre un animal

## Associations et cardinalités

- Un rôle peut être attribué à zéro ou plusieurs utilisateurs.
  Chaque utilisateur possède un seul rôle.

- Un habitat peut accueillir zéro ou plusieurs animaux.
  Chaque animal appartient à un seul habitat.

- Un animal peut avoir zéro ou plusieurs rapports vétérinaires.
  Chaque rapport concerne un seul animal et est rédigé par un seul vétérinaire.

- Un animal peut avoir zéro ou plusieurs prises alimentaires.
  Chaque prise concerne un seul animal et est saisie par un seul employé.

- Un avis peut être en attente, donc sans modérateur, ou être traité par un employé.
  Un employé peut modérer plusieurs avis.

- Chaque habitat et chaque animal doivent posséder au moins une image et peuvent en avoir plusieurs.

- Les services, horaires et demandes de contact sont autonomes.
  Une demande de contact n’est pas liée à un compte, car le visiteur n’en possède pas.

- Un habitat peut recevoir zéro ou plusieurs commentaires vétérinaires.
  Chaque commentaire concerne un seul habitat et est écrit par un seul vétérinaire.

- Un vétérinaire peut écrire zéro ou plusieurs commentaires sur les habitats.

## Modèle logique relationnel

```text
ROLE(
  role_id PK,
  libelle UNIQUE
)

UTILISATEUR(
  utilisateur_id PK,
  email UNIQUE,
  mot_de_passe_hash,
  actif,
  role_id FK -> ROLE.role_id
)

HABITAT(
  habitat_id PK,
  nom UNIQUE,
  description
)

ANIMAL(
  animal_id PK,
  prenom,
  race,
  habitat_id FK -> HABITAT.habitat_id
)

RAPPORT_VETERINAIRE(
  rapport_id PK,
  etat,
  detail_etat nullable,
  nourriture,
  grammage_g,
  date_passage,
  animal_id FK -> ANIMAL.animal_id,
  veterinaire_id FK -> UTILISATEUR.utilisateur_id
)

COMMENTAIRE_HABITAT(
  commentaire_id PK,
  commentaire,
  date_commentaire,
  habitat_id FK -> HABITAT.habitat_id,
  veterinaire_id FK -> UTILISATEUR.utilisateur_id
)

PRISE_ALIMENTAIRE(
  prise_id PK,
  date_alimentation,
  heure_alimentation,
  nourriture,
  quantite_g,
  animal_id FK -> ANIMAL.animal_id,
  employe_id FK -> UTILISATEUR.utilisateur_id
)

AVIS(
  avis_id PK,
  pseudo,
  commentaire,
  date_soumission,
  statut,
  date_moderation nullable,
  employe_moderateur_id FK -> UTILISATEUR.utilisateur_id nullable
)

SERVICE(
  service_id PK,
  nom UNIQUE,
  description,
  actif
)

HORAIRE(
  horaire_id PK,
  jour UNIQUE,
  heure_ouverture nullable,
  heure_fermeture nullable
)

DEMANDE_CONTACT(
  demande_id PK,
  titre,
  description,
  email,
  date_envoi
)

IMAGE(
  image_id PK,
  chemin,
  texte_alternatif,
  ordre,
  habitat_id FK -> HABITAT.habitat_id nullable,
  animal_id FK -> ANIMAL.animal_id nullable
)
```

**Règles métier :**
- Une image est liée à un habitat ou à un animal, jamais aux deux.
- Les champs `veterinaire_id`, `employe_id` et `employe_moderateur_id` référencent `UTILISATEUR`. Le rôle du compte doit correspondre à la fonction exercée.

## Diagramme MCD

```mermaid
erDiagram
    ROLE ||--o{ UTILISATEUR : attribue
    HABITAT ||--o{ ANIMAL : accueille
    ANIMAL ||--o{ RAPPORT_VETERINAIRE : concerne
    UTILISATEUR ||--o{ RAPPORT_VETERINAIRE : redige
    HABITAT ||--o{ COMMENTAIRE_HABITAT : recoit
    UTILISATEUR ||--o{ COMMENTAIRE_HABITAT : redige
    ANIMAL ||--o{ PRISE_ALIMENTAIRE : concerne
    UTILISATEUR ||--o{ PRISE_ALIMENTAIRE : saisit
    UTILISATEUR o|--o{ AVIS : modere
    HABITAT o|--o{ IMAGE : illustre
    ANIMAL o|--o{ IMAGE : illustre

    ROLE {
        int role_id PK
        string libelle
    }
    UTILISATEUR {
        int utilisateur_id PK
        string email
        string mot_de_passe_hash
    }
    HABITAT {
        int habitat_id PK
        string nom
    }
    ANIMAL {
        int animal_id PK
        string prenom
        string race
    }
    RAPPORT_VETERINAIRE {
        int rapport_id PK
        date date_passage
        string etat
    }
    COMMENTAIRE_HABITAT {
        int commentaire_id PK
        date date_commentaire
    }
    PRISE_ALIMENTAIRE {
        int prise_id PK
        date date_alimentation
        time heure_alimentation
    }
    AVIS {
        int avis_id PK
        string statut
    }
    IMAGE {
        int image_id PK
        string chemin
    }
    SERVICE {
        int service_id PK
        string nom
    }
    HORAIRE {
        int horaire_id PK
        string jour
    }
    DEMANDE_CONTACT {
        int demande_id PK
        string email
    }
```
>Une image est liée soit à un habitat, soit à un animal, jamais aux deux. Chaque habitat et chaque animal doivent avoir au moins une image. Les services, horaires et demandes de contact ne sont pas reliés aux autres entités.
>
> Seuls les vétérinaires rédigent des rapports et commentaires ; seuls les employés saisissent l’alimentation ou modèrent les avis.
