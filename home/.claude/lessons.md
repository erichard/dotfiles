# Leçons

## Nommer une personne de l'équipe

- **Erreur** : attribuer un rôle à un prénom de mémoire (« passage UX avec Lucille » alors que le Product Designer est Romain, Lucille est Dev Junior).
- **Règle** : avant de nommer qui fait quoi, lire l'annuaire de l'équipe — sur Revel'Home, le tableau des rôles de `.claude/skills/linear-conventions/SKILL.md`. Ne jamais déduire un rôle d'un prénom.

## Démarrer PinchTab pour une vérif navigateur

- **Erreur** : enchaîner `instance start --profile … --mode headed` sans serveur (connexion
  refusée), puis contre l'instance headless que la stratégie `always-on` relance aussitôt sur
  `default` (409), à chaque session.
- **Règle** : `pinchtab health` d'abord, `pinchtab server restart` si KO. Le mode se règle dans
  `~/.pinchtab/config.json` (`instanceDefaults.mode`, passé en `"headed"` le 2026-12-02), pas
  par `instance start` : le profil `default` revient tout seul dans ce mode. La connexion
  Cloudflare Access → Google, Erwan la fait lui-même dans la fenêtre.

## Où déposer un fichier généré pour Erwan

- **Erreur** : livrer une vidéo de recette dans le scratchpad de session, chemin `/tmp` qu'un
  reboot efface et qu'Erwan doit aller chercher.
- **Règle** : un fichier généré pour qu'Erwan le garde, le regarde ou le partage (vidéo, capture,
  PDF, export) va dans ses dossiers personnels, résolus par `xdg-user-dir` : `~/Vidéos`,
  `~/Images`, `~/Documents`. Le scratchpad ne garde que les intermédiaires.
