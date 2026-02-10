# C1 - Diagramme de Contexte Système

> **Niveau 1 du modèle C4** — Vue la plus haute : le système Keycloak SSO, ses utilisateurs et les systèmes externes avec lesquels il interagit.

[← Retour à l'index](./index.md) | [Niveau suivant : C2 - Conteneurs →](./c4-containers.md)

---

## Vue d'ensemble

Le **Keycloak SSO** est un serveur d'identité centralisé qui fournit l'authentification et l'autorisation pour les applications clientes via le protocole **OpenID Connect (OIDC)**.

---

## Diagramme de contexte

```
┌─────────────────────────────────────────────────────────────────────┐
│                        ENVIRONNEMENT EXTERNE                        │
│                                                                     │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────────┐    │
│  │  Utilisateur  │     │ Administrateur│     │  Application     │    │
│  │  Final        │     │ Système       │     │  Cliente         │    │
│  │  [Personne]   │     │  [Personne]   │     │  (ex: Keyblog)   │    │
│  └──────┬───────┘     └──────┬───────┘     │  [Système]       │    │
│         │                    │              └────────┬─────────┘    │
│         │                    │                       │              │
│         │  Authentification  │  Administration       │  OIDC        │
│         │  OIDC              │  Console Keycloak     │  Auth Code   │
│         │                    │                       │  Flow        │
└─────────┼────────────────────┼───────────────────────┼──────────────┘
          │                    │                       │
          ▼                    ▼                       ▼
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│                    ┌───────────────────────┐                        │
│                    │                       │                        │
│                    │   KEYCLOAK SSO        │                        │
│                    │   [Système logiciel]  │                        │
│                    │                       │                        │
│                    │   Serveur d'identité  │                        │
│                    │   centralisé v26.1.1  │                        │
│                    │   + Thème Keycloakify │                        │
│                    │                       │                        │
│                    └───────────┬───────────┘                        │
│                                │                                    │
│                    PÉRIMÈTRE DU SYSTÈME                             │
└────────────────────────────────┼────────────────────────────────────┘
                                 │
                                 │  Stockage des données
                                 │  (sessions, users, realms)
                                 ▼
                    ┌───────────────────────┐
                    │                       │
                    │   PostgreSQL          │
                    │   [Système externe]   │
                    │                       │
                    │   Base de données     │
                    │   relationnelle       │
                    │                       │
                    └───────────────────────┘
```

---

## Acteurs et systèmes

### Personnes (Acteurs)

| Acteur | Rôle | Interaction avec Keycloak |
|--------|------|---------------------------|
| **Utilisateur final** | Utilisateur des applications clientes | S'authentifie via les pages de login Keycloak (thème Keycloakify). Gère son profil, mot de passe, sessions. |
| **Administrateur système** | Gère la configuration Keycloak | Accède à la console d'administration pour gérer les realms, clients, utilisateurs, rôles et groupes. |

### Systèmes externes

| Système | Type | Interaction |
|---------|------|-------------|
| **Application cliente (Keyblog)** | Application web | Délègue l'authentification à Keycloak via OIDC Authorization Code Flow. Reçoit des tokens JWT contenant l'identité et les rôles de l'utilisateur. |
| **PostgreSQL** | Base de données | Stocke toutes les données persistantes de Keycloak : utilisateurs, sessions, realms, clients, rôles, groupes, événements. |
| **Reverse Proxy (PROD)** | Infrastructure réseau | En production, termine le TLS (HTTPS) et transmet les requêtes à Keycloak via HTTP avec les headers `X-Forwarded-*`. |

---

## Flux d'authentification principal

```
Utilisateur          Application Cliente         Keycloak SSO          PostgreSQL
    │                       │                        │                     │
    │  1. Accède à l'app    │                        │                     │
    │──────────────────────>│                        │                     │
    │                       │                        │                     │
    │                       │  2. Redirect vers      │                     │
    │                       │     /auth (OIDC)       │                     │
    │                       │───────────────────────>│                     │
    │                       │                        │                     │
    │  3. Page de login     │                        │                     │
    │<───────────────────────────────────────────────│                     │
    │     (Thème Keycloakify)                        │                     │
    │                       │                        │                     │
    │  4. Saisie credentials│                        │                     │
    │───────────────────────────────────────────────>│                     │
    │                       │                        │  5. Vérifie user    │
    │                       │                        │────────────────────>│
    │                       │                        │<────────────────────│
    │                       │                        │                     │
    │                       │  6. Authorization Code │                     │
    │<───────────────────────────────────────────────│                     │
    │──────────────────────>│                        │                     │
    │                       │                        │                     │
    │                       │  7. Échange code       │                     │
    │                       │     → tokens JWT       │                     │
    │                       │───────────────────────>│                     │
    │                       │<───────────────────────│                     │
    │                       │                        │                     │
    │  8. Accès autorisé    │                        │                     │
    │<──────────────────────│                        │                     │
    │                       │                        │                     │
```

---

## Périmètre du système

### Ce qui est DANS le périmètre

- Serveur Keycloak (authentification, autorisation)
- Configuration des realms (clients, rôles, groupes, scopes)
- Thème Keycloakify (UI personnalisée)
- Infrastructure Docker (conteneurisation)
- Automatisation Taskfile (build, deploy)

### Ce qui est HORS du périmètre

- Les applications clientes elles-mêmes (ex: Keyblog)
- Le serveur PostgreSQL (infrastructure externe)
- Le reverse proxy / load balancer (infrastructure réseau)
- Le système de monitoring / observabilité
- La pipeline CI/CD

---

## Décisions architecturales clés

| Décision | Justification |
|----------|---------------|
| **Keycloak v26.1.1** | Version LTS stable, support Quarkus natif |
| **OpenID Connect** | Standard industriel, interopérable, tokens JWT |
| **Thème Keycloakify (JAR)** | Thème React moderne, déployé comme provider (pas legacy) |
| **Séparation DEV/PROD** | Sécurité et reproductibilité en production |
| **PostgreSQL** | Base de données recommandée par Keycloak pour la production |
| **Image Docker immuable (PROD)** | Reproductibilité, versioning, rollback instantané |

---

[← Retour à l'index](./index.md) | [Niveau suivant : C2 - Conteneurs →](./c4-containers.md)
