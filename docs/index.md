# Keycloak SSO - Documentation Architecture C4

> Documentation complète de l'architecture du projet **Keycloak SSO Lab** selon le modèle C4 de Simon Brown.

---

## Qu'est-ce que le modèle C4 ?

Le **modèle C4** est une approche de documentation d'architecture logicielle qui utilise 4 niveaux de zoom progressifs :

| Niveau | Nom | Description | Public cible |
|--------|-----|-------------|--------------|
| **C1** | Contexte Système | Vue d'ensemble : le système et ses interactions externes | Tout le monde |
| **C2** | Conteneurs | Les grandes briques techniques (services, bases de données, etc.) | Équipe technique |
| **C3** | Composants | Les modules internes d'un conteneur | Développeurs |
| **C4** | Code | Le détail du code et de la configuration | Développeurs |

---

## Sommaire de la documentation

### Modèle C4 - Architecture

1. **[C1 - Contexte Système](./c4-context.md)**
   Vue d'ensemble du système Keycloak SSO, ses utilisateurs et ses interactions avec les systèmes externes.

2. **[C2 - Conteneurs](./c4-containers.md)**
   Les conteneurs techniques : Keycloak, PostgreSQL, Reverse Proxy, et leurs interactions.

3. **[C3 - Composants](./c4-components.md)**
   Les composants internes de Keycloak : Realm, Clients, Rôles, Groupes, Thème Keycloakify.

4. **[C4 - Code / Configuration](./c4-code.md)**
   Le détail de la configuration : fichiers JSON des realms, Docker Compose, variables d'environnement.

### Documentation technique

5. **[Infrastructure Docker](./infrastructure.md)**
   Architecture Docker multi-environnement, Dockerfile, Docker Compose, réseau.

6. **[Configuration du Realm](./realm-configuration.md)**
   Détail complet du realm `my-realm` : clients, scopes, rôles, groupes, utilisateurs.

7. **[Sécurité](./security.md)**
   Bonnes pratiques de sécurité, gestion des secrets, hardening production.

8. **[Guide de déploiement](./deployment.md)**
   Procédures de déploiement DEV et PROD, workflows, troubleshooting.

9. **[Référence Taskfile](./taskfile-reference.md)**
   Catalogue complet des commandes Taskfile disponibles.

---

## Arborescence du projet

```
keycloak-sso/
├── docker/
│   └── Dockerfile                  # Image PROD custom Keycloak + thème
├── providers/
│   └── keycloak-theme.jar          # Thème Keycloakify (provider JAR)
├── realms/
│   ├── dev-realm.json              # Configuration realm DEV (avec users de test)
│   └── prod-realm.json             # Configuration realm PROD (sans users)
├── tasks/
│   ├── dev.yml                     # Commandes Taskfile DEV
│   ├── prod.yml                    # Commandes Taskfile PROD
│   ├── image.yml                   # Commandes build image Docker
│   └── env.yml                     # Commandes gestion fichiers .env
├── docs/                           # ← Vous êtes ici
│   ├── index.md
│   ├── c4-context.md
│   ├── c4-containers.md
│   ├── c4-components.md
│   ├── c4-code.md
│   ├── infrastructure.md
│   ├── realm-configuration.md
│   ├── security.md
│   ├── deployment.md
│   └── taskfile-reference.md
├── docker-compose.base.yml         # Configuration commune (réseau)
├── docker-compose.dev.yml          # Override DEV (volumes, start-dev)
├── docker-compose.prod.yml         # Override PROD (image custom, start)
├── Taskfile.yml                    # Point d'entrée Taskfile
├── env.example                     # Template variables d'environnement
├── .env.dev                        # Variables DEV (gitignored)
├── .env.prod                       # Variables PROD (gitignored)
├── .dockerignore                   # Exclusions build Docker
├── .gitignore                      # Exclusions Git
└── README.md                       # README principal
```

---

## Stack technique

| Composant | Technologie | Version |
|-----------|-------------|---------|
| **Identity Provider** | Keycloak | 26.1.1 |
| **Thème** | Keycloakify | Provider JAR |
| **Base de données** | PostgreSQL | (externe) |
| **Conteneurisation** | Docker / Docker Compose | v3.9 |
| **Automatisation** | Taskfile | v3 |
| **Protocole** | OpenID Connect (OIDC) | - |

---

## Philosophie

| Environnement | Stratégie | Objectif |
|---------------|-----------|----------|
| **DEV** | Volumes Docker + `start-dev` | Itérations rapides, hot-reload |
| **PROD** | Image immuable + `start` | Sécurité, reproductibilité, audit |

> **Règle d'or** : DEV = souplesse, PROD = contrôle.