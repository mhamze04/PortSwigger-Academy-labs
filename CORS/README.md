# 🌐 Mauvaises Configurations CORS (*Cross-Origin Resource Sharing*)

## 1. 🔄 Principes de base : Same-Origin Policy (SOP) & CORS
* **Théorie :** La *Same-Origin Policy* (SOP) empêche par défaut un site web de lire des données provenant d'une autre origine (protocole + domaine + port). Le mécanisme CORS permet d'assouplir cette règle via des en-têtes HTTP pour autoriser des échanges légitimes inter-domaines.
* **Ce qu'on analyse :** 
  * La présence de l'en-tête de requête `Origin:` envoyé par le navigateur.
  * La réponse du serveur via les en-têtes `Access-Control-Allow-Origin` (ACAO) et `Access-Control-Allow-Credentials` (ACAC).

---

## 2. 🪞 Réflexion d'origine arbitraire (*Arbitrary Origin Reflection*)
* **Théorie :** Le serveur lit la valeur de l'en-tête `Origin` fourni par le client et la réinjecte telle quelle dans l'en-tête `Access-Control-Allow-Origin`, tout en activant `Access-Control-Allow-Credentials: true`. Cela autorise n'importe quel site tiers à lire les réponses authentifiées.
* **Ce qu'on analyse :** 
  * Injecter une origine totalement arbitraire dans la requête (ex: `Origin: https://site-attaquant.com`).
  * Vérifier si le serveur répond avec `Access-Control-Allow-Origin: https://site-attaquant.com` et `Access-Control-Allow-Credentials: true`.

---

## 3. 🔍 Erreurs d'analyse de l'en-tête Origin (*Prefix/Suffix/Subdomain Bypasses*)
* **Théorie :** Le serveur essaie de valider l'origine avec des expressions régulières (Regex) mal conçues, permettant de contourner le filtre en jouant sur les préfixes, les suffixes ou les sous-domaines.
* **Ce qu'on analyse :** 
  * **Validation par préfixe :** Tester un domaine du type `https://site-cible.com.attaquant.com`.
  * **Validation par suffixe :** Tester un domaine du type `https://attaquantsite-cible.com`.
  * **Contournement de sous-domaine :** Tester des caractères spéciaux d'échappement ou des sous-domaines non prévus (`https://sub.site-cible.com`).

---

## 4. ⚪ Valeur d'origine `null` autorisée
* **Théorie :** Le serveur met sur liste blanche l'origine `null` (utilisée par les redirections, les requêtes issues d'iframes sandboxed ou de fichiers locaux `file://`). Un site tiers peut générer une requête avec `Origin: null` pour lire des données sensibles.
* **Ce qu'on analyse :** 
  * Envoyer un en-tête `Origin: null` dans la requête.
  * Vérifier si le serveur renvoie `Access-Control-Allow-Origin: null` avec `Access-Control-Allow-Credentials: true`.

---

## 5. ⚠️ Relations de confiance non sécurisées (XSS & HTTP)
* **Théorie :** Le serveur fait confiance à tous les sous-domaines de l'application. Si l'un des sous-domaines autorisés présente une faille XSS ou est accessible en HTTP non sécurisé (interception réseau / MITM), un attaquant peut pivoter à travers cette confiance CORS pour lire les données du domaine principal.
* **Ce qu'on analyse :** 
  * Identifier la liste des sous-domaines autorisés par la politique CORS.
  * Vérifier si certains sous-domaines acceptent le protocole HTTP (`http://`) ou hébergent des fonctionnalités vulnérables.

---

## 6. 🏠 CORS et réseaux internes (Intranets)
* **Théorie :** Un site web public peut interroger des applications hébergées sur un réseau interne/intranet en exploitant le navigateur d'une victime connectée à ce réseau, si l'application interne possède une configuration CORS trop permissive (même sans en-tête d'identifiants).
* **Ce qu'on analyse :** 
  * Les réponses des serveurs internes renvoyant `Access-Control-Allow-Origin: *` ou autorisant des origines externes publiques sur des ressources sensibles.
