# TP 1 : Regarder les portes ouvertes et allumer le pare-feu UFW

## L'idée en simple
Un ordinateur a des « portes » invisibles (les **ports**) pour parler sur le réseau.
- **Avant le pare-feu (`ufw`)** : Windows a frappé aux 1 000 portes de Kali (`10.0.2.15`) et Kali répondait à toutes en disant « porte fermée » (`closed`).
- **Après le pare-feu (`ufw`)** : on a dit à Kali de ne plus répondre aux inconnus (`deny incoming`), sauf pour la porte SSH (`22/tcp`). Résultat : 999 portes ne répondent plus du tout (`filtered`), ce qui est plus discret et plus sûr.

## Ce qu'on a fait
1. **Regarder qui écoute sur Kali** (`ss -tulnp`) : aucun service n'attendait de connexion.
2. **Scanner Kali depuis Windows** (`nmap -sV 10.0.2.15`) : les 1 000 ports scannés étaient `closed` (`reset`).
3. **Installer et allumer `ufw` sur Kali** : on a autorisé `ssh` (`22/tcp`), bloqué les entrées par défaut (`default deny incoming`), autorisé les sorties (`default allow outgoing`), puis activé `ufw`.
4. **Refaire le scan depuis Windows** (`nmap -sV 10.0.2.15`) : 999 ports sont passés en `filtered` (`no-response`). Le port `22/tcp` reste `closed` côté `nmap` car le service SSH n'était pas démarré sur Kali.

## Captures d'écran
- Avant UFW (scan depuis Windows) : `captures/Capture d’écran du 2026-12-06 01-28-49.png`
- Installation et règles UFW sur Kali : `captures/Capture d’écran du 2026-12-06 01-36-16.png` et `captures/Capture d’écran du 2026-12-06 01-42-05.png`
- Après UFW (nouveau scan depuis Windows) : `captures/Capture d’écran du 2026-12-06 01-43-47.png
