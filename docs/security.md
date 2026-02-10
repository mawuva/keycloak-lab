# Sécurité

> Bonnes pratiques de sécurité appliquées au projet Keycloak SSO : gestion des secrets, hardening production, protection des endpoints et recommandations.

[← Configuration Realm](./realm-configuration.md) | [Retour à l'index](./index.md) | [Déploiement →](./deployment.md)

---

## Vue d'ensemble

La sécurité du projet repose sur plusieurs couches complémentaires :

```
┌─────────────────────────────────────────────────────┐
│                  Couches de sécurité                 │
│                                                     │
│  1. Gestion des secrets (.env, gitignore)           │
│  2. Isolation réseau (Docker bridge)                │
│  3. Image immuable (PROD)                           │
│  4. Configuration Keycloak (hostname, proxy, TLS)   │
│  5. Realm (brute force, email verification)         │
│  6. Client OIDC (confidentiel, scopes restreints)   │
│  7. Séparation DEV / PROD (realms distincts)        │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

## 1. Gestion des secrets

### Principe

Les secrets ne sont **jamais** versionnés dans Git. Ils sont gérés via des fichiers `.env` qui sont exclus par `.gitignore`.

### Fichiers concernés

| Fichier | Rôle | Versionné |
|---------|------|-----------|
| `env.example` | Template avec des valeurs placeholder | **Oui** |
| `.env.dev` | Variables d'environnement DEV | **Non** (gitignored) |
| `.env.prod` | Variables d'environnement PROD | **Non** (gitignored) |

### Règles `.gitignore`

```gitignore
.env
.env.*
!.env.example
```

- Tous les fichiers `.env.*` sont ignorés
- Seul `env.example` (sans le point) est versionné comme template

### Secrets sensibles

| Secret | DEV | PROD |
|--------|-----|------|
| `KEYCLOAK_ADMIN_PASSWORD` | `admin` (défaut) | Mot de passe fort obligatoire |
| `KC_DB_PASSWORD` | `root` (défaut) | Mot de passe fort obligatoire |
| `KC_DB_USERNAME` | `postgres` (défaut) | Utilisateur dédié obligatoire |
| Client secret (Keycloak) | Généré automatiquement | Généré automatiquement, stocké côté app |

### Recommandations

- **Ne jamais** commiter de fichier `.env` avec des secrets réels
- Utiliser un gestionnaire de secrets en production (Vault, AWS Secrets Manager, etc.)
- Rotation régulière des mots de passe et secrets
- Mots de passe PROD : minimum 16 caractères, alphanumériques + spéciaux

---

## 2. Isolation réseau Docker

### Réseau bridge dédié

```yaml
networks:
  keycloak-sso-network:
    driver: bridge
```

**Avantages :**
- Les conteneurs du projet sont isolés des autres conteneurs sur l'hôte
- La communication inter-conteneurs se fait par nom DNS interne
- Seul le port `8083` est exposé sur l'hôte

### Recommandations PROD

- Ne pas exposer le port Keycloak directement sur Internet
- Utiliser un reverse proxy (Nginx, Traefik) comme point d'entrée unique
- Restreindre l'accès à la console d'administration via firewall ou VPN

---

## 3. Image Docker immuable (PROD)

### Principe

En production, le thème Keycloakify est **embarqué dans l'image Docker**, pas monté via un volume.

| Aspect | DEV | PROD |
|--------|-----|------|
| Thème | Volume (mutable) | Embarqué dans l'image (immuable) |
| Realm | Volume (mutable) | Volume read-only (`:ro`) |
| Code source | Accessible via volumes | Absent de l'image |

### Avantages sécurité

- **Immuabilité** : L'image ne peut pas être modifiée après le build
- **Auditabilité** : L'image peut être inspectée et scannée avant déploiement
- **Reproductibilité** : La même image produit le même résultat partout
- **Pas de code source** : Le `.dockerignore` exclut `src/`, `node_modules/`, etc.

### `.dockerignore` — Exclusions de sécurité

```
.env
.env.*              # Secrets exclus du build context
src/                # Code source Keycloakify exclu
node_modules/       # Dépendances exclues
```

---

## 4. Configuration Keycloak (PROD)

### Hostname strict

```yaml
KC_HOSTNAME: ${KEYCLOAK_HOSTNAME}
KC_HOSTNAME_STRICT: true
KC_HOSTNAME_STRICT_HTTPS: true
```

| Paramètre | Valeur | Impact |
|-----------|--------|--------|
| `KC_HOSTNAME` | `auth.example.com` | Keycloak n'accepte que les requêtes pour ce hostname |
| `KC_HOSTNAME_STRICT` | `true` | Rejette les requêtes avec un hostname différent |
| `KC_HOSTNAME_STRICT_HTTPS` | `true` | Force l'utilisation de HTTPS |

> **Protection** : Empêche les attaques par manipulation de l'en-tête `Host` et force l'utilisation de HTTPS.

### Configuration proxy

```yaml
KC_PROXY: edge
KC_PROXY_HEADERS: xforwarded
```

| Paramètre | Valeur | Impact |
|-----------|--------|--------|
| `KC_PROXY` | `edge` | Keycloak sait qu'il est derrière un reverse proxy qui termine le TLS |
| `KC_PROXY_HEADERS` | `xforwarded` | Keycloak lit les headers `X-Forwarded-*` pour connaître l'IP et le protocole réels |

### Mode de démarrage

| Mode | Commande | Sécurité |
|------|----------|----------|
| **DEV** | `start-dev` | Pas de cache, pas d'optimisation, fonctionnalités de debug activées |
| **PROD** | `start` | Cache activé, optimisé, fonctionnalités de debug désactivées |

> **Important** : Ne jamais utiliser `start-dev` en production. Ce mode désactive plusieurs protections de sécurité.

---

## 5. Sécurité du Realm

### Protection brute force

```json
{
  "bruteForceProtected": true
}
```

Keycloak verrouille temporairement un compte après un nombre configurable de tentatives de connexion échouées. Cela protège contre les attaques par force brute et le credential stuffing.

### Vérification email

```json
{
  "verifyEmail": true,
  "registrationEmailAsUsername": true,
  "duplicateEmailsAllowed": false
}
```

- Les utilisateurs doivent vérifier leur email après inscription
- L'email sert d'identifiant unique (pas de doublons)
- Empêche la création de comptes avec des emails fictifs

### Gestion des mots de passe

```json
{
  "resetPasswordAllowed": true,
  "editUsernameAllowed": false
}
```

- La réinitialisation de mot de passe est disponible
- Le username (email) ne peut pas être modifié (stabilité de l'identité)

---

## 6. Sécurité du Client OIDC

### Client confidentiel

```json
{
  "publicClient": false,
  "clientAuthenticatorType": "client-secret"
}
```

Le client `keyblog` est **confidentiel** : il possède un secret qui doit être présenté lors de l'échange du code d'autorisation. Cela empêche un attaquant qui intercepterait le code d'autorisation de l'échanger contre des tokens.

### Flows restreints

```json
{
  "standardFlowEnabled": true,
  "directAccessGrantsEnabled": false,
  "serviceAccountsEnabled": false
}
```

| Flow | Statut | Raison |
|------|--------|--------|
| Authorization Code | **Activé** | Flow le plus sécurisé pour les applications web |
| Resource Owner Password | **Désactivé** | Expose les credentials directement, non recommandé |
| Client Credentials | **Désactivé** | Pas de besoin de service account |

### Redirect URIs

Les redirect URIs sont restreintes aux domaines connus :

- **DEV** : `http://localhost:8000` uniquement
- **PROD** : `https://your-domain-name.com` uniquement

> **Recommandation** : En production, éviter les wildcards (`/*`) et spécifier les URIs exactes pour prévenir les attaques par redirection ouverte.

---

## 7. Séparation DEV / PROD

### Realms distincts

| Aspect | `dev-realm.json` | `prod-realm.json` |
|--------|-------------------|---------------------|
| **Utilisateurs de test** | Oui (2 users avec mots de passe en clair) | **Non** |
| **Redirect URIs** | `http://localhost:*` | `https://your-domain.com/*` |
| **Web Origins** | `http://localhost:8000` | `https://your-domain-name.com` |

### Pourquoi deux fichiers realm ?

1. **Sécurité** : Pas de credentials de test en production
2. **URLs** : Les redirect URIs et origins sont spécifiques à l'environnement
3. **Isolation** : Modification du realm DEV sans risque pour la PROD

---

## 8. Checklist de sécurité PROD

### Image & Déploiement

- [ ] Image Keycloak versionnée (pas `latest`)
- [ ] Thème Keycloakify embarqué dans l'image (pas de volume)
- [ ] `kc.sh build` exécuté dans le Dockerfile
- [ ] `.dockerignore` exclut les secrets et le code source

### Configuration Keycloak

- [ ] Mode `start` (pas `start-dev`)
- [ ] `KC_HOSTNAME_STRICT=true`
- [ ] `KC_HOSTNAME_STRICT_HTTPS=true`
- [ ] `KC_PROXY=edge` (si derrière un reverse proxy)
- [ ] `KC_PROXY_HEADERS=xforwarded`

### Secrets

- [ ] Fichiers `.env` non versionnés (`.gitignore`)
- [ ] Mots de passe forts (≥16 caractères)
- [ ] Compte admin différent des valeurs par défaut
- [ ] Credentials DB dédiés (pas `postgres`/`root`)

### Réseau

- [ ] Reverse proxy avec terminaison TLS
- [ ] Console admin restreinte (VPN / firewall)
- [ ] Port Keycloak non exposé directement sur Internet
- [ ] HTTPS forcé de bout en bout

### Realm

- [ ] Pas d'utilisateurs de test en production
- [ ] Brute force protection activée
- [ ] Vérification email activée
- [ ] Redirect URIs restreintes (pas de wildcard large)

### Base de données

- [ ] PostgreSQL externe (pas embarqué)
- [ ] Credentials via variables d'environnement
- [ ] Sauvegardes automatiques
- [ ] Connexion chiffrée (SSL) si possible

### Observabilité

- [ ] Health checks activés (`/health/ready`)
- [ ] Logs centralisés
- [ ] Alertes sur les événements de sécurité (login failures, etc.)

---

## 9. Menaces et mitigations

| Menace | Mitigation | Statut |
|--------|------------|--------|
| **Brute force** | `bruteForceProtected: true` | ✅ Implémenté |
| **Credential stuffing** | Vérification email + brute force protection | ✅ Implémenté |
| **Open redirect** | Redirect URIs restreintes | ✅ Implémenté |
| **Token theft** | Client confidentiel + HTTPS | ✅ Implémenté |
| **Host header injection** | `KC_HOSTNAME_STRICT: true` | ✅ Implémenté (PROD) |
| **Man-in-the-middle** | HTTPS via reverse proxy | ⚠️ À configurer (reverse proxy) |
| **Secret exposure** | `.gitignore` + `.dockerignore` | ✅ Implémenté |
| **Unauthorized admin access** | Firewall / VPN sur console admin | ⚠️ À configurer (infra) |
| **SQL injection** | Keycloak utilise des requêtes paramétrées | ✅ Natif Keycloak |
| **XSS** | Keycloak CSP headers + thème sécurisé | ✅ Natif Keycloak |

---

[← Configuration Realm](./realm-configuration.md) | [Retour à l'index](./index.md) | [Déploiement →](./deployment.md)
