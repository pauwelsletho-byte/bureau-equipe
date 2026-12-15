# Atelier de l'équipe (plugin myco-equipe)

Ce dépôt est l'atelier de l'équipe de Letho : le bureau pixel art (`hooks/register.tsx`) et, bientôt, les fiches des agents. On y crée et améliore les agents et le bureau ; les autres projets (MycoApp-by-TST, prospection-tst) ne font que les utiliser.

Il remplace `pauwelsletho-byte/equipe-claude` : claude.ai gardait sous cette adresse une copie figée en 0.1.0, impossible à supprimer.

## Publier une modification
1. `claude plugin test .` doit passer.
2. Monter la version dans `.claude-plugin/plugin.json` (0.4.1 → 0.4.2…) : les discussions ne récupèrent une nouvelle copie que si la version change.
3. Pousser sur `main`, avec l'accord de Letho.
4. Une discussion déjà ouverte garde sa version jusqu'au redémarrage.

## Où on en est
- Bureau 0.4.1 : table ronde à 22 places, plantes, bureaux en or (Opus) et en argent (Sonnet), trajets par les couloirs, image simple à la bonne taille (le cadre survolable coupait l'image et prenait une mauvaise taille).
- `/reunion` : lance toute l'équipe en même temps, chacun propose comment rendre les autres plus utiles ; synthèse validée avec Letho avant tout changement.

## Étapes suivantes, dans l'ordre
1. Vérifier que claude.ai suit les mises à jour : Letho ajoute la marketplace `pauwelsletho-byte/bureau-equipe`, ouvre une discussion (`/equipe` → table ronde), puis on publie une 0.4.2 visible et on regarde si une nouvelle discussion l'a.
2. Si oui : copier les 19 fiches d'agents (MycoApp-by-TST et prospection-tst, `.claude/agents/`) dans `agents/` du plugin, vérifier leur nom une fois chargés (peut-être `myco-equipe:testeur`) et adapter le bureau, puis retirer les fiches et les anciens réglages `equipe-claude` des projets.
3. La grande réunion avec les vrais agents.
4. Le survol sur la liste sous l'image (nom, rôle, tâche), sans cadre interactif.
