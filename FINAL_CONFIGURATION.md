# Guide de Configuration Finale : Mattermost Enterprise + Keycloak
## Lab: thesufficiencylab.org

Ce document décrit la configuration optimale pour permettre une collaboration internationale fluide, où les **animateurs de canaux** sont autonomes pour inviter des membres, tout en utilisant **Keycloak** comme source centrale d'identité.

---

## Phase 0 : Pré-requis et Sécurité (Vital)

### 1. Comptes de Secours
*   **Action :** Créez au moins 2 comptes "System Admin" dans Mattermost avec une connexion **Email/Mot de passe** classique (pas de SSO).
*   **Pourquoi :** Si Keycloak est indisponible ou mal configuré, ces comptes restent accessibles.

### 2. Licence Enterprise
*   **Action :** Importez votre licence 1000 sièges dans la Console d'Administration Mattermost.

---

## Phase 1 : Configuration Keycloak (L'Identité)

L'objectif est que Keycloak vérifie l'identité via email avant de laisser entrer l'utilisateur.

### 1. Configuration SMTP (OVH)
*   **Lieu :** Realm Settings > Email.
*   **Host :** `ssl0.ovh.net` | **Port :** `465` (SSL).
*   **Authentification :** Activez et renseignez vos identifiants.
*   **Test :** Utilisez "Test connection" pour valider l'envoi.

### 2. Auto-inscription (User Registration)
*   **Lieu :** Realm Settings > Login.
*   **User registration :** ✅ ON.
*   **Verify email :** ✅ ON (Crucial pour la sécurité).

### 3. Client OpenID Connect (OIDC)
*   **Client ID :** `mattermost`
*   **Root URL :** `https://community.thesufficiencylab.org`
*   **Valid Redirect URIs :**
    *   `https://community.thesufficiencylab.org/login/openid/complete`
    *   `https://community.thesufficiencylab.org/signup/openid/complete`
*   **Client Authentication :** ✅ ON (pour obtenir un Client Secret).

---

## Phase 2 : Configuration Mattermost (L'Espace de Travail)

### 1. Liaison OIDC
*   **Lieu :** Console d'administration > Authentification > OpenID Connect.
*   **Discovery Endpoint :** `https://auth.thesufficiencylab.org/realms/wsl-prod/.well-known/openid-configuration`
*   **Client ID :** `mattermost`
*   **Client Secret :** (Copié depuis Keycloak).
*   **Email login :** Gardez à ✅ ON (pour vos comptes de secours).

### 2. Politique d'Invitation (Délégation)
C'est ici que l'on répond au besoin du WSL de déléguer aux animateurs.
*   **Lieu :** Gestion des utilisateurs > scheme.
*   **Autoriser les membres à inviter :** ❌ OFF (on ne veut pas que tout le monde invite).
*   **Autoriser les administrateurs d'équipe à inviter :** ✅ ON.
*   **Autoriser les invités à inviter :** ❌ OFF.

---

## Phase 3 : Flux Opérationnel (Usage Quotidien)

### un admin invite un utilisateur 


### Pour l'Animateur (Personne de confiance)
1. L'animateur est nommé **"Administrateur d'Équipe"** (Team Admin) dans Mattermost.
2. Il utilise le bouton **"Inviter des membres"** dans Mattermost.
3. Il saisit l'email du partenaire international.

### Pour le Partenaire Invité
1. Il reçoit l'email d'invitation Mattermost.
2. Il clique sur le lien et choisit **"Connexion avec Keycloak"**.
3. N'ayant pas de compte, il clique sur **"Register"** sur la mire Keycloak.
4. Il valide son email (via le lien reçu par OVH).
5. Il est automatiquement redirigé et ajouté à l'équipe de l'animateur.

---

## Résumé de la Gouvernance
| Rôle | Outil | Responsabilité |
| :--- | :--- | :--- |
| **Admin Système** | Keycloak / Clever Cloud | Maintenance technique, SMTP, Sécurité. |
| **Animateur** | Mattermost | Invitations, modération des canaux, accueil des membres. |
| **Partenaire** | Mattermost | Collaboration, gestion de son propre profil via Keycloak. |
