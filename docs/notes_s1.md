# TP S1 — Lire le Web avant de l'écrire

Nom : Mohammed Ouedrhiri  
Binôme : à compléter si travail à deux  
Date : 10/12/2026

## Étape 0 — Préparation

`curl.exe --version` affiche curl 8.21.0. Sous PowerShell, j'utilise `curl.exe` pour éviter la confusion avec `Invoke-WebRequest`.

Le dossier `docs/` contient les réponses et le modèle de ressources. Le dépôt Git est initialisé localement. Le dépôt distant et le push restent à faire : aucune adresse GitHub ou GitLab n'est fournie dans le dossier du TP.

`jq` est facultatif : on peut lire directement le JSON renvoyé ou utiliser `py -m json.tool` pour l'indenter.

## Étape 1 — Anatomie d'un échange HTTP

Commande utilisée :

```powershell
curl.exe -v https://api.github.com/repos/nodejs/node -o NUL
```

La ligne de requête et la ligne de statut relevées sont :

```http
GET /repos/nodejs/node HTTP/1.1
HTTP/1.1 200 OK
```

La méthode est `GET`, la cible est `/repos/nodejs/node` et la version négociée ici est HTTP/1.1. Le statut `200` indique que la lecture a réussi.

| En-tête relevé | Valeur | Rôle |
|---|---|---|
| Content-Type | application/json; charset=utf-8 | Indique que le corps contient du JSON encodé en UTF-8. |
| Cache-Control | public, max-age=60, s-maxage=60 | Autorise les caches privés et partagés à réutiliser cette réponse pendant 60 secondes. |
| ETag | W/"dbd699e9616e5b2c88cf435df7fe85341e23c59ea30997d0e8435129c59efc17" | Identifie une version de la représentation pour vérifier si elle a changé. |
| X-RateLimit-Remaining | 58 | Donne le nombre de requêtes restantes dans le quota courant. |

Les valeurs peuvent changer d'un appel à l'autre. Le préfixe `W/` indique un ETag faible : il ne garantit pas que les réponses sont identiques octet par octet.

Quand le quota arrive à zéro, les nouveaux appels concernés sont refusés avec `403` ou `429`. Il faut attendre la date indiquée par `X-RateLimit-Reset` et respecter `Retry-After` s'il est présent. Sans authentification, le quota principal est de 60 requêtes par heure et par adresse IP.

## Étape 2 — Cache conditionnel

Pour refaire la manipulation dans PowerShell sans recopier l'ETag à la main :

```powershell
$headers = curl.exe -sS -I https://api.github.com/repos/nodejs/node
$etagLine = $headers | Where-Object { $_ -match '^ETag:' }
$etag = ($etagLine -replace '^ETag:\s*', '').Trim()
curl.exe -sS -i -H "If-None-Match: $etag" https://api.github.com/repos/nodejs/node
```

La requête conditionnelle testée a renvoyé `304 Not Modified`, avec un corps vide. Le serveur indique que la version envoyée dans `If-None-Match` correspond toujours à la ressource. Le client peut donc réutiliser le corps déjà enregistré dans son cache.

Pour une application mobile, cela réduit les données téléchargées et le temps de transfert. Pour le quota GitHub, une réponse `304` ne consomme pas le quota principal si la requête est correctement authentifiée. Dans l'essai sans jeton, le compteur est passé de 57 à 56 malgré le `304` : le gain de quota n'est donc pas automatique.

## Étape 3 — Les erreurs

Les requêtes ci-dessous ont été exécutées sans jeton d'authentification.

| API | Requête | Statut observé | Corps | Information utile pour corriger |
|---|---|---|---|---|
| GitHub | GET /repos/nodejs/ce-depot-n-existe-pas | 404 Not Found | JSON avec message, documentation_url et status | Le dépôt est introuvable : vérifier son nom et son accès. |
| GitHub | DELETE /repos/nodejs/node | 401 Unauthorized | JSON avec message: Requires authentication, documentation_url et status | Il manque une authentification. Supprimer un dépôt demande aussi des droits adaptés. |
| API Géo | GET /communes?codePostal=abc | 200 OK | Liste JSON vide : [] | Rien n'explique que le code postal a un mauvais format. |

Les deux erreurs GitHub appartiennent à la famille `4xx`, donc elles concernent la requête ou les droits du client. Une erreur `5xx` indiquerait un problème du serveur ; aucune n'a été observée ici.

Les deux API n'utilisent pas un format d'erreur commun sur ces exemples. Le format GitHub est plus utile car il donne un message et un lien de documentation.

Le cas discutable attendu par le TP est `codePostal=abc` : le serveur répond `200` alors que le filtre a un format invalide. Je préférerais `422` avec une explication pour distinguer une erreur de saisie d'une recherche valide sans résultat. Une liste vide peut toutefois être un choix de l'API si elle traite toute valeur comme une recherche sans imposer de validation.

Proposition de réécriture au format RFC 9457, pour cette erreur de filtre :

```http
HTTP/1.1 422 Unprocessable Content
Content-Type: application/problem+json
```

```json
{
  "type": "https://example.com/problems/invalid-postal-code",
  "title": "Code postal invalide",
  "status": 422,
  "detail": "Le paramètre codePostal doit contenir exactement cinq chiffres.",
  "instance": "/communes?codePostal=abc"
}
```

L'adresse sous `example.com` est une adresse d'exemple pour cette proposition, pas une documentation existante de l'API Géo.

## Étape 4 — Collections, filtres et pagination

```powershell
curl.exe -sS "https://geo.api.gouv.fr/communes?nom=Lyon&fields=nom,code,population"
curl.exe -sS -I "https://api.github.com/repos/nodejs/node/issues?per_page=5"
```

Avec l'API Géo, les filtres sont dans les paramètres de l'URL. `nom=Lyon` recherche des communes par leur nom et `fields=nom,code,population` sélectionne les champs demandés. La recherche peut retourner plusieurs communes : elle ne fait pas uniquement une égalité exacte sur le nom.

La réponse observée contient notamment Lyon, avec le code `69123` et une population de `519127`. Un champ technique `_score` est aussi présent dans les résultats de cette recherche.

Avec GitHub, la page suivante est indiquée dans l'en-tête `Link`, avec la relation `rel="next"`. L'appel a bien renvoyé un lien contenant `per_page=5`, un curseur `after` et `page=2`. Il faut suivre l'URL fournie plutôt que la reconstruire soi-même.

Cet en-tête permet de garder une liste JSON simple dans le corps. Un client ou un outil peut lire les informations de pagination de la même façon sur plusieurs collections, sans dépendre de la structure de chaque objet métier.

## Étape 5 — Négociation de contenu

```powershell
curl.exe -sS -H "Accept: application/vnd.github.raw+json" https://api.github.com/repos/nodejs/node/readme
curl.exe -sS -H "Accept: application/vnd.github.html+json" https://api.github.com/repos/nodejs/node/readme
```

Les deux appels ont renvoyé `200`. Le premier renvoie le texte Markdown du README, qui commence par `# Node.js`. Le second renvoie le rendu HTML, avec notamment une balise `<div>` et un titre `<h1>`.

C'est l'en-tête de requête `Accept` qui demande le format. L'en-tête de réponse `Content-Type` indique le format réellement envoyé. Les noms des formats GitHub finissent ici par `+json`, mais les corps reçus dans ces deux essais sont bien du texte brut et du HTML.

Si le serveur ne peut fournir aucun des formats demandés et applique la négociation stricte, il répond `406 Not Acceptable`.

## Étape 6 — Échelle de Richardson

| API | Niveau retenu | Justification |
|---|---|---|
| GitHub REST API | Niveau 2, avec des éléments du niveau 3 | GET /repos/nodejs/node renvoie 200 ; un dépôt absent renvoie 404 ; les ressources ont leurs propres URI. Les objets contiennent des URL liées et la pagination fournit Link avec rel="next". |
| API Géo | Niveau 2 pour cette API de consultation | GET /communes?nom=Lyon cible une collection et renvoie 200. Les méthodes et ressources suivent le modèle HTTP de lecture, mais les résultats observés ne proposent pas de liens pour découvrir d'autres opérations. |
| JSONPlaceholder, exemple complémentaire public | Niveau 2 | GET /posts/1 renvoie 200 et un objet avec id, userId, title et body. L'API documente aussi POST /posts, PATCH /posts/1 et DELETE /posts/1 ; le corps observé ne fournit pas de liens de navigation. |

Pour la troisième API, JSONPlaceholder sert ici d'exemple public testé, sans supposer un projet personnel ou une API d'entreprise. Le classement porte sur les fonctionnalités observées et documentées : une seule requête GET ne suffit pas à démontrer tous les comportements d'une API.

GitHub possède de l'hypermédia, mais la présence de quelques URL ne prouve pas à elle seule que toutes les actions possibles sont découvrables selon l'état de la ressource. C'est pour cela que je retiens le niveau 2 avec des éléments du niveau 3 plutôt qu'un niveau 3 complet.

## Mise en commun — Les bornes

Je commencerais avec une API REST et `POST /v1/scans`, commune aux différents clients. Il faut mesurer le temps de réponse pour vérifier l'objectif de 300 ms : le choix du protocole seul ne le garantit pas. En cas de coupure, il faut définir une règle métier pour le contrôle hors ligne et le risque qu'un billet soit utilisé sur plusieurs bornes.

## Sources

- Énoncé `tp_enonce.pdf`, support `support.pdf` et fiches du dossier `ressources/`.
- [GitHub — Requêtes conditionnelles et bonnes pratiques](https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api).
- [GitHub — Limites de requêtes](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api).
- [API Géo — Recherche de communes](https://geo.api.gouv.fr/decoupage-administratif/communes).
- [JSONPlaceholder — Guide des méthodes disponibles](https://jsonplaceholder.typicode.com/guide/).
