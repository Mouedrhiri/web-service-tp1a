# TP S1 REST

Nom : Mohammed Ouedrhiri
Binôme : à compléter
Date : 10/12/2026

## 0 Préparer le poste

J'utilise `curl.exe` sur PowerShell
La version installée est 8.21.0
Pas besoin de jq pour lire les petites réponses JSON

Le dossier docs et le dépôt Git local sont créés
Dépôt du TP https://github.com/Mouedrhiri/web-service-tp1a

## 1 Lire une requête HTTP

Ma requête

```powershell
curl.exe -v https://api.github.com/repos/nodejs/node -o NUL
```

Les lignes obtenues

```http
GET /repos/nodejs/node HTTP/1.1
HTTP/1.1 200 OK
```

`GET` sert à lire les infos du dépôt
`/repos/nodejs/node` est la ressource demandée
Ici la version est HTTP/1.1 et le code 200 veut dire que ça a marché

| En-tête | Valeur relevée | A quoi ça sert |
|---|---|---|
| Content-Type | application/json; charset=utf-8 | La réponse est du JSON en UTF-8 |
| Cache-Control | public, max-age=60, s-maxage=60 | On peut garder la réponse en cache pendant 60 secondes |
| ETag | W/"dbd699e9616e5b2c88cf435df7fe85341e23c59ea30997d0e8435129c59efc17" | Sert à voir si les données ont changé |
| X-RateLimit-Remaining | 58 | Il reste 58 appels dans le quota |

Quand le quota arrive à 0 GitHub peut répondre 403 ou 429
Il faut attendre le moment donné par `X-RateLimit-Reset` ou le délai de `Retry-After` si présent
Sans connexion le quota est de 60 appels par heure et par IP

## 2 Le cache

Je récupère l'ETag puis je le renvoie avec `If-None-Match`

```powershell
$headers = curl.exe -sS -I https://api.github.com/repos/nodejs/node
$etagLine = $headers | Where-Object { $_ -match '^ETag:' }
$etag = ($etagLine -replace '^ETag:\s*', '').Trim()
curl.exe -sS -i -H "If-None-Match: $etag" https://api.github.com/repos/nodejs/node
```

Le test a donné `304 Not Modified`
Le corps est vide car les données ont pas changé
L'appli utilise donc la réponse qu'elle a déjà gardée

Sur mobile ça évite de tout télécharger encore une fois
ça économise des données et du temps
Chez GitHub le 304 économise le quota principal quand la requête est authentifiée
Dans le test sans jeton le compteur est quand même passé de 57 à 56

## 3 Les erreurs

Mes requêtes sont faites sans jeton

| API | Requête | Code reçu | Corps reçu | Ce qui aide à corriger |
|---|---|---|---|---|
| GitHub | GET /repos/nodejs/ce-depot-n-existe-pas | 404 | JSON avec message Not Found et documentation_url | Vérifier le nom du dépôt |
| GitHub | DELETE /repos/nodejs/node | 401 | JSON avec message Requires authentication et documentation_url | Il faut se connecter et avoir les droits |
| API Géo | GET /communes?codePostal=abc | 200 | [] | Rien ne dit que le code postal est mal écrit |

Les codes 4xx sont des erreurs du côté client
Les codes 5xx sont des problèmes du serveur
Ici il y a pas eu de 5xx

Les API ont pas le même format d'erreur
GitHub aide plus car il donne un message et un lien vers la doc

Le cas qui pose problème dans le TP est `codePostal=abc`
Je mettrais 422 car abc est pas un code postal valide
Avec 200 et une liste vide on sait pas si la recherche est mauvaise ou si elle trouve juste rien
L'API peut quand même avoir choisi de traiter ce filtre comme une recherche sans résultat

Ma proposition au format RFC 9457

```http
HTTP/1.1 422 Unprocessable Content
Content-Type: application/problem+json
```

```json
{
  "type": "https://example.com/problems/invalid-postal-code",
  "title": "Code postal invalide",
  "status": 422,
  "detail": "Le code postal doit avoir 5 chiffres",
  "instance": "/communes?codePostal=abc"
}
```

Le lien example.com est juste un exemple pour cet exercice

## 4 Les filtres et les pages

Mes requêtes

```powershell
curl.exe -sS "https://geo.api.gouv.fr/communes?nom=Lyon&fields=nom,code,population"
curl.exe -sS -I "https://api.github.com/repos/nodejs/node/issues?per_page=5"
```

`nom=Lyon` filtre les communes par nom
`fields=nom,code,population` demande seulement ces infos
La recherche peut aussi trouver d'autres noms qui ressemblent à Lyon
Il y a aussi un champ `_score` dans la réponse

Pour GitHub le lien de la page suivante est dans l'en-tête `Link`
On le reconnait avec `rel="next"`
Le lien reçu contient `per_page=5` un curseur `after` et `page=2`

C'est pratique car le corps reste une simple liste
Le client suit le lien sans devoir fabriquer lui même l'adresse de la prochaine page

## 5 Le format de réponse

```powershell
curl.exe -sS -H "Accept: application/vnd.github.raw+json" https://api.github.com/repos/nodejs/node/readme
curl.exe -sS -H "Accept: application/vnd.github.html+json" https://api.github.com/repos/nodejs/node/readme
```

Les deux requêtes ont donné 200
La première donne le texte Markdown du README
La deuxième donne du HTML avec des balises comme `<div>` et `<h1>`

`Accept` demande le format voulu
`Content-Type` indique le format reçu
Même avec +json dans le nom ces deux réponses sont du texte et du HTML
Si le serveur respecte strictement Accept et peut pas fournir le format il répond `406 Not Acceptable`

## 6 Les niveaux de Richardson

| API | Niveau choisi | Pourquoi |
|---|---|---|
| GitHub | 2 avec des éléments du 3 | GET /repos/nodejs/node donne 200 et un dépôt absent donne 404 puis Link donne la page suivante |
| API Géo | 2 pour la lecture | GET /communes?nom=Lyon donne 200 avec une liste de communes mais pas de liens pour continuer |
| JSONPlaceholder | 2 | GET /posts/1 donne 200 avec le post 1 et la doc propose aussi POST PATCH et DELETE |

Pour la troisième API j'ai pris JSONPlaceholder comme exemple public
Le GET a été testé et les autres méthodes sont dans sa doc

Pour GitHub je garde le niveau 2 avec des éléments du 3
Il y a des liens mais ça prouve pas qu'on peut découvrir toutes les actions possibles

## Les bornes

Je partirais sur REST avec `POST /v1/scans`
Il faut tester si la réponse arrive en moins de 300 ms
Si le réseau coupe il faut décider comment contrôler les billets sans accepter deux fois le même

## Sources

- tp_enonce.pdf et support.pdf
- [GitHub cache](https://docs.github.com/en/rest/using-the-rest-api/best-practices-for-using-the-rest-api)
- [GitHub quota](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)
- [API Géo](https://geo.api.gouv.fr/decoupage-administratif/communes)
- [JSONPlaceholder](https://jsonplaceholder.typicode.com/guide/)
