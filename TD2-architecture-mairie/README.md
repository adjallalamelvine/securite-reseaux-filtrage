# TD2 — Concevoir l'architecture de la mairie

## Contexte
La mairie veut mettre en ligne son site web et sa messagerie, tout en gardant bien à l'abri son serveur de fichiers et la base de données de l'état civil. Les agents des arrondissements doivent pouvoir consulter une application interne sur le serveur web.

## 1. Architecture en 3 zones (avec pare-feu)
On sépare le réseau en **3 zones** protégées par un pare-feu central :
- **Internet (extérieur)** : visiteurs du site et serveurs mail externes.
- **DMZ (zone tampon)** : **Serveur Web** (site public + application des arrondissements) et **Serveur de messagerie**.
- **Réseau interne (LAN)** : **20 postes de travail**, **Serveur de fichiers** et **Base de données de l'état civil** (jamais exposés directement sur Internet).

## 2. Matrice des flux autorisés
Par défaut, tout ce qui n'est pas autorisé ci-dessous est bloqué.

| Source | Destination | Protocole / Port | Rôle |
| :--- | :--- | :--- | :--- |
| **Internet** | **DMZ (Serveur Web)** | **TCP / 80, 443** (HTTP/HTTPS) | Accès public au site web |
| **Arrondissements (lien sécurisé)** | **DMZ (Serveur Web)** | **TCP / 443** (HTTPS) | Accès des agents à l'application interne |
| **Internet** | **DMZ (Messagerie)** | **TCP / 25, 465, 587, 993** | Envoi et réception des e-mails |
| **Réseau interne (20 postes)** | **DMZ (Web & Messagerie)** | **TCP / 80, 443, 587, 993** | Consultation interne du site et des mails |
| **DMZ (Serveur Web)** | **Réseau interne (BDD État civil)** | **TCP / port SGBD** (ex. 5432 ou 3306) | Requêtes limitées à l'IP du serveur web |
| **Réseau interne (20 postes)** | **Réseau interne (Fichiers & BDD)** | **TCP / 445** (SMB) / port SGBD | Travail quotidien des agents |

## 3. Proxy direct et proxy inverse
- **Proxy direct (sortie du réseau interne)** : placé entre les 20 postes et Internet pour filtrer les sites autorisés, protéger les agents et garder un historique de navigation.
- **Proxy inverse (entrée de la DMZ)** : placé devant le serveur web pour recevoir les demandes venant d'Internet/arrondissements, cacher les vrais serveurs et gérer le chiffrement HTTPS.

## 4. Si le serveur web de la DMZ est piraté
- **Ce qui peut arriver** : modification du site web ou vol des données présentes sur ce serveur.
- **Ce qui limite les dégâts** : le serveur est isolé en **DMZ**, le pare-feu bloque tout accès direct vers le serveur de fichiers et les 20 postes, et seul le port précis de la base de données est ouvert pour l'application.
