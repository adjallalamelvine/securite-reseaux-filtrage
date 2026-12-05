# TD1 — Analyse du réseau d'une petite mairie

## Contexte
Réseau de 20 postes, un serveur de fichiers, un serveur web (actes administratifs), un routeur et un switch.

## 1. Actifs et critère DICP prioritaire
| Actif | Critère DICP prioritaire |
|---|---|
| 20 postes de travail | Disponibilité (et Intégrité) |
| Serveur de fichiers | Confidentialité et Intégrité |
| Serveur web (actes administratifs) | Intégrité et Disponibilité |
| Routeur / Switch | Disponibilité |

## 2. Menaces réalistes et vulnérabilités exploitées
1. **Ransomware via navigation web** → absence de filtrage web/proxy et de pare-feu local
2. **Intrusion/écoute depuis l'extérieur** → absence de pare-feu frontal entre Internet et le réseau local
3. **Vol/modification de fichiers sensibles** → absence de segmentation réseau (VLAN/DMZ)

## 3. Politique de filtrage recommandée
**Interdire tout sauf le nécessaire** (principe du moindre privilège), plutôt que "tout autoriser sauf le dangereux", qui laisse la porte ouverte à toute menace non répertoriée.

## 4. Filtre avec état vs sans état
Un filtre **sans état** oblige à ouvrir une large plage de ports retour pour chaque requête sortante. Un filtre **avec état** mémorise la connexion sortante et autorise automatiquement la réponse légitime, en bloquant le reste.
