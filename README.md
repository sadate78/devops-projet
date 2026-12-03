# devops-projet

[![CI/CD](https://github.com/sadate78/devops-projet/actions/workflows/ci-cd.yml/badge.svg?branch=main)](https://github.com/sadate78/devops-projet/actions/workflows/ci-cd.yml)

API de gestion de tâches en Node.js et Express, livrée via GitHub Actions dans le cadre du TP DevOps.

**Rendu individuel par `sadate78`.**

## Démarrer

Prérequis : Node.js 22 ou plus (déjà installé dans GitHub Codespaces).

```bash
npm ci                 # installe les versions du package-lock.json
npm run lint           # vérifie le code
npm test               # lance les 17 tests
npm run test:coverage  # exige au moins 80 % de couverture des lignes
npm start              # démarre l’API sur http://localhost:3000
```

## Routes

| Route | Rôle | Réponses |
| --- | --- | --- |
| `GET /` | Affiche le message et la version déployée | 200 |
| `GET /health` | Vérifie que l’API répond | 200 |
| `GET /tasks` | Liste les tâches, avec le filtre optionnel `?done=true` ou `?done=false` | 200 |
| `POST /tasks` | Crée une tâche. Exemple `{"title":"Urgent","priority":"haute"}`. Priorité facultative (`basse`, `normale` ou `haute`), `normale` par défaut | 201, 400 |
| `GET /tasks/:id` | Lit une tâche | 200, 404 |
| `PATCH /tasks/:id` | Modifie `done` avec `{"done":true}` | 200, 400, 404 |
| `DELETE /tasks/:id` | Supprime une tâche | 204, 404 |
| `GET /stats` | Renvoie les compteurs `{ total, done, todo }` | 200 |

Les tâches sont gardées en mémoire : la liste repart à zéro à chaque redémarrage.
La version affichée par `GET /` vient de la variable d'environnement `APP_VERSION`.

## Exemples

```bash
curl -s localhost:3000/tasks
curl -s -X POST localhost:3000/tasks -H 'Content-Type: application/json' -d '{"title":"Préparer la démo"}'
curl -s -X PATCH localhost:3000/tasks/1 -H 'Content-Type: application/json' -d '{"done":true}'
curl -s -X DELETE localhost:3000/tasks/1 -o /dev/null -w '%{http_code}\n'
```

## Pipeline CI/CD

Le workflow `.github/workflows/ci-cd.yml` démarre sur les pull requests vers `main` et sur les pushs vers `main`. Les jobs de déploiement et de release s’exécutent seulement sur les pushs vers `main`.

1. **`ci`** exécute le lint et les 17 tests sur Node 22 et 24, avec un seuil de 80 % de couverture des lignes. Seul Node 24 publie l’artefact `app`, qui contient `app.zip` avec le code et les dépendances de production.
2. **`deploy-staging`** déploie le paquet sur le port **3001**. Le job vérifie `/health` et le SHA, puis crée une tâche et la relit.
3. **`deploy-production`** déploie le même paquet sur le port **3002** après la réussite du staging. Ses vérifications sont en lecture seule.
4. **`release`** publie une release `v1.0.<numéro de run>` qui cible le commit déployé.

Les jobs de déploiement utilisent le runner `codespace-devops`. Le Codespace doit rester actif et le runner à l’écoute.

### Règles du rendu individuel

- Une pull request et les checks `ci (22)` et `ci (24)` sont obligatoires pour intégrer un changement à `main`.
- Le ruleset exige 0 approbation. L’environnement `production` est limité à `main` et n’a pas de relecteur obligatoire.

### Rollback et incident L4

Le workflow manuel `rollback.yml`, lancé depuis `main`, reconstruit le paquet du tag choisi et le redéploie sur le port 3002. Le test de fumée vérifie que l’API répond avec le SHA restauré.

Lors de l’incident L4, le rollback a restauré `v1.0.16` (`9537c23`). Le workflow a duré 46 secondes. Le temps complet de restauration n’a pas été chronométré.

- [PR L3, CI rouge puis verte](https://github.com/sadate78/devops-projet/pull/14)
- [Incident L4 et post-mortem](https://github.com/sadate78/devops-projet/issues/19)
- [Revert du cache sur main](https://github.com/sadate78/devops-projet/pull/20)
- [Test de non-régression L5](https://github.com/sadate78/devops-projet/pull/22)

### Mises à jour automatiques

Dependabot est configuré pour vérifier `npm` et `github-actions` chaque semaine. La première exécution reste à confirmer.