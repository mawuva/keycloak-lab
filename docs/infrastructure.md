# Infrastructure Docker

> Documentation détaillée de l'infrastructure Docker du projet Keycloak SSO : architecture multi-fichiers, réseau, volumes, build et stratégie d'images.

[← C4 - Code](./c4-code.md) | [Retour à l'index](./index.md) | [Configuration Realm →](./realm-configuration.md)

---

## Architecture Docker multi-fichiers

Le projet utilise une stratégie de **composition par overlay** avec Docker Compose. Trois fichiers se combinent pour former la configuration finale selon l'environnement cible.

### Principe de fonctionnement

```
docker-compose.base.yml        Socle commun (réseau, nom conteneur)
         │
         ├──── + docker-compose.dev.yml      = Configuration DEV complète
         │
         └──── + docker-compose.prod.yml     = Configuration PROD complète
```

Docker Compose fusionne les fichiers dans l'ordre spécifié avec `-f`. Les propriétés du second fichier **étendent ou remplacent** celles du premier.

---

## Fichier : `docker-compose.base.yml`

```yaml
services:
  keycloak:
    container_name: keycloak-sso
    networks:
      - keycloak-sso-network

networks:
  keycloak-sso-network:
    driver: bridge
```

### Rôle

- Définit le **nom fixe** du conteneur : `keycloak-sso`
- Crée le **réseau isolé** : `keycloak-sso-network` (bridge)
- Ne contient **aucune** directive `image`, `build`, `command`, `environment`, `ports` ou `volumes`
- Sert de **base neutre** que les fichiers DEV et PROD viennent compléter

### Réseau bridge

Le réseau `keycloak-sso-network` utilise le driver `bridge` par défaut de Docker :
- Isole les conteneurs du projet des autres conteneurs sur l'hôte
- Fournit une résolution DNS interne (les conteneurs se trouvent par nom)
- Permet la communication inter-conteneurs sans exposer de ports sur l'hôte

---

## Fichier : `docker-compose.dev.yml`

```yaml
services:
  keycloak:
    image: quay.io/keycloak/keycloak:26.1.1
    command: start-dev --import-realm
    environment:
      KC_DB: ${KC_DB:-postgres}
      KC_DB_URL: ${KC_DB_URL:-jdbc:postgresql://postgres:5432/keycloak_sso_lab}
      KC_DB_USERNAME: ${KC_DB_USERNAME:-postgres}
      KC_DB_PASSWORD: ${KC_DB_PASSWORD:-root}
      KEYCLOAK_ADMIN: ${KEYCLOAK_ADMIN:-admin}
      KEYCLOAK_ADMIN_PASSWORD: ${KEYCLOAK_ADMIN_PASSWORD:-admin}
    ports:
      - "8083:8080"
    volumes:
      - ./realms/dev-realm.json:/opt/keycloak/data/import/realm.json
      - ./providers/keycloak-theme.jar:/opt/keycloak/providers/keycloak-theme.jar
```

### Caractéristiques DEV

| Aspect | Détail |
|--------|--------|
| **Image** | Image officielle Keycloak directe (pas de build custom) |
| **Mode** | `start-dev` — Pas de cache, rechargement automatique des providers |
| **Import** | `--import-realm` — Importe le realm au démarrage |
| **Valeurs par défaut** | Syntaxe `${VAR:-default}` pour fonctionner sans `.env` |
| **Volumes** | Thème JAR et realm JSON montés depuis le filesystem local |
| **Port** | `8083` sur l'hôte → `8080` dans le conteneur |

### Volumes DEV

| Volume local | Cible dans le conteneur | Rôle |
|--------------|-------------------------|------|
| `./realms/dev-realm.json` | `/opt/keycloak/data/import/realm.json` | Configuration du realm importée au démarrage |
| `./providers/keycloak-theme.jar` | `/opt/keycloak/providers/keycloak-theme.jar` | Thème Keycloakify chargé comme provider |

> **Avantage** : Modifier le fichier `.jar` ou `.json` localement et redémarrer le conteneur suffit. Pas besoin de rebuild d'image.

---

## Fichier : `docker-compose.prod.yml`

```yaml
services:
  keycloak:
    image: registry.example.com/keycloak:26.1.1-theme-v1
    command: start --import-realm
    environment:
      KC_DB: ${KC_DB:-postgres}
      KC_DB_URL: ${KC_DB_URL}
      KC_DB_USERNAME: ${KC_DB_USERNAME}
      KC_DB_PASSWORD: ${KC_DB_PASSWORD}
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
    restart: unless-stopped
```

### Caractéristiques PROD

| Aspect | Détail |
|--------|--------|
| **Image** | Image custom pré-buildée avec thème embarqué |
| **Mode** | `start` — Mode production (cache activé, optimisé) |
| **Secrets** | Pas de valeurs par défaut pour les credentials (force la config explicite) |
| **Hostname** | Strict mode activé (HTTPS obligatoire) |
| **Proxy** | Configuration pour reverse proxy (`edge` + `xforwarded`) |
| **Volume** | Realm monté en **lecture seule** (`:ro`) |
| **Restart** | `unless-stopped` — Redémarrage automatique sauf arrêt manuel |

### Sécurité PROD

- **Pas de thème en volume** : Le JAR est embarqué dans l'image → immuable
- **Pas de valeurs par défaut pour les secrets** : `${KC_DB_PASSWORD}` sans `:-default` → erreur si non défini
- **Volume read-only** : Le realm ne peut pas être modifié depuis le conteneur
- **Restart policy** : Le service redémarre automatiquement en cas de crash

---

## Dockerfile (Production)

```dockerfile
FROM quay.io/keycloak/keycloak:26.1.1

COPY providers/keycloak-theme.jar /opt/keycloak/providers/

RUN /opt/keycloak/bin/kc.sh build
```

### Pipeline de build

```
1. FROM keycloak:26.1.1
   └── Image de base officielle Quarkus

2. COPY keycloak-theme.jar → /opt/keycloak/providers/
   └── Le thème Keycloakify est intégré comme provider

3. RUN kc.sh build
   └── Pré-compilation : découverte des providers, génération du cache,
       optimisation Quarkus. Cette étape est cruciale pour les performances
       en production.
```

### Contexte de build

Le fichier `.dockerignore` minimise le contexte de build :

```
Envoyé au daemon Docker :
  └── providers/keycloak-theme.jar (~2.3 Mo)

Exclu du contexte :
  ├── .git/, .env.*, *.md, LICENSE
  ├── docker-compose*.yml, Taskfile.yml, tasks/, realms/
  ├── node_modules/, src/, package.json, pnpm-lock.yaml
  ├── build/, dist/, target/
  └── *.log, logs/
```

> **Résultat** : Un contexte de build minimal (~2.3 Mo) pour un build rapide et sécurisé.

---

## Stratégie d'images

### Convention de nommage

```
<registry>/<name>:<keycloak-version>-theme-v<N>
```

**Exemple** : `registry.example.com/keycloak:26.1.1-theme-v1`

| Segment | Signification |
|---------|---------------|
| `registry.example.com` | Registry Docker privé |
| `keycloak` | Nom de l'image |
| `26.1.1` | Version de Keycloak |
| `theme-v1` | Version du thème Keycloakify |

### Cycle de vie des images

```
1. Développement du thème (Keycloakify)
   └── pnpm build-keycloak-theme → keycloak-theme.jar

2. Build de l'image Docker
   └── docker build -f docker/Dockerfile -t keycloak:26.1.1-theme-v1 .

3. (Optionnel) Push vers un registry
   └── docker push registry.example.com/keycloak:26.1.1-theme-v1

4. Déploiement
   └── docker compose ... up -d (utilise l'image taggée)

5. Rollback (si nécessaire)
   └── Changer le tag d'image dans docker-compose.prod.yml
       et relancer docker compose up -d
```

### DEV vs PROD

| Aspect | DEV | PROD |
|--------|-----|------|
| **Source de l'image** | Registry public Quay.io | Image custom locale ou registry privé |
| **Thème** | Monté via volume | Embarqué dans l'image |
| **`kc.sh build`** | Non exécuté (mode dev) | Pré-exécuté dans le Dockerfile |
| **Taille image** | ~500 Mo (image officielle) | ~500 Mo + thème + cache build |
| **Mutabilité** | Mutable (volumes) | Immuable |

---

## Ports

| Service | Port conteneur | Port hôte | Environnement |
|---------|---------------|-----------|---------------|
| Keycloak | 8080 | 8083 | DEV et PROD |

> Le port `8083` est utilisé sur l'hôte pour éviter les conflits avec d'autres services qui pourraient utiliser le port `8080`.

---

## Commandes Docker Compose

### DEV

```bash
# Démarrer
docker compose -f docker-compose.base.yml -f docker-compose.dev.yml --env-file .env.dev up -d

# Arrêter
docker compose -f docker-compose.base.yml -f docker-compose.dev.yml --env-file .env.dev down

# Logs
docker compose -f docker-compose.base.yml -f docker-compose.dev.yml --env-file .env.dev logs -f
```

### PROD

```bash
# Build image
docker build -f docker/Dockerfile -t keycloak:26.1.1-theme-v1 .

# Démarrer
docker compose -f docker-compose.base.yml -f docker-compose.prod.yml --env-file .env.prod up -d

# Arrêter
docker compose -f docker-compose.base.yml -f docker-compose.prod.yml --env-file .env.prod down
```

> **Conseil** : Utilisez les commandes Taskfile plutôt que ces commandes longues. Voir [Référence Taskfile](./taskfile-reference.md).

---

[← C4 - Code](./c4-code.md) | [Retour à l'index](./index.md) | [Configuration Realm →](./realm-configuration.md)
