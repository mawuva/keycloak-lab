# Configuration du Realm

> Documentation détaillée de la configuration du realm `my-realm` : paramètres globaux, client OIDC, scopes, protocol mappers, rôles, groupes et utilisateurs.

[← Infrastructure](./infrastructure.md) | [Retour à l'index](./index.md) | [Sécurité →](./security.md)

---

## Vue d'ensemble

Le realm `my-realm` est l'unité d'isolation principale de Keycloak. Il contient toute la configuration d'identité pour l'application **Keyblog** : authentification, autorisation, gestion des utilisateurs et émission de tokens.

---

## 1. Paramètres globaux du Realm

### Identification

| Paramètre | Valeur | Description |
|-----------|--------|-------------|
| `realm` | `my-realm` | Identifiant technique unique |
| `displayName` | `My Realm` | Nom affiché dans l'UI |
| `enabled` | `true` | Realm actif et fonctionnel |

### Inscription et login

| Paramètre | Valeur | Impact |
|-----------|--------|--------|
| `registrationAllowed` | `true` | Les utilisateurs peuvent s'inscrire eux-mêmes |
| `registrationEmailAsUsername` | `true` | L'adresse email est utilisée comme identifiant de connexion |
| `verifyEmail` | `true` | Un email de vérification est envoyé après l'inscription |
| `loginWithEmailAllowed` | `true` | Connexion possible avec l'email (en plus du username) |
| `duplicateEmailsAllowed` | `false` | Chaque email doit être unique dans le realm |

### Gestion du compte

| Paramètre | Valeur | Impact |
|-----------|--------|--------|
| `resetPasswordAllowed` | `true` | Fonctionnalité "Mot de passe oublié" activée |
| `editUsernameAllowed` | `false` | Le username (email) ne peut pas être modifié après inscription |

### Sécurité

| Paramètre | Valeur | Impact |
|-----------|--------|--------|
| `bruteForceProtected` | `true` | Protection contre les attaques par force brute (verrouillage temporaire après N tentatives échouées) |

---

## 2. Client OIDC : `keyblog`

### Configuration générale

| Paramètre | Valeur | Description |
|-----------|--------|-------------|
| `clientId` | `keyblog` | Identifiant unique du client |
| `name` | `Keyblog` | Nom affiché |
| `enabled` | `true` | Client actif |
| `protocol` | `openid-connect` | Protocole d'authentification |

### Type de client

| Paramètre | Valeur | Signification |
|-----------|--------|---------------|
| `publicClient` | `false` | Client **confidentiel** — possède un secret |
| `clientAuthenticatorType` | `client-secret` | Authentification par secret partagé |

> **Client confidentiel** : Le client doit fournir un `client_secret` lors de l'échange du code d'autorisation contre des tokens. Cela est adapté aux applications backend (serveur) qui peuvent stocker le secret de manière sécurisée.

### Flows autorisés

| Flow | Activé | Description |
|------|--------|-------------|
| `standardFlowEnabled` | `true` | **Authorization Code Flow** — Le flow recommandé pour les applications web |
| `directAccessGrantsEnabled` | `false` | **Resource Owner Password Credentials** — Désactivé (non recommandé) |
| `serviceAccountsEnabled` | `false` | **Client Credentials** — Pas de service account |

### Redirect URIs

Les URIs vers lesquelles Keycloak peut rediriger après authentification.

**DEV :**
```
http://localhost:8000/auth/callback
http://localhost:8000/*
```

**PROD :**
```
https://your-domain-name.com/auth/callback
https://your-domain-name.com/*
```

> **Sécurité** : En production, les redirect URIs utilisent HTTPS et un domaine spécifique. L'utilisation de wildcards (`/*`) devrait être restreinte au maximum en production.

### Web Origins (CORS)

Les origines autorisées pour les requêtes cross-origin.

| Environnement | Origin |
|---------------|--------|
| DEV | `http://localhost:8000` |
| PROD | `https://your-domain-name.com` |

### Default Client Scopes

Les scopes automatiquement inclus dans chaque requête d'authentification :

```
openid, profile, email, roles, groups
```

---

## 3. Client Scopes

Les client scopes définissent quelles informations sont incluses dans les tokens JWT émis par Keycloak.

### Scope : `openid`

| Propriété | Valeur |
|-----------|--------|
| **Protocol** | `openid-connect` |
| **Mappers** | Aucun (scope de base OIDC obligatoire) |
| **Rôle** | Active le flow OpenID Connect. Obligatoire pour obtenir un ID token. |

### Scope : `profile`

| Propriété | Valeur |
|-----------|--------|
| **Protocol** | `openid-connect` |
| **Include in token scope** | `true` |
| **Mappers** | `username`, `full name` |

**Protocol Mappers :**

#### Mapper : `username`

| Config | Valeur |
|--------|--------|
| **Type** | `oidc-usermodel-attribute-mapper` |
| **User attribute** | `username` |
| **Claim name** | `preferred_username` |
| **JSON type** | `String` |
| **ID token** | `true` |
| **Access token** | `true` |
| **Userinfo** | `true` |

#### Mapper : `full name`

| Config | Valeur |
|--------|--------|
| **Type** | `oidc-full-name-mapper` |
| **Claim name** | `name` (firstName + lastName) |
| **ID token** | `true` |
| **Access token** | `true` |
| **Userinfo** | `true` |

### Scope : `email`

| Propriété | Valeur |
|-----------|--------|
| **Protocol** | `openid-connect` |
| **Include in token scope** | `true` |
| **Mappers** | `email` |

#### Mapper : `email`

| Config | Valeur |
|--------|--------|
| **Type** | `oidc-usermodel-property-mapper` |
| **User attribute** | `email` |
| **Claim name** | `email` |
| **JSON type** | `String` |
| **ID token** | `true` |
| **Access token** | `true` |
| **Userinfo** | `true` |

### Scope : `web-origins`

| Propriété | Valeur |
|-----------|--------|
| **Protocol** | `openid-connect` |
| **Mappers** | Aucun (géré automatiquement par Keycloak) |
| **Rôle** | Inclut les origines web autorisées dans le token pour le support CORS |

### Scope : `roles`

| Propriété | Valeur |
|-----------|--------|
| **Protocol** | `openid-connect` |
| **Include in token scope** | `true` |
| **Display on consent screen** | `false` |
| **Mappers** | `realm roles` |

#### Mapper : `realm roles`

| Config | Valeur |
|--------|--------|
| **Type** | `oidc-usermodel-realm-role-mapper` |
| **Multivalued** | `true` |
| **Claim name** | `realm_access.roles` |
| **JSON type** | `String` |
| **Access token** | `true` |
| **ID token** | `true` |
| **Userinfo** | `false` |

### Scope : `groups`

| Propriété | Valeur |
|-----------|--------|
| **Protocol** | `openid-connect` |
| **Mappers** | `group membership` |

#### Mapper : `group membership`

| Config | Valeur |
|--------|--------|
| **Type** | `oidc-group-membership-mapper` |
| **Full path** | `false` (nom du groupe seulement, pas le chemin complet) |
| **Claim name** | `groups` |
| **ID token** | `true` |
| **Access token** | `true` |
| **Userinfo** | `true` |

---

## 4. Rôles du Realm

### Définition des rôles

| Rôle | Description | Usage |
|------|-------------|-------|
| `admin` | Administrateur de l'application | Accès complet à l'application Keyblog |
| `member` | Membre standard | Accès de base à l'application Keyblog |

### Rôle par défaut

```json
{
  "defaultRole": {
    "name": "default-roles-my-realm",
    "composite": true,
    "composites": {
      "realm": ["member"]
    }
  }
}
```

**Comportement** : Tout nouvel utilisateur inscrit dans le realm reçoit automatiquement le rôle `member` via le rôle composite `default-roles-my-realm`.

### Hiérarchie des rôles

```
default-roles-my-realm (composite, assigné automatiquement)
└── member (rôle de base)

admin (rôle élevé, assigné manuellement via groupe)
```

---

## 5. Groupes

### Hiérarchie

```
keyblog/                          Groupe parent (application)
├── admins                        Sous-groupe administrateurs
│   └── realmRoles: ["admin"]     Rôle admin assigné automatiquement
└── members                       Sous-groupe membres
    └── realmRoles: ["member"]    Rôle member assigné automatiquement
```

### Fonctionnement

L'assignation d'un utilisateur à un groupe lui confère **automatiquement** les rôles associés à ce groupe :

| Groupe | Rôle(s) hérité(s) |
|--------|-------------------|
| `/keyblog/admins` | `admin` |
| `/keyblog/members` | `member` |

> **RBAC** : Cette approche permet une gestion Role-Based Access Control propre. On gère les **groupes** (qui sont des collections d'utilisateurs) plutôt que d'assigner des rôles individuellement.

---

## 6. Utilisateurs (DEV uniquement)

Le realm DEV inclut deux utilisateurs de test pré-configurés. Le realm PROD **n'en contient aucun**.

### Utilisateur : Admin

| Propriété | Valeur |
|-----------|--------|
| **Username** | `admin@keyblog.com` |
| **Email** | `admin@keyblog.com` |
| **Prénom** | `Admin` |
| **Nom** | `User` |
| **Mot de passe** | `admin123` (non temporaire) |
| **Groupe** | `/keyblog/admins` |
| **Rôle effectif** | `admin` (via groupe) |
| **Enabled** | `true` |

### Utilisateur : Member

| Propriété | Valeur |
|-----------|--------|
| **Username** | `member@keyblog.com` |
| **Email** | `member@keyblog.com` |
| **Prénom** | `Member` |
| **Nom** | `User` |
| **Mot de passe** | `member123` (non temporaire) |
| **Groupe** | `/keyblog/members` |
| **Rôle effectif** | `member` (via groupe) |
| **Enabled** | `true` |

> **Sécurité** : Ces utilisateurs avec des mots de passe en clair n'existent que dans `dev-realm.json`. Le fichier `prod-realm.json` ne contient **aucun bloc `users`**.

---

## 7. Exemple de token JWT

Voici un exemple de token JWT décodé pour l'utilisateur `admin@keyblog.com` avec tous les scopes actifs :

```json
{
  "exp": 1700000000,
  "iat": 1699999700,
  "auth_time": 1699999700,
  "jti": "abc123-def456",
  "iss": "http://localhost:8083/realms/my-realm",
  "aud": "keyblog",
  "sub": "user-uuid-here",
  "typ": "Bearer",
  "azp": "keyblog",
  "session_state": "session-uuid",
  "scope": "openid profile email roles groups",

  "preferred_username": "admin@keyblog.com",
  "name": "Admin User",
  "email": "admin@keyblog.com",

  "realm_access": {
    "roles": ["admin", "member", "default-roles-my-realm"]
  },

  "groups": ["admins"]
}
```

### Claims par scope

| Scope | Claims ajoutés |
|-------|----------------|
| `openid` | `sub`, `iss`, `aud`, `exp`, `iat` |
| `profile` | `preferred_username`, `name` |
| `email` | `email` |
| `roles` | `realm_access.roles` |
| `groups` | `groups` |

---

## 8. Endpoints OIDC

Les endpoints OIDC du realm sont accessibles via la discovery URL :

```
GET /realms/my-realm/.well-known/openid-configuration
```

### Principaux endpoints

| Endpoint | URL | Usage |
|----------|-----|-------|
| **Authorization** | `/realms/my-realm/protocol/openid-connect/auth` | Initier le flow d'authentification |
| **Token** | `/realms/my-realm/protocol/openid-connect/token` | Échanger un code contre des tokens |
| **Userinfo** | `/realms/my-realm/protocol/openid-connect/userinfo` | Obtenir les infos utilisateur |
| **Logout** | `/realms/my-realm/protocol/openid-connect/logout` | Déconnexion |
| **JWKS** | `/realms/my-realm/protocol/openid-connect/certs` | Clés publiques pour vérifier les tokens |
| **Introspection** | `/realms/my-realm/protocol/openid-connect/token/introspect` | Valider un token côté serveur |

---

[← Infrastructure](./infrastructure.md) | [Retour à l'index](./index.md) | [Sécurité →](./security.md)
