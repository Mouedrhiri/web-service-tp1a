# Orbitale — Ressources et endpoints

Nom : Mohammed Ouedrhiri  
Binôme : à compléter si travail à deux  
Date : 10/12/2026

## 1. Ressources métier

| Ressource | Description | Attributs principaux | Qui la crée ? | Qui la lit ? |
|---|---|---|---|---|
| Événement | Un événement pour lequel on vend des billets. | id, organizerId, title, description, startsAt, location, capacity, price, status, remaining | L'organisateur | Les visiteurs, les clients et l'organisateur |
| Billet | Un droit d'entrée pour un événement, obtenu avec une commande. | id, eventId, orderId, code, price, status | Le serveur après confirmation de la commande | L'acheteur, l'organisateur et la borne autorisée |
| Commande | Un achat de billets effectué par un utilisateur. | id, userId, eventId, quantity, total, status, createdAt | Le client, depuis le site ou l'application | Son propriétaire et l'organisateur concerné |
| Utilisateur | Une personne qui achète des billets ou organise des événements. | id, name, email, role | La personne lors de son inscription | La personne concernée ; l'organisateur accède seulement aux informations nécessaires |
| Scan | La trace d'une entrée validée par une borne. | id, ticketId, terminalId, gate, scannedAt | La borne, via l'API | La borne concernée et l'organisateur |

`remaining` est calculé avec la capacité et les billets actifs. Le mot de passe et son empreinte ne sont jamais renvoyés dans les réponses.

Pour ce premier modèle, une commande concerne un seul événement. Elle contient une quantité demandée, puis les billets sont créés à sa confirmation. Un billet correspond à une place, sans placement numéroté.

## 2. Relations

- Un utilisateur peut organiser zéro à plusieurs événements. Un événement a un seul organisateur.
- Un utilisateur peut passer zéro à plusieurs commandes. Une commande appartient à un seul utilisateur.
- Un événement peut avoir zéro à plusieurs commandes et billets. Chaque commande et chaque billet concernent un seul événement.
- Une commande en attente peut ne pas encore avoir de billet. Une commande confirmée contient un ou plusieurs billets, chacun rattaché à cette commande.
- Un billet a zéro ou un scan accepté. Un scan concerne un seul billet. Les tentatives refusées ne créent pas de scan dans ce modèle.

```mermaid
erDiagram
    UTILISATEUR ||--o{ EVENEMENT : organise
    UTILISATEUR ||--o{ COMMANDE : passe
    EVENEMENT ||--o{ COMMANDE : concerne
    EVENEMENT ||--o{ BILLET : propose
    COMMANDE ||--o{ BILLET : contient
    BILLET ||--o| SCAN : possede
```

Les billets d'une commande ont le même `eventId` que cette commande. Leur prix est conservé au moment de l'achat, même si le tarif de l'événement change ensuite.

## 3. Endpoints

| Méthode | URI | Rôle | Succès | Erreurs possibles |
|---|---|---|---|---|
| GET | /v1/events | Lister les événements | 200 | 422 : filtre invalide |
| POST | /v1/events | Créer un événement | 201 + Location: /v1/events/{eventId} | 401 : connexion requise ; 403 : rôle insuffisant ; 422 : capacité ou date invalide |
| GET | /v1/events/{eventId} | Lire un événement | 200 | 404 : événement introuvable |
| PATCH | /v1/events/{eventId} | Modifier certains champs d'un événement | 200 | 403 : autre organisateur ; 404 : événement introuvable ; 422 : valeur invalide ; 409 : capacité inférieure au nombre de billets actifs |
| DELETE | /v1/events/{eventId} | Supprimer un événement sans commande | 204, sans corps | 403 : autre organisateur ; 404 : événement introuvable ; 409 : des commandes existent déjà |
| POST | /v1/orders | Créer une commande avec eventId et quantity | 201 + Location: /v1/orders/{orderId} | 401 : connexion requise ; 404 : événement introuvable ; 422 : quantité invalide ; 409 : événement complet ou fermé |
| GET | /v1/orders/{orderId} | Lire une commande | 200 | 401 : connexion requise ; 403 : accès interdit ; 404 : commande introuvable |
| PATCH | /v1/orders/{orderId} | Annuler une commande en modifiant son statut | 200 | 403 : accès interdit ; 404 : commande introuvable ; 422 : statut invalide ; 409 : billet déjà utilisé |
| GET | /v1/orders/{orderId}/tickets | Lister les billets d'une commande | 200, avec une liste éventuellement vide | 403 : accès interdit ; 404 : commande introuvable |
| GET | /v1/tickets/{ticketId} | Lire un billet | 200 | 403 : accès interdit ; 404 : billet introuvable |
| POST | /v1/scans | Valider un billet et enregistrer son passage | 201 + Location: /v1/scans/{scanId} | 401 : borne non authentifiée ; 403 : borne non autorisée pour cet événement ; 404 : billet introuvable ; 409 : billet utilisé ou annulé ; 422 : données manquantes |
| GET | /v1/scans/{scanId} | Lire un scan | 200 | 403 : accès interdit ; 404 : scan introuvable |

Exemple de filtre : `/v1/events?status=published`. Les créations se font avec un corps JSON et `Content-Type: application/json`. Les erreurs utilisent `application/problem+json` avec `type`, `title`, `status` et `detail`.

Pour créer une commande, le client envoie par exemple :

```json
{
  "eventId": "evt-1",
  "quantity": 2
}
```

Le serveur récupère l'utilisateur connecté et calcule le total. Le client ne choisit pas lui-même le prix ni le propriétaire de la commande.

Pour un scan, la borne envoie :

```json
{
  "ticketId": "billet-1",
  "gate": "A"
}
```

Le serveur identifie la borne avec son authentification et ajoute la date du scan. Il vérifie et marque le billet comme utilisé dans une même opération pour éviter que deux bornes l'acceptent en même temps.

## 4. Choix de conception

### Pourquoi PATCH pour modifier un événement ?

Je choisis `PATCH` parce qu'on peut vouloir changer seulement le titre ou la date. On envoie uniquement les champs concernés, alors qu'un `PUT` remplacerait toute la représentation de l'événement.

### Comment annuler une commande ?

On utilise `PATCH /v1/orders/{orderId}` avec le corps `{"status":"cancelled"}`. La commande reste dans l'historique et ses billets deviennent inutilisables, sans ajouter un verbe dans l'URI. Dans ce modèle, l'annulation est refusée si un billet de la commande a déjà été utilisé.

### Quelle ressource exposer aux bornes ?

La borne crée un scan avec `POST /v1/scans`. Cela permet de garder une trace du billet, de la borne, de l'heure et de la porte. Si le billet est déjà utilisé, l'API répond `409` et ne crée pas de nouveau scan.

## 5. Questions ouvertes pour Camille

- Une commande pourra-t-elle contenir des billets pour plusieurs événements ?
- Pendant combien de temps garde-t-on les places d'une commande en attente ?
- Quelles sont les règles de remboursement après une annulation ?
- Faut-il garder aussi les tentatives de scan refusées ?
- Comment doivent fonctionner les bornes quand la connexion est coupée ?
