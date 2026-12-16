# Atelier de l'équipe (plugin myco-equipe)

Ce dépôt est l'atelier de l'équipe de Letho : le bureau pixel art (`hooks/register.tsx`) et les fiches des 20 agents (`agents/`, chargés sous le nom `myco-equipe:<agent>`). On y crée et améliore les agents et le bureau ; les autres projets (MycoApp-by-TST, prospection-tst) ne font que les utiliser.

Il remplace `pauwelsletho-byte/equipe-claude` : claude.ai gardait sous cette adresse une copie figée en 0.1.0, impossible à supprimer.

## Publier une modification
1. `claude plugin test .` doit passer.
2. Monter la version dans `.claude-plugin/plugin.json` (0.4.1 → 0.4.2…) : les discussions ne récupèrent une nouvelle copie que si la version change.
3. Pousser sur `main`, avec l'accord de Letho.
4. Sur claude.ai, Letho clique sur **Sync** à côté de la marketplace `bureau-equipe` : sans ça, les nouvelles discussions gardent l'ancienne version.
5. Une discussion déjà ouverte garde sa version jusqu'au redémarrage.

## Où on en est
- 0.5.0 : les agents sont dans le plugin (`agents/`), et le bureau reconnaît leur nom `myco-equipe:…`.
- Bureau 0.4.2 : table ronde à 22 places, plantes, bureaux en or (Opus) et en argent (Sonnet), trajets par les couloirs, image simple à la bonne taille (le cadre survolable coupait l'image et prenait une mauvaise taille).
- 0.5.3 : fiches modifiées après la 1re grande réunion (voir le commit). Choix de Letho : le facteur seul note l'envoi ; le gardien signale un calcul d'argent hors `Argent`, le comptable le vérifie ; lieu fermé = `perdu` + `stop`, hors zone = gardé avec une note.
- `/reunion` : lance toute l'équipe en même temps, chacun propose comment rendre les autres plus utiles ; synthèse validée avec Letho avant tout changement.

## Étapes suivantes, dans l'ordre
1. (fait) Agents du plugin vérifiés dans une discussion bureau-equipe ; fiches retirées de MycoApp-by-TST et prospection-tst.
2. (fait) Les fiches ont été retirées des projets ; la fiche « client » a rejoint le plugin en 0.5.1.
3. (fait) La grande réunion avec les vrais agents (0.5.3). Reste : une deuxième passe sur les petits points non retenus, à cocher par Letho.
4. Le survol sur la liste sous l'image (nom, rôle, tâche), sans cadre interactif.
5. Quand `tests/navigateur/ouvrir.cjs` est sur `main` de MycoApp (branche `claude/wizardly-goldberg-kfrcts`), faire renvoyer client, designer, codeur-ui, reproducteur et testeur vers lui au lieu de `barre-navigation.cjs`.
