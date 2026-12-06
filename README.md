# securite-reseaux-filtrage

# Sécurité des réseaux : filtrage des accès

Ce dépôt regroupe un travail dirigé (**TD1**) sur l'analyse des risques d'un réseau et un travail pratique (**TP1**) sur l'observation des ports et l'activation d'un pare-feu simple (`ufw`).

## L'idée en simple
- **TD1 — Protéger la maison (la mairie)** : on regarde ce qui est précieux (les fichiers, le site web, les ordinateurs), quels dangers menacent ces objets, et on applique une règle simple : **fermer par défaut et n'ouvrir que ce qui est utile**.
- **TP1 — Tester une vraie porte avec `ufw`** : on regarde quelles « portes » réseau (`ports`) répondent sur Kali (`10.0.2.15`) depuis Windows (`10.0.2.3`) avant et après avoir allumé `ufw`.

## Contenu du dépôt
- **TD1 — Analyse du réseau d'une petite mairie** (`TD1-analyse-reseau-mairie/README.md`) : identification des actifs et critères DICP, menaces/vulnérabilités, politique de filtrage et différence entre filtre avec état et sans état.
- **TP1 — Découverte de sécurité et pare-feu `ufw`** (`TP1-decouverte-securite-ufw/README.md`) : relevé des écoutes (`ss`), scan `nmap` avant et après activation d'`ufw`, et captures d'écran dans `TP1-decouverte-securite-ufw/captures/`.
