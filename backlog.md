# Backlog Arcadia

## Priorités

- P0 : fondations et règles de gestion
- P1 : parcours principal et fonctionnalités essentielles
- P2 : fonctionnalités complémentaires

## Fonctionnalités

| Priorité | Fonctionnalité | Rôle | US |
|---|---|---|---|
| P0 | Définir les rôles et les droits | Tous | Toutes |
| P0 | Créer le modèle des données | Tous | Toutes |
| P1 | Consulter les habitats et animaux | Visiteur | 1, 2, 4 |
| P1 | Consulter les services | Visiteur | 1, 2, 3 |
| P1 | Voir l’état vétérinaire d’un animal | Visiteur | 4 |
| P1 | Soumettre un avis | Visiteur | 5 |
| P1 | Contacter le zoo | Visiteur | 10 |
| P1 | Gérer les comptes employés et vétérinaires | Administrateur | 6, 9 |
| P1 | Gérer les habitats, animaux, services et horaires | Administrateur | 6 |
| P1 | Consulter les rapports vétérinaires | Administrateur | 6 |
| P1 | Modérer les avis | Employé | 5, 7 |
| P1 | Saisir l’alimentation des animaux | Employé | 7 |
| P1 | Créer les rapports vétérinaires | Vétérinaire | 8 |
| P1 | Commenter l’état des habitats | Vétérinaire | 8 |
| P1 | Consulter les prises alimentaires | Vétérinaire | 8 |
| P1 | Compter les consultations | Visiteur | 11 |
| P1 | Afficher les statistiques | Administrateur | 11 |
| P1 | Mettre en place les tests et le déploiement | Tous | Toutes |

## Règles de gestion

- Un visiteur peut consulter les pages publiques.
- Un visiteur ne peut pas créer de compte.
- Seul l’administrateur crée les comptes employé et vétérinaire.
- Seul l’administrateur possède le rôle administrateur.
- Le mot de passe n’est jamais affiché ou envoyé par mail.
- L’administrateur et l’employé peuvent modifier les services.
- Un avis reste masqué tant qu’il n’est pas validé.
- Un rapport vétérinaire doit être conservé dans l’historique.
- Une prise alimentaire conserve sa date, son heure, son auteur et sa quantité.
- Les statistiques de consultation sont stockées dans MongoDB.

## Premier parcours vertical

1. L’administrateur crée un habitat.
2. L’administrateur crée un animal dans cet habitat.
3. Le vétérinaire ajoute un rapport vétérinaire.
4. Le visiteur consulte la fiche de l’animal.
5. MongoDB augmente le compteur de consultation.
6. L’administrateur consulte le classement des animaux.