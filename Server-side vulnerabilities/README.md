# 🛡️ Guide Synthétique des Vulnérabilités Web & Bonnes Pratiques

Ce document regroupe une analyse détaillée des principales vulnérabilités web, ce qu'il convient d'analyser lors d'un audit de sécurité (Pentest / Code Review), ainsi que les comportements sécurisés attendus.

---

## 1. 📂 Path Traversal (Directory Traversal)

### 📖 Théorie
La vulnérabilité de **Path Traversal** (ou traversée de répertoire) survient lors d'une mauvaise neutralisation des séquences de remontée de dossier (`../` ou `..\`) dans les arguments pointant vers le système de fichiers local. Cela permet à un attaquant de lire des fichiers sensibles arbitraires sur le serveur (ex: `/etc/passwd`, fichiers de configuration, variables d'environnement).

### 🔍 Ce qu'on analyse
- Les requêtes HTTP demandant un fichier ou une ressource spécifique via des paramètres d'URL, de formulaire ou d'en-tête (ex: `?file=`, `?page=`, `?path=`, `?doc=`).
- L'acceptation de caractères spéciaux de contrôle ou d'encodage (ex: `%2e%2e%2f`, double encodage `%252e%252e%252f`, null byte `%00`).
- Les appels système sous-jacents manipulateurs de fichiers (ex: `fopen()`, `file_get_contents()`, `readFile()`).

---

## 2. 🛡️ Access Control & Authentication (Contrôle d'accès)

### 📖 Théorie
Défaillances dans la vérification des autorisations :
- **BPOA / IDOR (Horizontal) :** Un utilisateur accède aux données d'un autre utilisateur de même niveau de privilège.
- **Verticale :** Un utilisateur simple accède à des fonctions ou données réservées à des rôles supérieurs (ex: Administrateur).
- **Mécanismes d'authentification :** Vulnérabilités aux attaques automatisées (brute-force, énumération d'identifiants, gestion faible des sessions).

### 🔍 Ce qu'on analyse
- **Manipulation de rôles / identifiants :** Modification des cookies, jetons JWT, ou paramètres de requêtes (ex: `role=admin`, `user_id=1002`, `is_admin=true`).
- **Endpoints non protégés :** Détection d'URL administratives ou d'API sensibles ne vérifiant pas la session ou le rôle (ex: `/admin/deleteUser`, `/api/v1/users/export`).
- **Énumération d'identifiants :** Différence de réponses HTTP (code de statut, temps de réponse, message d'erreur) lors des tests de connexion ou de réinitialisation de mot de passe (`"Utilisateur inexistant"` vs `"Mot de passe incorrect"`).

---

## 3. 🌐 Server-Side Request Forgery (SSRF)

### 📖 Théorie
L'application web reçoit une URL externe ou une adresse IP dans une requête utilisateur et effectue elle-même la requête réseau vers cette destination backend sans filtrage préalable. Cela permet à un attaquant de forcer le serveur à attaquer son réseau interne, d'accéder aux services locaux (`localhost`) ou d'interroger des services de métadonnées cloud (ex: AWS Metadata Service `169.254.169.254`).

### 🔍 Ce qu'on analyse
- Les paramètres HTTP prenant des URLs ou domaines en valeur (ex: `?url=`, `?webhook=`, `?fetch=`, `?image_url=`, `?pdf_source=`).
- Les mécanismes d'importation de documents, de génération de miniatures (thumbnails) ou de Webhooks.
- Les contours d'IP/domaines (ex: `127.0.0.1`, `localhost`, `0.0.0.0`, hex/octal encodage, redirection DNS).
  
---

## 4. 📤 File Upload Vulnerabilities (Téléversement de fichiers)

### 📖 Théorie
Absence de validation rigoureuse des fichiers téléversés sur le serveur. Si un attaquant parvient à téléverser un fichier exécutable (ex: fichier `.php`, `.jsp`, `.aspx`, `.py`) dans un répertoire accessible par le serveur web, il peut exécuter du code à distance (Web Shell / RCE) ou provoquer un déni de service (DoS / Zip Bomb).

### 🔍 Ce qu'on analyse
- **Validation insuffisante :** Vérification basée uniquement sur l'en-tête `Content-Type` ou sur l'extension du fichier sans contrôle du contenu réel (Magic Bytes).
- **Inclusions & Contournements :** Fichiers à double extension (`file.php.jpg`), extensions alternatives.
- **Stockage & Permissions :** Détermination du répertoire de destination et des droits d'exécution associés.

---

## 5. 💻 OS Command Injection & SQL Injection

### 📖 Théorie
Ces vulnérabilités découlent de la **concaténation directe** d'entrées utilisateur non assainies dans des commandes interprétées par un shell système ou par un moteur de base de données.
- **SQL Injection (SQLi) :** Permet la lecture, la modification, la suppression de données en base, voire la prise de contrôle du serveur.
- **OS Command Injection :** Permet l'exécution directe de commandes système avec les privilèges du processus web.

### 🔍 Ce qu'on analyse
- **Commandes Système :** Les champs/paramètres transmis à des utilitaires système sous-jacents (ex: utilitaires d'envoi d'emails, commandes `ping`, outils de conversion de formats PDF/Image).
- **SQL :** Les clauses de requêtes dynamique, notamment :
  - Clauses de recherche et filtrage (`WHERE username = '...'`).
  - Champs de tri dynamique (`ORDER BY col_name`).
  - Paramètres de pagination (`LIMIT / OFFSET`).
