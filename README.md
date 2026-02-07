# Keycloak Lab – Setup DEV & PROD

> 🚀 Configuration complète et professionnelle pour Keycloak v26+ avec thème Keycloakify

Ce dépôt contient un setup **clair, reproductible et orienté bonnes pratiques** pour utiliser **Keycloak (v26+)** avec :

* ✅ Des realms importés automatiquement
* 🎨 Un thème **Keycloakify** intégré
* 🔄 Une séparation nette **DEV / PROD**
* 🛡️ Sécurité et bonnes pratiques intégrées

## 🎯 Objectifs

1. **Développement rapide** - Itérations fluides avec volumes Docker
2. **Production sécurisée** - Image immuable, contrôlée et versionnée

## 📋 Table des matières

- [Philosophie générale](#philosophie-générale)
- [Arborescence du projet](#arborescence-recommandée)
- [Configuration Docker](#configuration-docker)
  - [Dockerfile (PROD)](#dockerfile-prod-uniquement)
  - [docker-compose.base.yml](#docker-composebaseyml)
  - [docker-compose.dev.yml](#docker-composedevyml)
  - [docker-compose.prod.yml](#docker-composeprodyml)
- [Automatisation avec Taskfile](#taskfileyml--automatisation-dev--prod)
- [Workflow recommandé](#workflow-recommandé)
- [Checklist PROD](#checklist-prod--keycloak-ready)
- [Règle d'or](#règle-dor-à-retenir)

---

## Philosophie générale

| Environnement | Stratégie             | Pourquoi                              |
| ------------- | --------------------- | ------------------------------------- |
| DEV / LAB     | Volumes Docker        | Itérations rapides, zéro rebuild      |
| PROD          | Image Docker immuable | Sécurité, reproductibilité, stabilité |

> ⚠️ Un thème Keycloakify est un **provider JAR**, pas un thème legacy.
> Il doit toujours aller dans `/opt/keycloak/providers`.

---

## Arborescence recommandée

```
keycloak/
├── docker/
│   └── Dockerfile
├── providers/
│   └── keycloak-theme.jar
├── realms/
│   ├── dev-realm.json
│   └── prod-realm.json
├── docker-compose.base.yml
├── docker-compose.dev.yml
├── docker-compose.prod.yml
├── Taskfile.yml
├── .env.prod
└── README.md
```

---

## 🐳 Configuration Docker

### 📦 Dockerfile (PROD uniquement)

Le Dockerfile sert à **construire une image Keycloak custom** contenant :

* ✅ La version exacte de Keycloak
* 🎨 Le thème Keycloakify embarqué
* 🚀 Un build optimisé pour la production

```dockerfile
# docker/Dockerfile
FROM quay.io/keycloak/keycloak:26.1.1

COPY providers/keycloak-theme.jar /opt/keycloak/providers/

RUN /opt/keycloak/bin/kc.sh build
```

⚠️ Ce Dockerfile **n’est pas utilisé directement par docker-compose.prod**.
Il sert à **fabriquer une image**, qui sera ensuite référencée par son nom.

---

### 🏗️ docker-compose.base.yml

Fichier générique sans `build` ni `image`, définit seulement le réseau et la configuration commune :

```yaml
version: '3.9'
services:
  keycloak:
    container_name: keycloak-sso
    networks:
      - keycloak-sso-network

networks:
  keycloak-sso-network:
    driver: bridge
```

---

### 🔧 docker-compose.dev.yml

Développement local avec volumes pour itération rapide :

```yaml
version: '3.9'
services:
  keycloak:
    image: quay.io/keycloak/keycloak:26.1.1
    command: start-dev --import-realm
    environment:
      KEYCLOAK_ADMIN: admin
      KEYCLOAK_ADMIN_PASSWORD: admin
    ports:
      - "8080:8080"
    volumes:
      - ./providers/keycloak-theme.jar:/opt/keycloak/providers/keycloak-theme.jar
      - ./realms/dev-realm.json:/opt/keycloak/data/import/realm.json
```

---

### 🚀 docker-compose.prod.yml

Production avec image versionnée, pas de build, pas de volumes de code :

```yaml
version: '3.9'
services:
  keycloak:
    image: keycloak:26.1.1-theme-v1
    command: start --import-realm
    environment:
      KC_DB: postgres
      KC_DB_URL: ${KC_DB_URL}
      KC_DB_USERNAME: ${KC_DB_USERNAME}
      KC_DB_PASSWORD: ${KC_DB_PASSWORD}

      KEYCLOAK_ADMIN: ${KEYCLOAK_ADMIN}
      KEYCLOAK_ADMIN_PASSWORD: ${KEYCLOAK_ADMIN_PASSWORD}

      KC_HOSTNAME: auth.example.com
      KC_HOSTNAME_STRICT: true
      KC_HOSTNAME_STRICT_HTTPS: true
      KC_PROXY: edge
      KC_PROXY_HEADERS: xforwarded
    volumes:
      - ./realms/prod-realm.json:/opt/keycloak/data/import/realm.json:ro
    ports:
      - "8083:8080"
    restart: unless-stopped
```

---

## ⚙️ Automatisation avec Taskfile

```yaml
version: '3'

vars:
  IMAGE_NAME: keycloak
  IMAGE_TAG: 26.1.1-theme-v1
  IMAGE: "{{.IMAGE_NAME}}:{{.IMAGE_TAG}}"

tasks:
  theme:build:
    desc: Build Keycloakify theme
    cmds:
      - pnpm build-keycloak-theme

  image:build:
    desc: Build Keycloak production image
    deps:
      - theme:build
    cmds:
      - docker build -t {{.IMAGE}} .

  prod:up:
    desc: Start Keycloak in production
    cmds:
      - docker compose -f docker-compose.base.yml -f docker-compose.prod.yml up -d

  prod:deploy:
    desc: Full production deploy (build + up)
    cmds:
      - task image:build
      - task prod:up

  prod:down:
    desc: Stop production containers
    cmds:
      - docker compose -f docker-compose.base.yml -f docker-compose.prod.yml down

  docker:prune:
    desc: Cleanup unused Docker images (safe)
    cmds:
      - docker image prune -f
```

---

## 🔄 Workflow recommandé

### 🛠️ Développement

```bash
task theme:build
docker compose -f docker-compose.base.yml -f docker-compose.dev.yml up
```

### 🚀 Production

```bash
task prod:deploy
```

* build thème
* build image
* lancement prod

✅ Sécurisé, reproductible, versionné, sans surprise.

---

## 🤔 Pourquoi le build séparé en production ?

### 🎯 Objectif : Sécurité et Reproductibilité

En production, on **ne build jamais directement** avec `docker-compose`. Voici pourquoi :

#### 🚫 Ce qu'on évite
```bash
# ❌ JAMAIS en production
docker compose -f docker-compose.prod.yml up --build
```

#### ✅ Ce qu'on fait
```bash
# ✅ Toujours en production
task prod:deploy  # = build image séparément + déploiement
```

### 🔍 Les raisons fondamentales

| Aspect | Build direct (❌) | Build séparé (✅) |
|--------|------------------|------------------|
| **Sécurité** | Code source accessible dans le conteneur | Image immuable, sans code source |
| **Reproductibilité** | Dépend de l'environnement de build local | Image identique sur tous les environnements |
| **Versioning** | Pas de traçabilité des versions | Image tagguée et versionnée |
| **Performance** | Build à chaque déploiement | Image réutilisable |
| **Audit** | Difficile à auditer | Image inspectable avant déploiement |

### 🏗️ Le workflow expliqué

1. **Build du thème** (`task theme:build`)
   - Génère le `.jar` Keycloakify
   - Valide la qualité du thème

2. **Build de l'image** (`task image:build`)
   - Crée une image Docker **immuable**
   - Intègre le thème dans `/opt/keycloak/providers`
   - Exécute `kc.sh build` une seule fois
   - Tag l'image (ex: `keycloak:26.1.1-theme-v1`)

3. **Déploiement** (`task prod:up`)
   - Utilise l'image pré-build
   - Démarre sans rebuild
   - Garantie le même résultat à chaque fois

### 🛡️ Avantages concrets

- **Rollback instantané** : Il suffit de changer le tag d'image
- **Tests avant prod** : L'image peut être testée en staging
- **CI/CD friendly** : Le build peut être fait dans une pipeline
- **Zero-downtime** : Pas de build pendant le déploiement

---

## ✅ Checklist PROD – Keycloak Ready

### 📦 Image & Déploiement

* [ ] Image Keycloak versionnée (pas `latest`)
* [ ] Thème Keycloakify intégré dans l’image
* [ ] Aucun volume de code en production
* [ ] `kc.sh build` exécuté dans l’image

### 🔐 Sécurité

* [ ] `KC_HOSTNAME_STRICT=true`
* [ ] `KC_HOSTNAME_STRICT_HTTPS=true`
* [ ] Accès admin console restreint (VPN / tunnel SSH / firewall)
* [ ] Compte admin différent du compte système

### 🗄️ Base de données

* [ ] DB externe (Postgres recommandé)
* [ ] Credentials via variables d’environnement
* [ ] Sauvegardes automatiques

### 🌐 Proxy & HTTPS

* [ ] `KC_PROXY=edge`
* [ ] Headers proxy configurés
* [ ] HTTPS forcé côté reverse proxy

### 📊 Observabilité

* [ ] Health checks activés (`/health/ready`)
* [ ] Logs centralisés ou exportables

---

## Règle d’or à retenir

> **DEV** = volumes, rapidité, souplesse  
> **PROD** = image immuable, sécurité, contrôle
