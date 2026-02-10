# Guide de déploiement

> Procédures complètes de déploiement pour les environnements DEV et PROD, workflows, prérequis et troubleshooting.

[← Sécurité](./security.md) | [Retour à l'index](./index.md) | [Référence Taskfile →](./taskfile-reference.md)

---

## Prérequis

### Outils requis

| Outil | Version minimale | Usage |
|-------|-----------------|-------|
| **Docker** | 20.10+ | Conteneurisation |
| **Docker Compose** | v2+ (plugin) | Orchestration multi-conteneurs |
| **Task** (go-task) | v3+ | Automatisation des commandes |
| **Git** | 2.x | Versioning |

### Vérification des prérequis

```bash
docker --version
docker compose version
task --version
git --version
```

---

## Déploiement DEV

### 1. Cloner le projet

```bash
git clone <repo-url> keycloak-sso
cd keycloak-sso
```

### 2. Créer le fichier d'environnement

```bash
task env:dev
```

Cette commande copie `env.example` vers `.env.dev`. Elle ne s'exécute que si `.env.dev` n'existe pas déjà.

> **Optionnel** : Adapter les valeurs dans `.env.dev` si nécessaire (ports, credentials DB, etc.)

### 3. S'assurer que PostgreSQL est accessible

Le fichier `.env.dev` contient par défaut :

```
KC_DB_URL=jdbc:postgresql://postgres:5432/keycloak_sso_lab
KC_DB_USERNAME=postgres
KC_DB_PASSWORD=root
```

Assurez-vous qu'une instance PostgreSQL est accessible à cette URL. Si vous utilisez un PostgreSQL local ou un autre conteneur, adaptez les valeurs.

### 4. Démarrer Keycloak

```bash
task dev:up
```

Équivalent à :
```bash
docker compose -f docker-compose.base.yml -f docker-compose.dev.yml --env-file .env.dev up -d
```

### 5. Vérifier le démarrage

```bash
task dev:logs
```

Attendez de voir dans les logs :
```
Keycloak 26.1.1 on JVM (powered by Quarkus) started
```

### 6. Accéder à Keycloak

| URL | Description |
|-----|-------------|
| `http://localhost:8083` | Page d'accueil Keycloak |
| `http://localhost:8083/admin` | Console d'administration |
| `http://localhost:8083/realms/my-realm/account` | Console utilisateur |

**Credentials admin :**
- Username : `admin`
- Password : `admin`

**Utilisateurs de test :**
- `admin@keyblog.com` / `admin123` (rôle admin)
- `member@keyblog.com` / `member123` (rôle member)

### 7. Arrêter Keycloak

```bash
task dev:down
```

---

## Déploiement PROD

### 1. Créer le fichier d'environnement

```bash
task env:prod
```

### 2. Configurer les variables PROD

Éditez `.env.prod` avec les valeurs de production :

```bash
# OBLIGATOIRE — Adapter toutes ces valeurs
KEYCLOAK_ADMIN=admin-prod
KEYCLOAK_ADMIN_PASSWORD=<mot-de-passe-fort-16-chars-min>

KC_DB=postgres
KC_DB_URL=jdbc:postgresql://<host-postgres>:5432/keycloak_prod
KC_DB_USERNAME=keycloak_user
KC_DB_PASSWORD=<mot-de-passe-fort-16-chars-min>

KC_HOSTNAME=auth.yourdomain.com
KC_HOSTNAME_STRICT=true
KC_HOSTNAME_STRICT_HTTPS=true

KC_PROXY=edge
KC_PROXY_HEADERS=xforwarded
```

### 3. Configurer le realm PROD

Éditez `realms/prod-realm.json` :

- Remplacez `https://your-domain-name.com` par votre domaine réel dans :
  - `redirectUris`
  - `webOrigins`

### 4. Builder l'image Docker

```bash
task image:build
```

Équivalent à :
```bash
docker build -f docker/Dockerfile -t keycloak:26.1.1-theme-v1 .
```

### 5. Déployer

```bash
task prod:up
```

Ou en une seule commande (build + deploy) :
```bash
task prod:deploy
```

### 6. Vérifier le déploiement

```bash
task prod:logs
```

Vérifiez :
- Keycloak démarre sans erreur
- Le realm est importé correctement
- Le thème est chargé

### 7. Configurer le reverse proxy

Configurez votre reverse proxy (Nginx, Traefik, etc.) pour :

1. Terminer le TLS (HTTPS)
2. Transmettre les requêtes à `localhost:8083`
3. Ajouter les headers `X-Forwarded-*`

**Exemple Nginx :**

```nginx
server {
    listen 443 ssl;
    server_name auth.yourdomain.com;

    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;

    location / {
        proxy_pass http://localhost:8083;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-Port $server_port;
    }
}
```

### 8. Vérifier la santé

```bash
curl -s https://auth.yourdomain.com/health/ready
```

Réponse attendue :
```json
{
  "status": "UP",
  "checks": []
}
```

---

## Workflow complet

### DEV — Cycle de développement

```
┌──────────────────────────────────────────────────┐
│                                                  │
│  1. task env:dev          Créer .env.dev         │
│         │                                        │
│         ▼                                        │
│  2. task dev:up           Démarrer Keycloak      │
│         │                                        │
│         ▼                                        │
│  3. Développer / Tester                          │
│         │                                        │
│         ├── Modifier realm JSON → task dev:restart│
│         │                                        │
│         ├── Modifier thème JAR → task dev:restart │
│         │                                        │
│         └── Voir les logs → task dev:logs         │
│         │                                        │
│         ▼                                        │
│  4. task dev:down         Arrêter                │
│                                                  │
└──────────────────────────────────────────────────┘
```

### PROD — Cycle de déploiement

```
┌──────────────────────────────────────────────────┐
│                                                  │
│  1. task env:prod         Créer .env.prod        │
│         │                                        │
│         ▼                                        │
│  2. Configurer .env.prod + prod-realm.json       │
│         │                                        │
│         ▼                                        │
│  3. task prod:deploy      Build image + Start    │
│         │                                        │
│         ├── docker build (image immuable)        │
│         └── docker compose up -d                 │
│         │                                        │
│         ▼                                        │
│  4. Configurer reverse proxy (Nginx/Traefik)     │
│         │                                        │
│         ▼                                        │
│  5. Vérifier: health check + logs                │
│                                                  │
└──────────────────────────────────────────────────┘
```

---

## Mise à jour

### Mise à jour du thème

1. Obtenir le nouveau fichier `keycloak-theme.jar`
2. Remplacer `providers/keycloak-theme.jar`
3. **DEV** : `task dev:restart`
4. **PROD** :
   - Mettre à jour le tag d'image (ex: `theme-v2`)
   - `task prod:deploy`

### Mise à jour de Keycloak

1. Modifier la version dans :
   - `docker/Dockerfile` : `FROM quay.io/keycloak/keycloak:<new-version>`
   - `docker-compose.dev.yml` : `image: quay.io/keycloak/keycloak:<new-version>`
   - `tasks/image.yml` et `tasks/prod.yml` : `IMAGE_TAG`
2. Tester en DEV
3. Builder et déployer en PROD

### Mise à jour du realm

1. Modifier le fichier `realms/<env>-realm.json`
2. **DEV** : `task dev:restart` (le realm est ré-importé au démarrage)
3. **PROD** : `task prod:down && task prod:up`

> **Note** : L'option `--import-realm` n'écrase pas un realm existant par défaut. Pour forcer la mise à jour, il peut être nécessaire de supprimer le realm via la console admin avant de redémarrer.

---

## Rollback

### Rollback d'image (PROD)

```bash
# 1. Modifier le tag d'image dans docker-compose.prod.yml ou tasks/prod.yml
# 2. Redémarrer
task prod:down
task prod:up
```

### Rollback de realm

```bash
# 1. Restaurer le fichier realm JSON précédent (via git)
git checkout HEAD~1 -- realms/prod-realm.json

# 2. Redémarrer
task prod:down
task prod:up
```

---

## Troubleshooting

### Keycloak ne démarre pas

| Symptôme | Cause probable | Solution |
|----------|---------------|----------|
| `Connection refused` sur la DB | PostgreSQL non accessible | Vérifier l'URL et les credentials dans `.env` |
| `Realm already exists` | Realm déjà importé | Normal au 2ème démarrage, Keycloak skip l'import |
| `Provider not found` | JAR manquant ou corrompu | Vérifier `providers/keycloak-theme.jar` |
| Port `8083` déjà utilisé | Autre service sur le port | Changer le port dans le compose ou arrêter l'autre service |

### Problèmes d'authentification

| Symptôme | Cause probable | Solution |
|----------|---------------|----------|
| `Invalid redirect_uri` | URI non enregistrée dans le client | Ajouter l'URI dans `redirectUris` du realm JSON |
| `CORS error` | Origin non autorisée | Ajouter l'origin dans `webOrigins` du realm JSON |
| `Invalid client_secret` | Secret incorrect | Récupérer le secret depuis la console admin Keycloak |

### Problèmes Docker

| Symptôme | Cause probable | Solution |
|----------|---------------|----------|
| Image non trouvée | Image pas encore buildée | `task image:build` |
| Volume non monté | Chemin incorrect | Vérifier les chemins relatifs dans le compose |
| Réseau non trouvé | Fichier base.yml manquant | Toujours utiliser `-f docker-compose.base.yml` |

### Commandes de diagnostic

```bash
# État des conteneurs
docker ps -a | grep keycloak

# Logs détaillés
task dev:logs   # ou task prod:logs

# Inspecter le conteneur
docker inspect keycloak-sso

# Entrer dans le conteneur
docker exec -it keycloak-sso bash

# Vérifier les providers chargés
docker exec keycloak-sso ls /opt/keycloak/providers/

# Vérifier le health check
curl -s http://localhost:8083/health/ready
```

---

[← Sécurité](./security.md) | [Retour à l'index](./index.md) | [Référence Taskfile →](./taskfile-reference.md)
