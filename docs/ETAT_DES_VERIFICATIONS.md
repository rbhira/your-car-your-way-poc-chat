# État de vérification de la PoC du tchat

## Objectif de la démonstration

La PoC du Projet 7, Mission Option B, doit démontrer une fonctionnalité de messagerie entre un client et un conseiller. Elle utilise Angular, Spring Boot, WebSocket/STOMP et PostgreSQL. Le développement de l'application complète de location de voitures reste distinct de ce livrable.

## Résultats observés sur le poste Windows le 2 novembre 2026

| Contrôle | Résultat observé | Source de la preuve |
|---|---|---|
| Affichage de l'interface sur localhost:4200 | Réussi | Capture de l'interface dans Chrome |
| Connexion avec jeton client | Réussi | Essai manuel rapporté |
| Connexion avec jeton conseiller | Réussi | Essai manuel rapporté |
| Envoi et réception de message en temps réel | Réussi | Essai manuel rapporté |
| Historique après actualisation et reconnexion | Réussi | Essai manuel rapporté |
| Connexion avec la touche Entrée | Réussi après correction | Essai manuel rapporté |
| Client sélectionné avec jeton conseiller | Refus attendu observé | Essai manuel rapporté |
| Conseiller sélectionné avec jeton client | Refus attendu observé | Essai manuel rapporté |
| Stockage PostgreSQL | Message du client retrouvé dans `chat_message` | Résultat rapporté de la commande `psql` |

Exemple de message contrôlé : « Bonjour, je souhaite obtenir des renseignements sur une location. » Cette observation montre que le message du client est conservé en base. Elle ne signifie pas que tous les comportements du tchat ont été testés.

## Limites et vérifications complémentaires

Le code comporte des tests automatisés de règles métier et de correspondance des rôles, mais cette note ne prétend pas que l'ensemble de la suite Maven ou Angular a été exécuté sur le poste Windows. Les vérifications détaillées de l'API REST sans jeton, des conversations non autorisées, des messages vides ou trop longs, de la réponse du conseiller et de la résistance en charge ne sont pas confirmées par des comptes rendus d'exécution.

Les mots de passe et jetons choisis pour la démonstration sont enregistrés dans `.env`. Ce fichier est exclu par `.gitignore` et ne doit jamais être publié. La PoC n'a pas été auditée pour une mise en production publique.

## Commande reproductible pour retrouver les messages

Depuis CMD dans le dossier contenant `docker-compose.yml` :

## Vérifications complémentaires du 8 décembre 2026

Les tests suivants ont été effectués manuellement sur un poste Windows avec Docker Desktop. Les trois services de la PoC étaient démarrés : Angular (web), Spring Boot (api) et PostgreSQL 17 (db). Le conteneur PostgreSQL indiquait un état healthy.

### T03 — Réponse du conseiller

Résultat : réussi.

Le conseiller a envoyé un message depuis une session Chrome distincte. Le client l'a reçu sans actualiser sa page. Après actualisation et reconnexion, le message était toujours présent dans l'historique.

### T06 — Requête REST sans jeton

Résultat : réussi pour le scénario testé.

Requête exécutée :

`curl.exe -i http://localhost:8080/api/conversations/1/messages`

Réponse observée : HTTP 403, avec le message « Jeton absent. ».

### T07 — Accès à une autre conversation

Résultat : refus confirmé pour le scénario testé.

Avec le jeton valide du client :
- Conversation 1 : HTTP 200.
- Conversation 2 : HTTP 403.

La PoC ne contient qu'une conversation de démonstration, identifiée par 1. Ce test ne démontre donc pas encore l'isolation entre plusieurs conversations existantes appartenant à des utilisateurs différents.

### T08 — Messages vides et limite de longueur

Résultat : protections de l'interface et de PostgreSQL vérifiées.

L'interface Angular a empêché l'envoi d'un message vide et d'un message contenant uniquement trois espaces.

Un texte de 1 001 lettres A a ensuite été collé dans le champ de saisie. Les messages ont été envoyés, mais la consultation de PostgreSQL a montré que les messages d'identifiants 3, 4, 5 et 6 contenaient exactement 1 000 caractères, et non 1 001.

Une insertion SQL directe de 1 001 caractères dans chat_message a été refusée par PostgreSQL avec l'erreur :

`ERROR: value too long for type character varying(1000)`

Le refus provient ici de la limite VARCHAR(1000). Le test ne démontre pas à lui seul le comportement de la contrainte CHECK.

Les contrôles directs du backend Spring Boot en contournant Angular n'ont pas été réalisés. La validation de T08 reste donc partielle.

### Conclusion

Ces vérifications complètent les essais précédents. Elles apportent des preuves supplémentaires du fonctionnement du tchat, du contrôle d'accès REST et des limites de taille des messages.

Elles ne constituent pas un audit complet de sécurité ni un test de charge. La PoC reste destinée à une démonstration locale et n'est pas considérée comme prête pour la production.

```bat
docker compose exec -T db psql -U ycyw_poc -d ycyw_poc -c "SELECT id, sender, content, created_at FROM chat_message ORDER BY id DESC LIMIT 10;"
```

Cette commande ne modifie pas les données. Pour la soutenance, conserver de préférence une capture anonymisée du résultat et une capture des deux sessions de tchat.
