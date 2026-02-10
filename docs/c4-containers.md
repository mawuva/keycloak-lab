# C2 - Diagramme de Conteneurs

> **Niveau 2 du modèle C4** — Zoom sur le système Keycloak SSO : les conteneurs techniques (services, bases de données) et leurs interactions.

[← C1 - Contexte](./c4-context.md) | [Retour à l'index](./index.md) | [C3 - Composants →](./c4-components.md)

---

## Définition

Dans le modèle C4, un **conteneur** est une unité déployable indépendamment : une application, un service, une base de données, un système de fichiers, etc. Ce n'est pas nécessairement un conteneur Docker (même si dans ce projet, c'est le cas).

---

## Diagramme de conteneurs

### Environnement DEV

```
┌──────────────────────────────────────────────────────────────────────────┐
│                          Machine développeur                             │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐     │
│  │                Docker Network: keycloak-sso-network             │     │
│  │                                                                 │     │
│  │  ┌───────────────────────────────────────────────────────┐      │     │
│  │  │          Keycloak (conteneur: keycloak-sso)           │      │     │
│  │  │                                                       │      │     │
│  │  │  Image: quay.io/keycloak/keycloak:26.1.1              │      │     │
│  │  │  Commande: start-dev --import-realm                   │      │     │
│  │  │  Port: 8083 → 8080                                    │      │     │
│  │  │                                                       │      │     │
│  │  │  Volumes montés:                                      │      │     │
│  │  │  ├── ./realms/dev-realm.json → /opt/.../import/       │      │     │
│  │  │  └── ./providers/keycloak-theme.jar → /opt/.../       │      │     │
│  │  │       providers/                                      │      │     │
│  │  │                                                       │      │     │
│  │  └───────────────────────┬───────────────────────────────┘      │     │
│  │                          │                                      │     │
│  │                          │ JDBC (PostgreSQL)                    │     │
│  │                          ▼                                      │     │
│  │  ┌───────────────────────────────────────────────────────┐      │     │
│  │  │              PostgreSQL (externe ou local)             │      │     │
│  │  │                                                       │      │     │
│  │  │  URL: jdbc:postgresql://postgres:5432/keycloak_sso_lab│      │     │
│  │  │  User: postgres / Password: root                      │      │     │
│  │  │                                                       │      │     │
│  │  └───────────────────────────────────────────────────────┘      │     │
│  │                                                                 │     │
│  └─────────────────────────────────────────────────────────────────┘     │
│                                                                          │
│  ┌──────────────────────┐                                                │
│  │  Navigateur          │──── http://localhost:8083 ────────────────────>│
│  │  (Développeur)       │                                                │
│  └──────────────────────┘                                                │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

### Environnement PROD

```
┌──────────────────────────────────────────────────────────────────────────┐
│                          Serveur de production                           │
│                                                                          │
│                                                                          │
│  ┌──────────────────────┐                                                │
│  │  Reverse Proxy       │◄──── https://auth.example.com ────────────    │
│  │  (Nginx / Traefik)   │                                                │
│  │  Terminaison TLS     │                                                │
│  └──────────┬───────────┘                                                │
│             │ HTTP + X-Forwarded-* headers                               │
│             ▼                                                            │
│  ┌─────────────────────────────────────────────────────────────────┐     │
│  │                Docker Network: keycloak-sso-network             │     │
│  │                                                                 │     │
│  │  ┌───────────────────────────────────────────────────────┐      │     │
│  │  │          Keycloak (conteneur: keycloak-sso)           │      │     │
│  │  │                                                       │      │     │
│  │  │  Image: registry.example.com/keycloak:26.1.1-theme-v1│      │     │
│  │  │  Commande: start --import-realm                       │      │     │
│  │  │  Port: 8083 → 8080                                    │      │     │
│  │  │                                                       │      │     │
│  │  │  ✅ Thème Keycloakify embarqué dans l'image           │      │     │
│  │  │  ✅ kc.sh build pré-exécuté                           │      │     │
│  │  │  ✅ Aucun volume de code                              │      │     │
│  │  │                                                       │      │     │
│  │  │  Volume (read-only):                                  │      │     │
│  │  │  └── ./realms/prod-realm.json → /opt/.../import/ :ro  │      │     │
│  │  │                                                       │      │     │
│  │  │  Configuration:                                       │      │     │
│  │  │  ├── KC_HOSTNAME_STRICT: true                         │      │     │
│  │  │  ├── KC_HOSTNAME_STRICT_HTTPS: true                   │      │     │
│  │  │  ├── KC_PROXY: edge                                   │      │     │
│  │  │  └── KC_PROXY_HEADERS: xforwarded                     │      │     │
│  │  │                                                       │      │     │
│  │  └───────────────────────┬───────────────────────────────┘      │     │
│  │                          │                                      │     │
│  │                          │ JDBC (PostgreSQL)                    │     │
│  │                          ▼                                      │     │
│  │  ┌───────────────────────────────────────────────────────┐      │     │
│  │  │              PostgreSQL (externe)                      │      │     │
│  │  │                                                       │      │     │
│  │  │  URL: jdbc:postgresql://<host>:5432/keycloak_prod     │      │     │
│  │  │  Credentials: via variables d'environnement (.env)    │      │     │
│  │  │                                                       │      │     │
│  │  └───────────────────────────────────────────────────────┘      │     │
│  │                                                                 │     │
│  └─────────────────────────────────────────────────────────────────┘     │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## Inventaire des conteneurs

### Conteneur : Keycloak SSO

| Propriété | DEV | PROD |
|-----------|-----|------|
| **Image** | `quay.io/keycloak/keycloak:26.1.1` | `registry.example.com/keycloak:26.1.1-theme-v1` |
| **Commande** | `start-dev --import-realm` | `start --import-realm` |
| **Port exposé** | `8083:8080` | `8083:8080` |
| **Nom conteneur** | `keycloak-sso` | `keycloak-sso` |
| **Réseau** | `keycloak-sso-network` | `keycloak-sso-network` |
| **Restart policy** | aucune | `unless-stopped` |
| **Thème** | Volume monté (`.jar`) | Embarqué dans l'image |
| **Realm import** | Volume monté (`.json`) | Volume read-only (`.json`) |

### Conteneur : PostgreSQL

| Propriété | DEV | PROD |
|-----------|-----|------|
| **Rôle** | Stockage des données Keycloak | Stockage des données Keycloak |
| **URL** | `jdbc:postgresql://postgres:5432/keycloak_sso_lab` | Via `${KC_DB_URL}` |
| **Credentials** | `postgres` / `root` (défauts) | Via `${KC_DB_USERNAME}` / `${KC_DB_PASSWORD}` |
| **Gestion** | Peut être local ou externe | Toujours externe, managé |

---

## Réseau Docker

```yaml
networks:
  keycloak-sso-network:
    driver: bridge
```

Le réseau `keycloak-sso-network` est défini dans `docker-compose.base.yml` et partagé entre tous les environnements. Il isole les conteneurs du projet dans un réseau bridge dédié.

---

## Interactions entre conteneurs

| Source | Destination | Protocole | Description |
|--------|-------------|-----------|-------------|
| **Navigateur / App cliente** | Keycloak | HTTP(S) / OIDC | Authentification, tokens, userinfo |
| **Keycloak** | PostgreSQL | JDBC / TCP:5432 | Lecture/écriture des données persistantes |
| **Reverse Proxy** (PROD) | Keycloak | HTTP + X-Forwarded | Terminaison TLS, forwarding |
| **Administrateur** | Keycloak | HTTP(S) | Console d'administration (`/admin`) |

---

## Différences clés DEV vs PROD

| Aspect | DEV | PROD |
|--------|-----|------|
| **Mode Keycloak** | `start-dev` (pas de cache, hot-reload) | `start` (optimisé, cache activé) |
| **Thème** | Monté via volume (itération rapide) | Embarqué dans l'image (immuable) |
| **Build** | Pas de `kc.sh build` | `kc.sh build` pré-exécuté dans le Dockerfile |
| **Secrets** | Valeurs par défaut dans le compose | Variables d'environnement via `.env.prod` |
| **HTTPS** | Non (HTTP direct) | Oui (via reverse proxy, `KC_PROXY=edge`) |
| **Hostname** | Pas de restriction | `KC_HOSTNAME_STRICT=true` |
| **Realm import** | Volume lecture/écriture | Volume read-only (`:ro`) |
| **Restart** | Manuel | `unless-stopped` |

---

## Stratégie Docker Compose multi-fichiers

Le projet utilise une stratégie de **composition par overlay** :

```
docker-compose.base.yml    →  Configuration commune (réseau, nom conteneur)
       +
docker-compose.dev.yml     →  Override DEV (image officielle, volumes, start-dev)
       ou
docker-compose.prod.yml    →  Override PROD (image custom, start, sécurité)
```

**Commande DEV :**
```bash
docker compose -f docker-compose.base.yml -f docker-compose.dev.yml --env-file .env.dev up -d
```

**Commande PROD :**
```bash
docker compose -f docker-compose.base.yml -f docker-compose.prod.yml --env-file .env.prod up -d
```

Cette approche évite la duplication de configuration et permet de maintenir un seul point de vérité pour les éléments communs.

---

[← C1 - Contexte](./c4-context.md) | [Retour à l'index](./index.md) | [C3 - Composants →](./c4-components.md)
