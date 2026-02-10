# C3 - Diagramme de Composants

> **Niveau 3 du modèle C4** — Zoom sur le conteneur Keycloak : ses composants internes (Realm, Clients, Rôles, Groupes, Scopes, Thème).

[← C2 - Conteneurs](./c4-containers.md) | [Retour à l'index](./index.md) | [C4 - Code →](./c4-code.md)

---

## Vue d'ensemble

Le conteneur **Keycloak SSO** est composé de plusieurs modules logiques qui collaborent pour fournir l'authentification et l'autorisation. Chaque composant a un rôle précis dans la chaîne d'identité.

---

## Diagramme de composants

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        Keycloak SSO (conteneur)                             │
│                                                                             │
│  ┌────────────────────────────────────────────────────────────────────┐     │
│  │                        Realm: my-realm                             │     │
│  │                                                                    │     │
│  │  ┌──────────────────┐    ┌──────────────────┐                      │     │
│  │  │   Client OIDC    │    │   Client Scopes   │                     │     │
│  │  │   "keyblog"      │───>│                    │                     │     │
│  │  │                  │    │  ├── openid         │                     │     │
│  │  │  Confidential    │    │  ├── profile        │                     │     │
│  │  │  Auth Code Flow  │    │  ├── email          │                     │     │
│  │  │                  │    │  ├── roles          │                     │     │
│  │  └──────────────────┘    │  ├── groups         │                     │     │
│  │                          │  └── web-origins    │                     │     │
│  │                          └─────────┬──────────┘                     │     │
│  │                                    │                                │     │
│  │                          ┌─────────▼──────────┐                     │     │
│  │                          │ Protocol Mappers    │                     │     │
│  │                          │                     │                     │     │
│  │                          │ ├── username         │                    │     │
│  │                          │ ├── full name        │                    │     │
│  │                          │ ├── email            │                    │     │
│  │                          │ ├── realm roles      │                    │     │
│  │                          │ └── group membership │                    │     │
│  │                          └─────────────────────┘                     │     │
│  │                                                                    │     │
│  │  ┌──────────────────┐    ┌──────────────────┐                      │     │
│  │  │   Realm Roles    │    │     Groups        │                      │     │
│  │  │                  │    │                    │                      │     │
│  │  │  ├── admin       │◄───│  keyblog/          │                     │     │
│  │  │  └── member      │    │  ├── admins ──────>│ role: admin         │     │
│  │  │                  │    │  └── members ─────>│ role: member        │     │
│  │  │  Default role:   │    │                    │                      │     │
│  │  │  member          │    └──────────────────┘                      │     │
│  │  └──────────────────┘                                              │     │
│  │                                                                    │     │
│  │  ┌──────────────────┐                                              │     │
│  │  │   Users (DEV)    │                                              │     │
│  │  │                  │                                              │     │
│  │  │  admin@keyblog   │──── group: /keyblog/admins ──── role: admin  │     │
│  │  │  member@keyblog  │──── group: /keyblog/members ── role: member  │     │
│  │  │                  │                                              │     │
│  │  └──────────────────┘                                              │     │
│  │                                                                    │     │
│  └────────────────────────────────────────────────────────────────────┘     │
│                                                                             │
│  ┌────────────────────────────────────────────────────────────────────┐     │
│  │                    Keycloakify Theme (Provider JAR)                 │     │
│  │                                                                    │     │
│  │  Thème React personnalisé déployé comme provider Keycloak.         │     │
│  │  Remplace les pages : login, register, reset-password, etc.        │     │
│  │  Chemin: /opt/keycloak/providers/keycloak-theme.jar                │     │
│  │                                                                    │     │
│  └────────────────────────────────────────────────────────────────────┘     │
│                                                                             │
│  ┌────────────────────────────────────────────────────────────────────┐     │
│  │                    Keycloak Core Engine                             │     │
│  │                                                                    │     │
│  │  ├── Authentication SPI (login flows, brute force protection)      │     │
│  │  ├── Authorization SPI (policies, permissions)                     │     │
│  │  ├── Token Engine (JWT generation, validation, refresh)            │     │
│  │  ├── Session Manager (user sessions, SSO sessions)                 │     │
│  │  ├── Event System (login events, admin events)                     │     │
│  │  └── Admin REST API + Console                                      │     │
│  │                                                                    │     │
│  └────────────────────────────────────────────────────────────────────┘     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Détail des composants

### 1. Realm : `my-realm`

Le **realm** est l'unité d'isolation principale dans Keycloak. Toute la configuration d'identité est contenue dans un realm.

| Propriété | Valeur | Description |
|-----------|--------|-------------|
| `realm` | `my-realm` | Identifiant unique du realm |
| `displayName` | `My Realm` | Nom affiché dans l'UI |
| `enabled` | `true` | Realm actif |
| `registrationAllowed` | `true` | Inscription publique autorisée |
| `registrationEmailAsUsername` | `true` | L'email sert de username |
| `verifyEmail` | `true` | Vérification email obligatoire |
| `loginWithEmailAllowed` | `true` | Login par email autorisé |
| `duplicateEmailsAllowed` | `false` | Emails uniques |
| `resetPasswordAllowed` | `true` | Réinitialisation mot de passe |
| `editUsernameAllowed` | `false` | Username non modifiable |
| `bruteForceProtected` | `true` | Protection brute force activée |

---

### 2. Client OIDC : `keyblog`

Le client représente l'application qui délègue son authentification à Keycloak.

| Propriété | Valeur | Description |
|-----------|--------|-------------|
| `clientId` | `keyblog` | Identifiant du client |
| `name` | `Keyblog` | Nom affiché |
| `protocol` | `openid-connect` | Protocole OIDC |
| `publicClient` | `false` | Client **confidentiel** (avec secret) |
| `clientAuthenticatorType` | `client-secret` | Authentification par secret |
| `standardFlowEnabled` | `true` | Authorization Code Flow activé |
| `directAccessGrantsEnabled` | `false` | Resource Owner Password désactivé |
| `serviceAccountsEnabled` | `false` | Pas de service account |

**Redirect URIs :**

| Environnement | URIs |
|---------------|------|
| **DEV** | `http://localhost:8000/auth/callback`, `http://localhost:8000/*` |
| **PROD** | `https://your-domain-name.com/auth/callback`, `https://your-domain-name.com/*` |

**Web Origins :**

| Environnement | Origins |
|---------------|---------|
| **DEV** | `http://localhost:8000` |
| **PROD** | `https://your-domain-name.com` |

---

### 3. Client Scopes

Les **client scopes** définissent quelles informations sont incluses dans les tokens JWT.

| Scope | Protocol | Mappers inclus | Description |
|-------|----------|----------------|-------------|
| `openid` | openid-connect | — | Scope de base OIDC (obligatoire) |
| `profile` | openid-connect | `username`, `full name` | Informations de profil utilisateur |
| `email` | openid-connect | `email` | Adresse email |
| `roles` | openid-connect | `realm roles` | Rôles du realm dans le token |
| `groups` | openid-connect | `group membership` | Appartenance aux groupes |
| `web-origins` | openid-connect | — | Origins autorisées pour CORS |

---

### 4. Protocol Mappers

Les **protocol mappers** transforment les données utilisateur en claims JWT.

| Mapper | Type | Claim | Tokens |
|--------|------|-------|--------|
| `username` | `oidc-usermodel-attribute-mapper` | `preferred_username` | ID, Access, Userinfo |
| `full name` | `oidc-full-name-mapper` | `name` | ID, Access, Userinfo |
| `email` | `oidc-usermodel-property-mapper` | `email` | ID, Access, Userinfo |
| `realm roles` | `oidc-usermodel-realm-role-mapper` | `realm_access.roles` | ID, Access |
| `group membership` | `oidc-group-membership-mapper` | `groups` | ID, Access, Userinfo |

**Exemple de token JWT décodé :**

```json
{
  "preferred_username": "admin@keyblog.com",
  "name": "Admin User",
  "email": "admin@keyblog.com",
  "realm_access": {
    "roles": ["admin", "member"]
  },
  "groups": ["admins"]
}
```

---

### 5. Realm Roles

| Rôle | Description | Assignation |
|------|-------------|-------------|
| `admin` | Administrateur de l'application | Via groupe `/keyblog/admins` |
| `member` | Membre standard | Via groupe `/keyblog/members` (rôle par défaut) |

**Rôle par défaut :** `member` — Tout nouvel utilisateur inscrit reçoit automatiquement le rôle `member` via le `defaultRole` composite.

---

### 6. Groups

La hiérarchie de groupes organise les utilisateurs et assigne automatiquement les rôles.

```
keyblog/                    (groupe parent)
├── admins                  → rôle: admin
└── members                 → rôle: member
```

L'assignation d'un utilisateur à un groupe lui confère automatiquement le rôle associé. Cela permet une gestion RBAC (Role-Based Access Control) propre et scalable.

---

### 7. Thème Keycloakify

| Propriété | Détail |
|-----------|--------|
| **Type** | Provider JAR (pas un thème legacy) |
| **Fichier** | `keycloak-theme.jar` (~2.3 Mo) |
| **Emplacement** | `/opt/keycloak/providers/` |
| **Pages personnalisées** | Login, Register, Reset Password, etc. |
| **Technologie** | React (via Keycloakify) |

> **Important** : Un thème Keycloakify est un **provider**, pas un thème classique. Il doit toujours être placé dans `/opt/keycloak/providers/`, jamais dans `/opt/keycloak/themes/`.

---

### 8. Keycloak Core Engine

Le moteur interne de Keycloak fournit les services fondamentaux :

| Service | Rôle |
|---------|------|
| **Authentication SPI** | Gère les flux de login, MFA, brute force protection |
| **Token Engine** | Génère et valide les tokens JWT (access, refresh, ID) |
| **Session Manager** | Gère les sessions utilisateur et SSO |
| **Event System** | Émet des événements (login, logout, erreurs) |
| **Admin REST API** | API programmatique pour la gestion |
| **Admin Console** | Interface web d'administration |

---

## Relations entre composants

```
Utilisateur ──── [login] ────> Keycloakify Theme
                                      │
                                      ▼
                               Authentication SPI
                                      │
                                      ▼
                               Token Engine ──── [génère JWT] ────> Application Cliente
                                      │
                                      │ inclut claims via:
                                      ▼
                               Protocol Mappers
                                ├── username → preferred_username
                                ├── email → email
                                ├── roles → realm_access.roles
                                └── groups → groups
                                      │
                                      │ données provenant de:
                                      ▼
                               Realm (users, roles, groups)
                                      │
                                      │ persisté dans:
                                      ▼
                               PostgreSQL
```

---

[← C2 - Conteneurs](./c4-containers.md) | [Retour à l'index](./index.md) | [C4 - Code →](./c4-code.md)
