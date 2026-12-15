# Atelier de l'équipe (plugin myco-equipe)

Ce dépôt est l'atelier de l'équipe de Letho : le bureau pixel art (`hooks/register.tsx`) et les fiches des 19 agents (`agents/`, chargés sous le nom `myco-equipe:<agent>`). On y crée et améliore les agents et le bureau ; les autres projets (MycoApp-by-TST, prospection-tst) ne font que les utiliser.

Il remplace `pauwelsletho-byte/equipe-claude` : claude.ai gardait sous cette adresse une copie figée en 0.1.0, impossible à supprimer.

## Publier une modification
1. `claude plugin test .` doit passer.
2. Monter la version dans `.claude-plugin/plugin.json` (0.4.1 → 0.4.2…) : les discussions ne récupèrent une nouvelle copie que si la version change.
3. Pousser sur `main`, avec l'accord de Letho.
4. Sur claude.ai, Letho clique sur **Sync** à côté de la marketplace `bureau-equipe` : sans ça, les nouvelles discussions gardent l'ancienne version.
5. Une discussion déjà ouverte garde sa version jusqu'au redémarrage.

## Où on en est
- 0.5.0 : les 19 agents sont dans le plugin (`agents/`), et le bureau reconnaît leur nom `myco-equipe:…`.
- Bureau 0.4.2 : table ronde à 22 places, plantes, bureaux en or (Opus) et en argent (Sonnet), trajets par les couloirs, image simple à la bonne taille (le cadre survolable coupait l'image et prenait une mauvaise taille).
- `/reunion` : lance toute l'équipe en même temps, chacun propose comment rendre les autres plus utiles ; synthèse validée avec Letho avant tout changement.

## Étapes suivantes, dans l'ordre
1. Vérifier dans une nouvelle discussion que les agents `myco-equipe:…` sont là (0.5.0), puis retirer les fiches en double de MycoApp-by-TST et prospection-tst (`.claude/agents/`), en mettant à jour leur CLAUDE.md s'ils nomment les agents.
2. La fiche « client » n'existe pas encore (poste prévu dans Conseil).
3. La grande réunion avec les vrais agents.
4. Le survol sur la liste sous l'image (nom, rôle, tâche), sans cadre interactif.
