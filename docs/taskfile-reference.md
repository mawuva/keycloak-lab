# Référence Taskfile

> Catalogue complet de toutes les commandes Taskfile disponibles dans le projet Keycloak SSO, organisées par domaine.

[← Déploiement](./deployment.md) | [Retour à l'index](./index.md)

---

## Architecture du Taskfile

Le projet utilise un **Taskfile modulaire** avec un fichier principal qui inclut des sous-fichiers par domaine :

```
Taskfile.yml                    Point d'entrée principal
├── tasks/env.yml               Gestion des fichiers .env
├── tasks/dev.yml               Commandes développement
├── tasks/prod.yml              Commandes production
└── tasks/image.yml             Build d'images Docker
```

### Fichier principal : `Taskfile.yml`

```yaml
version: '3'

includes:
  env:
    taskfile: ./tasks/env.yml
  dev:
    taskfile: ./tasks/dev.yml
  prod:
    taskfile: ./tasks/prod.yml
  image:
    taskfile: ./tasks/image.yml

tasks:
  default:
    desc: Afficher l'aide
    cmds:
      - task --list
```

> La commande `task` (sans argument) affiche la liste de toutes les commandes disponibles.

---

## Commandes par domaine

### Environnement (`env:`)

Gestion des fichiers de variables d'environnement.

| Commande | Description | Détail |
|----------|-------------|--------|
| `task env:dev` | Créer `.env.dev` à partir de `env.example` | Ne s'exécute que si `.env.dev` n'existe pas (idempotent) |
| `task env:prod` | Créer `.env.prod` à partir de `env.example` | Ne s'exécute que si `.env.prod` n'existe pas (idempotent) |

**Variables utilisées :**

```yaml
# Aucune variable spécifique
```

**Détail `tasks/env.yml` :**

```yaml
version: '3'

tasks:
  dev:
    desc: Créer le fichier .env.dev à partir de env.example
    status:
      - test -f .env.dev           # Skip si le fichier existe déjà
    cmds:
      - cp env.example .env.dev
      - echo "✓ .env.dev créé à partir de env.example — pensez à adapter les valeurs"

  prod:
    desc: Créer le fichier .env.prod à partir de env.example
    status:
      - test -f .env.prod          # Skip si le fichier existe déjà
    cmds:
      - cp env.example .env.prod
      - echo "✓ .env.prod créé à partir de env.example — pensez à adapter les valeurs"
```

> **Idempotence** : La directive `status` vérifie si le fichier existe déjà. Si oui, la tâche est considérée comme "à jour" et n'est pas ré-exécutée.

---

### Développement (`dev:`)

Commandes pour l'environnement de développement.

| Commande | Description | Détail |
|----------|-------------|--------|
| `task dev:up` | Démarrer Keycloak en DEV | Lance le conteneur en arrière-plan (`-d`) |
| `task dev:down` | Arrêter Keycloak en DEV | Stoppe et supprime le conteneur |
| `task dev:logs` | Afficher les logs DEV | Suit les logs en temps réel (`-f`) |
| `task dev:logs-init` | Afficher les logs d'import | Logs du service `keycloak-init` uniquement |
| `task dev:restart` | Redémarrer Keycloak en DEV | Restart sans recréer le conteneur |
| `task dev:restart-init` | Redémarrer l'import du realm | Restart du service `keycloak-init` |
| `task dev:build` | Rebuilder l'image DEV | `docker compose build` |
| `task dev:rebuild` | Rebuild complet + restart | `down` → `build` → `up` |

**Variables utilisées :**

```yaml
vars:
  COMPOSE_DEV: -f docker-compose.base.yml -f docker-compose.dev.yml --env-file .env.dev
```

**Commande Docker sous-jacente :**

```bash
docker compose -f docker-compose.base.yml -f docker-compose.dev.yml --env-file .env.dev <action>
```

**Détail `tasks/dev.yml` :**

```yaml
version: '3'

vars:
  COMPOSE_DEV: -f docker-compose.base.yml -f docker-compose.dev.yml --env-file .env.dev

tasks:
  up:
    desc: Démarrer Keycloak en mode développement
    cmds:
      - docker compose {{.COMPOSE_DEV}} up -d

  down:
    desc: Arrêter Keycloak en mode développement
    cmds:
      - docker compose {{.COMPOSE_DEV}} down

  logs:
    desc: Afficher les logs en mode développement
    cmds:
      - docker compose {{.COMPOSE_DEV}} logs -f

  logs-init:
    desc: Afficher les logs d'import en mode développement
    cmds:
      - docker compose {{.COMPOSE_DEV}} logs -f keycloak-init

  restart:
    desc: Redémarrer Keycloak en mode développement
    cmds:
      - docker compose {{.COMPOSE_DEV}} restart

  restart-init:
    desc: Redémarrer l'import du realm en mode développement
    cmds:
      - docker compose {{.COMPOSE_DEV}} restart keycloak-init

  build:
    desc: Rebuilder l'image Keycloak pour le développement
    cmds:
      - docker compose {{.COMPOSE_DEV}} build

  rebuild:
    desc: Rebuilder et redémarrer en mode développement
    cmds:
      - task: down
      - task: build
      - task: up
```

---

### Production (`prod:`)

Commandes pour l'environnement de production.

| Commande | Description | Détail |
|----------|-------------|--------|
| `task prod:up` | Démarrer Keycloak en PROD | Lance le conteneur en arrière-plan |
| `task prod:down` | Arrêter Keycloak en PROD | Stoppe et supprime le conteneur |
| `task prod:logs` | Afficher les logs PROD | Suit les logs en temps réel |
| `task prod:deploy` | Déploiement complet | Build image + démarrage |

**Variables utilisées :**

```yaml
vars:
  IMAGE_NAME: keycloak
  IMAGE_TAG: 26.1.1-theme-v1
  IMAGE: "{{.IMAGE_NAME}}:{{.IMAGE_TAG}}"
  COMPOSE_PROD: -f docker-compose.base.yml -f docker-compose.prod.yml --env-file .env.prod
```

**Détail `tasks/prod.yml` :**

```yaml
version: '3'

vars:
  IMAGE_NAME: keycloak
  IMAGE_TAG: 26.1.1-theme-v1
  IMAGE: "{{.IMAGE_NAME}}:{{.IMAGE_TAG}}"
  COMPOSE_PROD: -f docker-compose.base.yml -f docker-compose.prod.yml --env-file .env.prod

tasks:
  up:
    desc: Démarrer Keycloak en production
    cmds:
      - docker compose {{.COMPOSE_PROD}} up -d

  down:
    desc: Arrêter Keycloak en production
    cmds:
      - docker compose {{.COMPOSE_PROD}} down

  logs:
    desc: Afficher les logs en production
    cmds:
      - docker compose {{.COMPOSE_PROD}} logs -f

  deploy:
    desc: Full production deploy (build image + up)
    cmds:
      - docker build -f docker/Dockerfile -t {{.IMAGE}} .
      - task: up
```

> **`prod:deploy`** exécute séquentiellement : build de l'image Docker puis démarrage du conteneur. C'est la commande recommandée pour un déploiement complet.

---

### Image Docker (`image:`)

Commandes pour la gestion des images Docker.

| Commande | Description | Détail |
|----------|-------------|--------|
| `task image:build` | Builder l'image PROD | Crée l'image avec le thème embarqué |
| `task image:prune` | Nettoyer les images inutilisées | `docker image prune -f` |

**Variables utilisées :**

```yaml
vars:
  IMAGE_NAME: keycloak
  IMAGE_TAG: 26.1.1-theme-v1
  IMAGE: "{{.IMAGE_NAME}}:{{.IMAGE_TAG}}"
```

**Détail `tasks/image.yml` :**

```yaml
version: '3'

vars:
  IMAGE_NAME: keycloak
  IMAGE_TAG: 26.1.1-theme-v1
  IMAGE: "{{.IMAGE_NAME}}:{{.IMAGE_TAG}}"

tasks:
  build:
    desc: Build Keycloak production image
    cmds:
      - docker build -f docker/Dockerfile -t {{.IMAGE}} .

  prune:
    desc: Cleanup unused Docker images (safe)
    cmds:
      - docker image prune -f
```

---

## Résumé rapide

### Commandes les plus utilisées

| Situation | Commande |
|-----------|----------|
| **Premier setup DEV** | `task env:dev && task dev:up` |
| **Développement quotidien** | `task dev:up` |
| **Voir les logs DEV** | `task dev:logs` |
| **Redémarrer après modif** | `task dev:restart` |
| **Arrêter le DEV** | `task dev:down` |
| **Premier setup PROD** | `task env:prod` puis configurer `.env.prod` |
| **Déployer en PROD** | `task prod:deploy` |
| **Voir les logs PROD** | `task prod:logs` |
| **Arrêter la PROD** | `task prod:down` |
| **Nettoyer les images** | `task image:prune` |
| **Lister toutes les commandes** | `task` ou `task --list` |

### Flux typiques

**DEV — Premier lancement :**
```bash
task env:dev        # Créer .env.dev
task dev:up         # Démarrer
task dev:logs       # Vérifier les logs
```

**DEV — Après modification du thème ou realm :**
```bash
task dev:restart    # Redémarrer pour prendre en compte les changements
```

**PROD — Déploiement complet :**
```bash
task env:prod       # Créer .env.prod (une seule fois)
# Éditer .env.prod avec les valeurs de production
task prod:deploy    # Build image + démarrage
task prod:logs      # Vérifier
```

**Maintenance — Nettoyage :**
```bash
task image:prune    # Supprimer les images Docker inutilisées
```

---

[← Déploiement](./deployment.md) | [Retour à l'index](./index.md)
