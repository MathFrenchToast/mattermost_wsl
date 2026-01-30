Pour mettre en place cette infrastructure de coopération internationale avec une licence **Mattermost Enterprise** et **Keycloak**, voici la procédure complète. Cette configuration privilégie l'autonomie des modérateurs externes tout en garantissant un cloisonnement strict des projets.
Pour rappel, ce sont des animateurs des différents canaux qui vont pouvoir inviter de nouveaux utilisateurs.
---

## 1. Configuration de Keycloak (Le socle d'identité)

L'objectif est de permettre l'auto-inscription tout en assurant la validité des comptes.

### Actions dans la Console Clever Cloud

lien sur le [paramétrage technique](https://docs.google.com/document/d/1hOHygrTgmDZBXfN3tZrYyOVjXI4BbmZfa7TnuRAQGv4/edit?usp=sharing) à réaliser en premier.  
Activer la licence Enterprise sur MM

### Actions dans la Console Keycloak


1. **Activer l'auto-inscription** :
* Allez dans **Realm Settings** > **Login**.
* Activez **User registration**.
* Activez **Verify email** (Indispensable pour la coopération internationale).


2. **Configurer le SMTP (OVH)** :
* Allez dans **Realm Settings** > **Email**.
* Renseignez l'hôte `ssl0.ovh.net`, port `465`, et vos identifiants. Cela permet à Keycloak d'envoyer les e-mails de vérification.


3. **Créer les Groupes de Projets** :
* Allez dans **Groups** > **Create group**.
* Créez un groupe pour chaque projet (ex: `Project_A`, `Project_B`).


4. **Mapper les Groupes dans le Client** :
* Allez dans **Clients** > `mattermost` > **Client scopes**.
* Cliquez sur le scope `mattermost-dedicated` (ou créez-en un).
* Ajoutez un **Mapper** de type **Group Membership** avec le nom `groups`. Cela permettra à Mattermost de "voir" l'appartenance aux groupes.



---

## 2. Configuration de Mattermost (L'espace de travail)

Ici, nous allons lier les groupes Keycloak aux canaux et configurer les accès "Invités".

### Actions dans la Console d'administration Mattermost

1. **Activer les Comptes Invités (Guests)** :
* Allez dans **Authentification** > **Accès utilisateur invité**.
* Passez **Activer l'accès utilisateur invité** à **Vrai**.
* Indiquez les domaines d'e-mail autorisés si nécessaire, ou laissez vide pour une coopération ouverte.


2. **Lier les Groupes Keycloak** :
* Allez dans **Groupes** (Menu Enterprise). Vous devriez y voir les groupes importés de Keycloak.
* Cliquez sur un groupe (ex: `Project_A`) et liez-le à une **Équipe** et à un **Canal Privé**.
* Configurez le canal pour qu'il soit **"Synchronisé avec le groupe"**. Désormais, toute personne dans le groupe Keycloak est automatiquement ajoutée au canal privé.


3. **Déléguer la Modération (Schémas de permissions)** :
* Allez dans **Utilisateurs et équipes** > **Schémas de permissions**.
* Créez un nouveau schéma pour les "Coordinateurs Internationaux".
* Donnez-leur le droit de **Gérer les membres des canaux privés** et d'**Inviter des membres dans l'équipe**.



---

## 3. Le Flux de Travail Opérationnel (Step-by-Step)

Voici comment se déroule concrètement l'arrivée d'un nouveau partenaire externe :

### Étape A : L'invitation par le Modérateur

Le responsable du projet (déjà membre de Mattermost) génère un **lien d'invitation d'équipe** ou envoie une invitation par e-mail depuis Mattermost à son partenaire international.

### Étape B : L'inscription du Partenaire

1. Le partenaire clique sur le lien et arrive sur la page de connexion.
2. Il clique sur **"Connexion via Keycloak"**.
3. Sur la mire Keycloak, il clique sur **"Register"** (Inscription).
4. Il remplit son profil et valide son e-mail via le message reçu d'OVH.

### Étape C : L'accès sécurisé

1. Une fois inscrit, le partenaire est redirigé vers Mattermost.
2. **S'il est déjà dans un groupe Keycloak** : Il voit immédiatement son canal projet.
3. **S'il n'est pas dans un groupe** : Il arrive sur le canal "General". Le modérateur du projet l'ajoute alors manuellement à son canal privé (ou l'administrateur Keycloak l'ajoute au groupe correspondant).

---

### Résumé technique pour votre isolation

* **Utilisateurs Externes** : Identifiés comme `Guests` (ne peuvent pas voir les autres membres en dehors de leurs canaux).
* **Canaux** : Majoritairement **Privés** et synchronisés avec des **Groupes Keycloak**.
* **Gouvernance** : Vous gérez Keycloak (le coffre-fort), les coordinateurs gèrent leurs canaux (l'animation).

**Souhaitez-vous que je vous aide à rédiger le guide utilisateur simplifié (en anglais ou français) à destination de vos futurs partenaires internationaux pour faciliter leur première connexion ?**