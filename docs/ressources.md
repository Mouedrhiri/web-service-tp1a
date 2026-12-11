# Orbitale ressources

Nom : Mohammed Ouedrhiri
Binôme : à compléter
Date : 10/12/2026

## 1 Les ressources

| Ressource | C'est quoi | Attributs | Qui la crée | Qui la lit |
|---|---|---|---|---|
| événement | Un événement avec des places à vendre | id, organizerId, title, description, startsAt, location, capacity, price, status, remaining | L'organisateur | Les visiteurs et les clients |
| Billet | Une place achetée pour un événement | id, eventId, orderId, code, price, status | Le serveur quand la commande est confirmée | L'acheteur et les bornes autorisées |
| Commande | Un achat de billets | id, userId, eventId, quantity, total, status, createdAt | Le client | Le client concerné et l'organisateur |
| Utilisateur | Une personne qui achète ou organise | id, name, email, role | La personne à l'inscription | La personne concernée |
| Scan | La trace du passage d'un billet à l'entrée | id, ticketId, terminalId, gate, scannedAt | La borne | La borne et l'organisateur |

`remaining` donne le nombre de places restantes
Le serveur le calcule avec la capacité et les billets actifs
On renvoie jamais le mot de passe dans les réponses

Pour faire simple une commande concerne un seul événement
Les billets sont créés quand la commande est confirmée
Un billet donne une place sans numéro de siège

## 2 Les relations

- Un utilisateur peut organiser 0 à plusieurs événements et un événement a un seul organisateur
- Un utilisateur peut passer 0 à plusieurs commandes et chaque commande a un seul acheteur
- Un événement peut avoir 0 à plusieurs commandes et billets
- Une commande en attente peut avoir 0 billet puis une commande confirmée a au moins 1 billet
- Chaque billet appartient à une seule commande et à un seul événement
- Un billet peut avoir 0 ou 1 scan accepté et un scan concerne un seul billet

```mermaid
erDiagram
    UTILISATEUR ||--o{ EVENEMENT : organise
    UTILISATEUR ||--o{ COMMANDE : passe
    EVENEMENT ||--o{ COMMANDE : concerne
    EVENEMENT ||--o{ BILLET : propose
    COMMANDE ||--o{ BILLET : contient
    BILLET ||--o| SCAN : possede
```

Les billets ont le même eventId que leur commande
On garde le prix payé même si le tarif change après
Les scans refusés sont pas enregistrés dans ce modèle

## 3 Les endpoints

| Méthode | URI | Rôle | Succès | Erreurs possibles |
|---|---|---|---|---|
| GET | /v1/events | Lister les événements | 200 | 422 : filtre invalide |
| POST | /v1/events | Créer un événement | 201 + Location: /v1/events/{eventId} | 401 : connexion requise ; 403 : rôle insuffisant ; 422 : capacité ou date invalide |
| GET | /v1/events/{eventId} | Lire un événement | 200 | 404 : événement introuvable |
| PATCH | /v1/events/{eventId} | Modifier certains champs d'un événement | 200 | 403 : autre organisateur ; 404 : événement introuvable ; 422 : valeur invalide ; 409 : capacité inférieure au nombre de billets actifs |
| DELETE | /v1/events/{eventId} | Supprimer un événement sans commande | 204 sans corps | 403 : autre organisateur ; 404 : événement introuvable ; 409 : des commandes existent déjà |
| POST | /v1/orders | Créer une commande avec eventId et quantity | 201 + Location: /v1/orders/{orderId} | 401 : connexion requise ; 404 : événement introuvable ; 422 : quantité invalide ; 409 : événement complet ou fermé |
| GET | /v1/orders/{orderId} | Lire une commande | 200 | 401 : connexion requise ; 403 : accès interdit ; 404 : commande introuvable |
| PATCH | /v1/orders/{orderId} | Annuler une commande | 200 | 403 : accès interdit ; 404 : commande introuvable ; 422 : statut invalide ; 409 : billet déjà utilisé |
| GET | /v1/orders/{orderId}/tickets | Lister les billets d'une commande | 200, avec une liste éventuellement vide | 403 : accès interdit ; 404 : commande introuvable |
| GET | /v1/tickets/{ticketId} | Lire un billet | 200 | 403 : accès interdit ; 404 : billet introuvable |
| POST | /v1/scans | Valider un billet et garder le scan | 201 + Location: /v1/scans/{scanId} | 401 : borne non authentifiée ; 403 : borne non autorisée pour cet événement ; 404 : billet introuvable ; 409 : billet utilisé ou annulé ; 422 : données manquantes |
| GET | /v1/scans/{scanId} | Lire un scan | 200 | 403 : accès interdit ; 404 : scan introuvable |

Exemple pour filtrer les événements `/v1/events?status=published`

On envoie du JSON avec `Content-Type: application/json`
Les erreurs sont au format `application/problem+json` avec type title status et detail

Exemple pour créer une commande

```json
{
  "eventId": "evt-1",
  "quantity": 2
}
```

Le serveur prend l'utilisateur connecté et calcule le prix total
Le client peut pas choisir lui même son prix

Exemple pour scanner un billet

```json
{
  "ticketId": "billet-1",
  "gate": "A"
}
```

Le serveur ajoute la date et retrouve la borne avec sa connexion
Il vérifie le billet et le passe en utilisé en une seule opération
Comme ça deux bornes peuvent pas accepter le même billet en même temps

## 4 Mes choix

### Pourquoi PATCH

Je prends `PATCH` car je veux modifier juste une partie de l'événement comme le titre
Avec `PUT` il faudrait renvoyer toutes les infos de l'événement

### Annuler une commande

Je fais `PATCH /v1/orders/{orderId}` avec `{"status":"cancelled"}`
Comme ça on garde la commande dans l'historique et ses billets marchent plus
Si un billet a déjà été utilisé on refuse avec 409

### Les bornes

La borne fait `POST /v1/scans` pour créer un scan
ça garde une trace du billet de la borne de l'heure et de la porte
Si le billet est déjà utilisé on répond 409 sans créer un autre scan

## 5 Questions pour Camille

- Est ce qu'une commande pourra avoir plusieurs événements
- Combien de temps on garde les places avant le paiement
- Comment on rembourse une commande annulée
- Est ce qu'on doit garder les scans refusés
- Comment les bornes font quand il y a plus de réseau
