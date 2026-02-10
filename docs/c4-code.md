# C4 - Diagramme de Code / Configuration

> **Niveau 4 du modèle C4** — Le niveau le plus détaillé : la configuration exacte des fichiers, les structures de données et les relations entre les éléments de configuration.

[← C3 - Composants](./c4-components.md) | [Retour à l'index](./index.md) | [Infrastructure →](./infrastructure.md)

---

## Vue d'ensemble

Dans ce projet, le niveau C4 ne correspond pas à du code applicatif classique mais à la **configuration as code** : les fichiers JSON de realm, les fichiers Docker Compose, le Dockerfile et les variables d'environnement.

---

## 1. Structure des fichiers de configuration

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Configuration as Code                             │
│                                                                     │
│  ┌─────────────────┐   ┌─────────────────┐   ┌─────────────────┐  │
│  │  Realm Config   │   │  Docker Config   │   │  Task Config    │  │
│  │                 │   │                  │   │                 │  │
│  │  dev-realm.json │   │  Dockerfile      │   │  Taskfile.yml   │  │
│  │  prod-realm.json│   │  base.yml        │   │  tasks/dev.yml  │  │
│  │                 │   │  dev.yml         │   │  tasks/prod.yml │  │
│  │                 │   │  prod.yml        │   │  tasks/image.yml│  │
│  │                 │   │                  │   │  tasks/env.yml  │  │
│  └────────┬────────┘   └────────┬────────┘   └────────┬────────┘  │
│           │                     │                      │           │
│           │    ┌────────────────┼──────────────────┐   │           │
│           │    │                │                  │   │           │
│           ▼    ▼                ▼                  ▼   ▼           │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │                  Variables d'environnement                   │  │
│  │                                                             │  │
│  │  env.example  →  .env.dev (DEV)  /  .env.prod (PROD)       │  │
│  │                                                             │  │
│  └─────────────────────────────────────────────────────────────┘  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. Anatomie du Realm JSON

### Structure hiérarchique

```
realm.json
│
├── realm                          # Identifiant et paramètres globaux
│   ├── enabled, displayName
│   ├── registrationAllowed
│   ├── verifyEmail
│   ├── bruteForceProtected
│   └── ...
│
├── roles                          # Définition des rôles
│   └── realm[]
│       ├── { name: "admin" }
│       └── { name: "member" }
│
├── defaultRole                    # Rôle par défaut (composite)
│   └── composites.realm: ["member"]
│
├── clientScopes[]                 # Scopes OIDC
│   ├── openid
│   ├── profile
│   │   └── protocolMappers[]
│   │       ├── username → preferred_username
│   │       └── full name → name
│   ├── email
│   │   └── protocolMappers[]
│   │       └── email → email
│   ├── web-origins
│   ├── roles
│   │   └── protocolMappers[]
│   │       └── realm roles → realm_access.roles
│   └── groups
│       └── protocolMappers[]
│           └── group membership → groups
│
├── clients[]                      # Applications clientes
│   └── keyblog
│       ├── protocol: openid-connect
│       ├── publicClient: false
│       ├── standardFlowEnabled: true
│       ├── redirectUris[]
│       ├── webOrigins[]
│       └── defaultClientScopes[]
│
├── groups[]                       # Hiérarchie de groupes
│   └── keyblog
│       ├── admins → role: admin
│       └── members → role: member
│
└── users[] (DEV uniquement)       # Utilisateurs de test
    ├── admin@keyblog.com → /keyblog/admins
    └── member@keyblog.com → /keyblog/members
```

---

## 3. Différences DEV vs PROD dans le Realm

| Élément | `dev-realm.json` | `prod-realm.json` |
|---------|-------------------|---------------------|
| **Realm config** | Identique | Identique |
| **Roles** | Identique | Identique |
| **Default role** | Identique | Identique |
| **Client scopes** | Identique | Identique |
| **Client `keyblog`** | `redirectUris`: `http://localhost:8000/*` | `redirectUris`: `https://your-domain-name.com/*` |
| **Client `keyblog`** | `webOrigins`: `http://localhost:8000` | `webOrigins`: `https://your-domain-name.com` |
| **Groups** | Identique | Identique |
| **Users** | 2 utilisateurs de test (admin, member) | **Aucun utilisateur** |

> **Sécurité** : Le realm PROD ne contient **aucun utilisateur pré-configuré** avec des mots de passe en clair. Les utilisateurs sont créés via la console d'administration ou l'inscription publique.

---

## 4. Anatomie du Dockerfile

```dockerfile
# docker/Dockerfile
FROM quay.io/keycloak/keycloak:26.1.1      # 1. Image de base officielle

COPY providers/keycloak-theme.jar \
     /opt/keycloak/providers/               # 2. Copie du thème Keycloakify

RUN /opt/keycloak/bin/kc.sh build           # 3. Pré-build Keycloak (optimisation)
```

### Explication ligne par ligne

| Étape | Instruction | Rôle |
|-------|-------------|------|
| **1** | `FROM quay.io/keycloak/keycloak:26.1.1` | Utilise l'image officielle Keycloak v26.1.1 basée sur Quarkus |
| **2** | `COPY providers/...` | Intègre le thème Keycloakify comme provider JAR dans l'image |
| **3** | `RUN kc.sh build` | Pré-compile la configuration Keycloak (providers, cache, etc.) pour des performances optimales en production |

### Contexte de build Docker

Le `.dockerignore` exclut tout sauf ce qui est nécessaire :

```
✅ Inclus dans le build context :
   └── providers/keycloak-theme.jar

❌ Exclus du build context :
   ├── .git/, .env.*, README.md, *.md
   ├── docker-compose*.yml, Taskfile.yml, tasks/
   ├── realms/ (importés via volume, pas dans l'image)
   ├── node_modules/, src/, package.json
   ├── build/, dist/, target/
   └── *.log, logs/
```

---

## 5. Anatomie du Docker Compose

### `docker-compose.base.yml` — Configuration commune

```yaml
services:
  keycloak:
    container_name: keycloak-sso        # Nom fixe du conteneur
    networks:
      - keycloak-sso-network            # Réseau isolé

networks:
  keycloak-sso-network:
    driver: bridge                       # Réseau bridge Docker
```

**Rôle** : Définit les éléments partagés entre DEV et PROD. Pas d'`image`, pas de `build`, pas de `command`.

### `docker-compose.dev.yml` — Override DEV

```yaml
services:
  keycloak:
    image: quay.io/keycloak/keycloak:26.1.1    # Image officielle directe
    command: start-dev --import-realm            # Mode développement
    environment:
      KC_DB: ${KC_DB:-postgres}                  # Valeurs par défaut
      KC_DB_URL: ${KC_DB_URL:-jdbc:postgresql://postgres:5432/keycloak_sso_lab}
      KC_DB_USERNAME: ${KC_DB_USERNAME:-postgres}
      KC_DB_PASSWORD: ${KC_DB_PASSWORD:-root}
      KEYCLOAK_ADMIN: ${KEYCLOAK_ADMIN:-admin}
      KEYCLOAK_ADMIN_PASSWORD: ${KEYCLOAK_ADMIN_PASSWORD:-admin}
    ports:
      - "8083:8080"                              # Port exposé
    volumes:
      - ./realms/dev-realm.json:/opt/keycloak/data/import/realm.json
      - ./providers/keycloak-theme.jar:/opt/keycloak/providers/keycloak-theme.jar
```

**Points clés :**
- **`start-dev`** : Mode développement (pas de cache, rechargement automatique)
- **Valeurs par défaut** : Syntaxe `${VAR:-default}` pour fonctionner même sans `.env`
- **Volumes** : Thème et realm montés pour itération rapide sans rebuild

### `docker-compose.prod.yml` — Override PROD

```yaml
services:
  keycloak:
    image: registry.example.com/keycloak:26.1.1-theme-v1  # Image custom
    command: start --import-realm                           # Mode production
    environment:
      KC_DB: ${KC_DB:-postgres}
      KC_DB_URL: ${KC_DB_URL}                               # Pas de défaut !
      KC_DB_USERNAME: ${KC_DB_USERNAME}                      # Obligatoire
      KC_DB_PASSWORD: ${KC_DB_PASSWORD}                      # Obligatoire
      KEYCLOAK_ADMIN: ${KEYCLOAK_ADMIN}
      KEYCLOAK_ADMIN_PASSWORD: ${KEYCLOAK_ADMIN_PASSWORD}
      KC_HOSTNAME: ${KEYCLOAK_HOSTNAME}
      KC_HOSTNAME_STRICT: ${KEYCLOAK_HOSTNAME_STRICT:-true}
      KC_HOSTNAME_STRICT_HTTPS: ${KEYCLOAK_HOSTNAME_STRICT_HTTPS:-true}
      KC_PROXY: ${KEYCLOAK_PROXY:-edge}
      KC_PROXY_HEADERS: ${KEYCLOAK_PROXY_HEADERS:-xforwarded}
    volumes:
      - ./realms/prod-realm.json:/opt/keycloak/data/import/gc-realm.json:ro
    ports:
      - "8083:8080"
    restart: unless-stopped                                  # Auto-restart
```

**Points clés :**
- **`start`** : Mode production (cache activé, optimisé)
- **Pas de valeurs par défaut** pour les secrets : force la configuration explicite
- **Volume `:ro`** : Realm monté en lecture seule
- **`restart: unless-stopped`** : Redémarrage automatique

---

## 6. Variables d'environnement

### Template (`env.example`)

```bash
# Environnement
ENV=dev

# Keycloak Admin
KEYCLOAK_ADMIN=admin
KEYCLOAK_ADMIN_PASSWORD=CHANGE_THIS_SECURE_PASSWORD

# Base de données
KC_DB=postgres
KC_DB_URL=jdbc:postgresql://your-postgres-host:5432/keycloak_prod
KC_DB_USERNAME=keycloak_user
KC_DB_PASSWORD=CHANGE_THIS_SECURE_PASSWORD

# Hostname
KC_HOSTNAME=keycloak.yourdomain.com
KC_HOSTNAME_STRICT=true
KC_HOSTNAME_STRICT_HTTPS=false

# Proxy
KC_PROXY=edge
KC_PROXY_HEADERS=xforwarded
KC_HTTP_ENABLED=true

# Port
KEYCLOAK_PORT=8083

# HTTPS (optionnel, si Keycloak gère le SSL directement)
# KC_HTTPS_CERTIFICATE_FILE=/opt/keycloak/conf/cert.pem
# KC_HTTPS_CERTIFICATE_KEY_FILE=/opt/keycloak/conf/key.pem

# Import
INIT_MAX_RETRIES=60
INIT_RETRY_DELAY=10
```

### Matrice des variables

| Variable | DEV | PROD | Obligatoire PROD |
|----------|-----|------|------------------|
| `KC_DB` | `postgres` | `postgres` | Oui |
| `KC_DB_URL` | `jdbc:postgresql://postgres:5432/keycloak_sso_lab` | URL externe | **Oui** |
| `KC_DB_USERNAME` | `postgres` | Utilisateur dédié | **Oui** |
| `KC_DB_PASSWORD` | `root` | Mot de passe fort | **Oui** |
| `KEYCLOAK_ADMIN` | `admin` | Compte admin | **Oui** |
| `KEYCLOAK_ADMIN_PASSWORD` | `admin` | Mot de passe fort | **Oui** |
| `KC_HOSTNAME` | — | `auth.example.com` | **Oui** |
| `KC_HOSTNAME_STRICT` | — | `true` | Recommandé |
| `KC_HOSTNAME_STRICT_HTTPS` | — | `true` | Recommandé |
| `KC_PROXY` | — | `edge` | Si reverse proxy |
| `KC_PROXY_HEADERS` | — | `xforwarded` | Si reverse proxy |

---

## 7. Flux de données de configuration

```
env.example
    │
    │  task env:dev          task env:prod
    │  (copie)               (copie)
    ▼                        ▼
.env.dev                 .env.prod
    │                        │
    │  --env-file            │  --env-file
    ▼                        ▼
docker-compose.dev.yml   docker-compose.prod.yml
    │                        │
    │  -f (merge avec)       │  -f (merge avec)
    ▼                        ▼
docker-compose.base.yml  docker-compose.base.yml
    │                        │
    │  docker compose up     │  docker compose up
    ▼                        ▼
Conteneur Keycloak DEV   Conteneur Keycloak PROD
    │                        │
    │  --import-realm        │  --import-realm
    ▼                        ▼
dev-realm.json           prod-realm.json
(volume rw)              (volume ro)
```

---

## 8. Conventions de nommage

| Élément | Convention | Exemple |
|---------|------------|---------|
| **Image Docker** | `<registry>/<name>:<kc-version>-theme-v<N>` | `registry.example.com/keycloak:26.1.1-theme-v1` |
| **Conteneur** | `keycloak-sso` | Fixe via `container_name` |
| **Réseau** | `keycloak-sso-network` | Bridge isolé |
| **Realm** | `my-realm` | Kebab-case |
| **Client** | `keyblog` | Lowercase |
| **Rôles** | `admin`, `member` | Lowercase |
| **Groupes** | `keyblog/admins`, `keyblog/members` | Hiérarchique avec `/` |
| **Fichiers env** | `.env.<env>` | `.env.dev`, `.env.prod` |
| **Fichiers realm** | `<env>-realm.json` | `dev-realm.json`, `prod-realm.json` |
| **Fichiers task** | `<domaine>.yml` | `dev.yml`, `prod.yml`, `image.yml` |

---

[← C3 - Composants](./c4-components.md) | [Retour à l'index](./index.md) | [Infrastructure →](./infrastructure.md)
