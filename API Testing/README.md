# ⚡ API Testing : La Cheat Sheet Essentielle

Une aide-mémoire (cheat sheet) rapide et efficace pour le test de sécurité des API et la détection de vulnérabilités **SSPP (Server-Side Parameter Pollution)**, **Mass Assignment**, et plus encore.

---

## 📋 Table des Matières
1. [Reconnaissance & Documentation API](#1-reconnaissance--documentation-api)
2. [Mass Assignment (Sur-liaison)](#2-mass-assignment-sur-liaison)
3. [Server-Side Parameter Pollution (SSPP)](#3-server-side-parameter-pollution-sspp)
   - [A. Dans la Query String](#a-dans-la-query-string-keyvalue)
   - [B. Dans les Chemins REST](#b-dans-les-chemins-rest-usersidprofile)
   - [C. Dans le JSON Backend](#c-dans-le-json-backend-bio-saisie)
4. [Les "Petits Clics" Burp Suite](#4-les-petits-clics-burp-suite)

---

## 1. Reconnaissance & Documentation API

### 🔍 Fuzzing de doc
Teste directement ces URLs pour découvrir de la documentation Swagger / OpenAPI exposée :
- `/api-docs`
- `/v1/api-docs`
- `/swagger/index.html`
- `/swagger.json`
- `/openapi.json`

### 🔄 Method Swapping
Dans **Burp Repeater**, modifiez le verbe HTTP (`GET` $\rightarrow$ `POST`, `PUT`, `PATCH`, `DELETE`).  
> **Objectif :** Si la requête est acceptée, cela peut débloquer une action non prévue par les contrôles d'accès.

### 🔀 Content-Type Switch
Remplacez l'en-tête et le corps de la requête :
- `application/x-www-form-urlencoded` $\rightarrow$ `application/json` (ou l'inverse).

---

## 2. Mass Assignment (Sur-liaison)

### 🔹 Étape 1 : Inspection de la ressource
Effectuez une requête `GET` sur un endpoint (ex: `/api/v1/users/me`) pour observer l'ensemble des champs JSON retournés par l'API.

### 🔹 Étape 2 : Injection des attributs privilégiés
Dans vos requêtes de mise à jour (`PUT` ou `PATCH`), réinjectez les clés d'administration découvertes :

```json
{
  "email": "ton_email",
  "is_admin": true,
  "role": "Administrator"
}
```

---

## 3. Server-Side Parameter Pollution (SSPP)

### A. Dans la Query String (`?key=value`)

* **Tronquer la fin (`%23`) :** Neutralise les filtres ou suffixations internes en injectant un `#` encodé URL.
  * **Payload :** `username=admin%23`
* **Injecter un paramètre (`%26`) :** Ajoute des variables cachées avec un `&` encodé URL.
  * **Payload :** `username=peter%26role=admin`
* **Écrasement de paramètre :** Envoie deux fois la même clé pour forcer le backend à retenir la seconde valeur.
  * **Payload :** `user=guest%26user=admin`

### B. Dans les Chemins REST (`/users/{ID}/profile`)

* **Path Traversal (`..%2f`) :** Sors du chemin prévu pour viser un endpoint restreint / d'administration.
  * **Payload :** `user=..%2fadmin`
* **Traversal + Tronquature :** Si l'URL du backend ajoute un suffixe (ex: `/profile`), coupez-le :
  * **Payload :** `user=..%2fadmin%23`

### C. Dans le JSON Backend (`{"bio": "SAISIE"}`)

* **JSON Injection :** Casse la structure avec des guillemets pour réécrire les clés :
  * **Payload :** `bio=test", "role": "admin", "x": "`
* **Antislash Bypass :** Si le guillemet est échappé par l'application, doublez l'antislash :
  * **Payload :** `bio=test\", "role": "admin", "x": "`

---

*Note : Document rédigé à des fins de tests de pénétration autorisés et d'audit de sécurité.*
