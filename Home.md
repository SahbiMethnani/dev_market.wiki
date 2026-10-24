# DevMarket — Wiki complète du projet

*Marketplace où les développeurs vendent leurs projets et négocient avec les clients — FastAPI · Angular · MySQL*

## 1. Présentation

**DevMarket** est une application web de type *marketplace* dédiée aux projets informatiques. Elle met en relation deux types d'utilisateurs :

- les **développeurs**, qui publient des projets qu'ils souhaitent vendre (application, site web, script, template, etc.) ;
- les **clients**, qui parcourent le catalogue, trouvent un projet qui leur convient et **négocient directement avec le développeur** grâce à une messagerie intégrée.

L'application est composée de trois blocs :

| Bloc | Technologie | Rôle |
| --- | --- | --- |
| Backend | FastAPI (Python) | API REST, règles métier, sécurité, stockage des captures |
| Frontend | Angular 17+ (composants standalone) | Interface utilisateur, navigation, formulaires, messagerie |
| Base de données | MySQL | Stockage des utilisateurs, projets, conversations et messages |

## 2. À quoi sert le projet

### 2.1 Le problème résolu

Un développeur qui a terminé un projet (ou qui en a réalisé plusieurs) n'a pas toujours un endroit simple pour le montrer, fixer un prix et discuter avec un acheteur potentiel. De l'autre côté, un client qui cherche une solution toute faite doit souvent passer par des réseaux sociaux, des emails ou des plateformes généralistes peu adaptées.

DevMarket centralise tout au même endroit :

1. **Vitrine** : chaque projet a une fiche avec son nom, son prix, sa description, une URL de démonstration et une capture d'écran.
2. **Contact** : le client écrit au développeur depuis la fiche du projet, sans quitter l'application.
3. **Négociation** : le prix et les conditions se discutent par messages, comme sur une place de marché.

### 2.2 Public visé

- Développeurs freelances, étudiants-ingénieurs, petites sociétés de services qui souhaitent valoriser leurs réalisations.
- Clients particuliers ou entreprises qui cherchent un projet clé en main ou un point de départ à adapter.

### 2.3 Ce que l'application ne fait pas (périmètre actuel)

L'application gère la **mise en relation et la négociation**. Elle ne gère pas encore le paiement, la livraison du code, ni la validation d'un accord. La transaction finale se conclut en dehors de l'application (voir la section « Évolutions possibles »).

## 3. Les rôles

Au moment de l'inscription, l'utilisateur choisit un rôle. Ce rôle est enregistré dans la base et contrôlé **côté serveur** à chaque requête sensible.

| Action | Visiteur | Client | Développeur |
| --- | --- | --- | --- |
| Voir la liste des projets | Oui | Oui | Oui |
| Rechercher un projet | Oui | Oui | Oui |
| Voir la fiche d'un projet | Oui | Oui | Oui |
| S'inscrire / se connecter | Oui | — | — |
| Publier un projet | Non | Non | Oui |
| Modifier / supprimer **ses** projets | Non | Non | Oui (uniquement les siens) |
| Contacter un développeur (ouvrir une conversation) | Non | Oui | Non |
| Lire et envoyer des messages | Non | Oui (ses conversations) | Oui (ses conversations) |

Un développeur ne peut pas ouvrir une conversation avec un autre développeur : seul un client peut lancer la négociation. En revanche, le développeur répond dans les conversations ouvertes par les clients sur ses projets.

## 4. Fonctionnalités en détail

### 4.1 Authentification

- **Inscription** : nom d'utilisateur (3 à 50 caractères), email valide, mot de passe (6 à 72 caractères) et rôle (`developer` ou `client`). Le nom d'utilisateur et l'email doivent être uniques.
- **Connexion** : email + mot de passe. Le serveur renvoie un **jeton JWT** et les informations de l'utilisateur.
- **Session** : le jeton est conservé dans le navigateur et ajouté automatiquement à chaque appel à l'API. Il expire après 24 heures par défaut (réglable).
- **Déconnexion automatique** : si le serveur répond « non authentifié » alors qu'un jeton est présent (jeton expiré ou invalide), l'utilisateur est déconnecté et renvoyé vers la page de connexion.
- **Mots de passe** : jamais stockés en clair, hachés avec bcrypt.

### 4.2 Catalogue de projets

La page d'accueil affiche tous les projets sous forme de cartes (capture, titre, prix, nom du développeur), du plus récent au plus ancien.

- **Recherche** : une barre de recherche filtre les projets dont le **titre ou la description** contient le texte saisi.
- **Fiche détaillée** : grande capture, titre, prix, développeur, date de publication, description complète, lien externe vers le projet en ligne (s'il existe).

### 4.3 Publication d'un projet (développeur)

Le formulaire de création contient :

| Champ | Obligatoire | Règle de validation |
| --- | --- | --- |
| Nom du projet | Oui | 3 à 150 caractères |
| Prix | Oui | Supérieur à 0, maximum 10 000 000, deux décimales |
| Description | Oui | 10 caractères minimum |
| URL du projet | Non | Doit commencer par `http://` ou `https://` (500 caractères max) |
| Capture d'écran | Non | PNG, JPEG ou WEBP, 5 Mo maximum |

Points importants sur la capture d'écran :

- le type de fichier est vérifié **deux fois** : par le type MIME déclaré et par la signature réelle du fichier (les premiers octets), pour éviter qu'un fichier déguisé soit accepté ;
- le fichier est renommé avec un identifiant aléatoire avant d'être enregistré dans le dossier `uploads/` ;
- un aperçu de l'image s'affiche avant l'envoi.

### 4.4 Gestion de ses projets (développeur)

- **Mes projets** : liste personnelle avec les actions Voir, Modifier, Supprimer.
- **Modification** : tous les champs sont modifiables ; on peut remplacer la capture ou la supprimer.
- **Suppression** : après confirmation. La capture est effacée du disque, et les conversations liées au projet sont supprimées avec lui.
- **Protection** : un développeur ne peut modifier ou supprimer que ses propres projets ; toute tentative sur le projet d'un autre est refusée par le serveur.

### 4.5 Messagerie et négociation

C'est le cœur de l'application.

1. Le client ouvre la fiche d'un projet et clique sur **« Contacter le développeur / Négocier »**.
2. L'application crée une **conversation** liée à ce projet, entre ce client et le développeur. Si elle existe déjà, elle est simplement rouverte : il n'y a jamais de doublon pour un même couple *projet + client*.
3. Les deux participants échangent des messages (2000 caractères maximum chacun).
4. L'écran de chat se met à jour automatiquement **toutes les 4 secondes**.
5. La liste « Messagerie » affiche pour chaque conversation : l'interlocuteur, le projet, le dernier message, l'heure et un **badge de messages non lus** (actualisée toutes les 8 secondes).

Règles de confidentialité :

- seuls les deux participants d'une conversation peuvent la consulter ou y écrire ;
- un message est marqué comme **lu** dès que son destinataire ouvre la conversation.

## 5. Parcours utilisateurs

### 5.1 Parcours développeur

1. Création du compte avec le rôle « Développeur ».
2. Clic sur **Publier** dans la barre de navigation.
3. Remplissage du formulaire (nom, prix, description, et si besoin URL et capture).
4. Le projet apparaît immédiatement dans le catalogue.
5. Quand un client écrit, un badge apparaît dans **Messagerie** ; le développeur répond et négocie.
6. Il peut à tout moment ajuster le prix ou la description depuis **Mes projets**.

### 5.2 Parcours client

1. Création du compte avec le rôle « Client ».
2. Parcours ou recherche dans le catalogue.
3. Ouverture d'une fiche, consultation de la capture et du lien de démonstration.
4. Clic sur **Contacter le développeur / Négocier**.
5. Discussion dans le chat : questions, demande de remise, conditions de livraison.
6. L'accord final est conclu avec le développeur (hors application pour l'instant).

## 6. Architecture technique

### 6.1 Vue d'ensemble

```
┌────────────────────┐   HTTP / JSON    ┌────────────────────┐   SQL    ┌──────────┐
│  Angular (4200)    │ ───────────────► │  FastAPI (8000)    │ ───────► │  MySQL   │
│  pages + services  │ ◄─────────────── │  routers + modèles │ ◄─────── │ devmarket│
└────────────────────┘   JWT (Bearer)   └─────────┬──────────┘          └──────────┘
                                                   │
                                                   ▼
                                           dossier uploads/
                                        (captures d'écran servies
                                          sous l'URL /uploads/...)
```

### 6.2 Technologies et bibliothèques

| Couche | Éléments utilisés |
| --- | --- |
| API | FastAPI, Uvicorn, Pydantic v2 (validation), python-multipart (envoi de fichiers) |
| Base de données | SQLAlchemy 2, PyMySQL |
| Sécurité | bcrypt (mots de passe), PyJWT (jetons), CORS configurable |
| Frontend | Angular 17+, composants standalone, nouvelle syntaxe de contrôle (`@if`, `@for`), signaux, chargement paresseux des pages (lazy loading) |
| Réseau côté Angular | HttpClient avec un **intercepteur** qui ajoute le jeton à chaque requête |

### 6.3 Structure des dossiers

```
devmarket/
├── README.md
├── backend/
│   ├── requirements.txt
│   ├── .env.example
│   ├── database.sql
│   ├── uploads/                  # captures d'écran envoyées
│   └── app/
│       ├── main.py               # création de l'app, CORS, fichiers statiques
│       ├── database.py           # connexion MySQL et sessions
│       ├── models.py             # tables (SQLAlchemy)
│       ├── schemas.py            # formats d'entrée/sortie (Pydantic)
│       ├── security.py           # hachage et JWT
│       ├── deps.py               # utilisateur courant, contrôle des rôles
│       └── routers/
│           ├── auth.py           # inscription, connexion, profil
│           ├── projects.py       # CRUD des projets + captures
│           └── messages.py       # conversations et messages
└── frontend/
    └── src/
        ├── main.ts, styles.css
        ├── environments/environment.ts   # URL de l'API
        └── app/
            ├── app.component.ts          # barre de navigation
            ├── app.config.ts, app.routes.ts
            ├── core/                     # modèles, services, intercepteur, guards
            └── pages/                    # un composant par écran
```

## 7. Modèle de données

Quatre tables, créées automatiquement au démarrage du backend.

### users

| Colonne | Type | Remarque |
| --- | --- | --- |
| id | entier | clé primaire |
| username | texte (50) | unique |
| email | texte (120) | unique |
| hashed\_password | texte (255) | mot de passe haché |
| role | texte (20) | `developer` ou `client` |
| created\_at | date-heure | automatique |

### projects

| Colonne | Type | Remarque |
| --- | --- | --- |
| id | entier | clé primaire |
| title | texte (150) | obligatoire |
| price | décimal (10,2) | obligatoire |
| description | texte long | obligatoire |
| url | texte (500) | **optionnel** |
| screenshot | texte (255) | **optionnel**, chemin du type `/uploads/xxxx.png` |
| developer\_id | entier | clé étrangère vers users |
| created\_at | date-heure | automatique |

### conversations

| Colonne | Type | Remarque |
| --- | --- | --- |
| id | entier | clé primaire |
| project\_id | entier | clé étrangère vers projects |
| client\_id | entier | clé étrangère vers users |
| developer\_id | entier | clé étrangère vers users |
| created\_at | date-heure | automatique |

Contrainte d'unicité sur (`project_id`, `client_id`) : un client n'a qu'une seule conversation par projet.

### messages

| Colonne | Type | Remarque |
| --- | --- | --- |
| id | entier | clé primaire |
| conversation\_id | entier | clé étrangère vers conversations |
| sender\_id | entier | clé étrangère vers users |
| content | texte long | contenu du message |
| is\_read | booléen | passe à vrai quand le destinataire ouvre la conversation |
| created\_at | date-heure | automatique |

### Relations

```
users (développeur) 1 ──── N projects
projects            1 ──── N conversations
users (client)      1 ──── N conversations
conversations       1 ──── N messages
```

La suppression d'un projet supprime en cascade ses conversations et leurs messages.

## 8. API REST

Toutes les routes sont documentées et testables sur `http://localhost:8000/docs`. Les routes marquées « Jeton » exigent l'en-tête `Authorization: Bearer <jeton>`.

### Authentification

| Méthode | Route | Accès | Description |
| --- | --- | --- | --- |
| POST | `/auth/register` | Public | Crée un compte et renvoie un jeton |
| POST | `/auth/login` | Public | Connecte l'utilisateur et renvoie un jeton |
| GET | `/auth/me` | Jeton | Renvoie le profil de l'utilisateur connecté |

### Projets

| Méthode | Route | Accès | Description |
| --- | --- | --- | --- |
| GET | `/projects?q=` | Public | Liste des projets, filtrable par texte |
| GET | `/projects/mine` | Développeur | Liste de ses propres projets |
| GET | `/projects/{id}` | Public | Détail d'un projet |
| POST | `/projects` | Développeur | Crée un projet (formulaire multipart avec capture optionnelle) |
| PUT | `/projects/{id}` | Développeur propriétaire | Modifie un projet, remplace ou retire la capture |
| DELETE | `/projects/{id}` | Développeur propriétaire | Supprime le projet et sa capture |

### Messagerie

| Méthode | Route | Accès | Description |
| --- | --- | --- | --- |
| POST | `/conversations` | Client | Ouvre ou retrouve la conversation pour un projet |
| GET | `/conversations` | Jeton | Liste de ses conversations avec dernier message et non-lus |
| GET | `/conversations/{id}` | Participant | Détail d'une conversation |
| GET | `/conversations/{id}/messages` | Participant | Liste des messages (et marquage comme lus) |
| POST | `/conversations/{id}/messages` | Participant | Envoie un message |

### Codes d'erreur courants

| Code | Signification |
| --- | --- |
| 400 | Données invalides (URL incorrecte, image non valide, email déjà utilisé) |
| 401 | Non authentifié ou jeton expiré |
| 403 | Rôle insuffisant ou ressource d'un autre utilisateur |
| 404 | Projet ou conversation introuvable |
| 413 | Capture trop lourde |
| 422 | Champ manquant ou hors limites (détail renvoyé par FastAPI) |

## 9. Le frontend Angular

### 9.1 Pages et routes

| Route | Écran | Protection |
| --- | --- | --- |
| `/projects` | Catalogue et recherche | Libre |
| `/projects/:id` | Fiche d'un projet | Libre |
| `/login`, `/register` | Connexion, inscription | Libre |
| `/projects/new` | Formulaire de publication | Connecté + développeur |
| `/projects/:id/edit` | Modification d'un projet | Connecté + développeur |
| `/my-projects` | Mes projets | Connecté + développeur |
| `/messages` | Liste des conversations | Connecté |
| `/messages/:id` | Chat d'une conversation | Connecté |

Les protections (*guards*) côté Angular améliorent l'expérience (redirection), mais **la vraie sécurité est assurée par le backend**, qui revérifie le rôle à chaque requête.

### 9.2 Services et mécanismes clés

- **AuthService** : connexion, inscription, déconnexion, utilisateur courant (signal), stockage du jeton.
- **ProjectService** : appels à l'API des projets, construction de l'URL des images.
- **MessageService** : conversations et messages.
- **authInterceptor** : ajoute le jeton aux requêtes vers l'API et gère l'expiration de session.
- **guards** : `authGuard` (connecté) et `developerGuard` (développeur).
- **Chat** : actualisation par *polling* toutes les 4 secondes, défilement automatique vers le dernier message, bulles alignées à droite pour ses propres messages.

## 10. Sécurité

| Mesure | Détail |
| --- | --- |
| Mots de passe | Hachés avec bcrypt, jamais renvoyés par l'API |
| Authentification | Jeton JWT signé (HS256) avec durée de vie limitée |
| Autorisation | Rôles vérifiés côté serveur ; propriété des projets et appartenance aux conversations vérifiées |
| Validation des entrées | Pydantic et contraintes de formulaire (longueurs, bornes, format d'URL) |
| Fichiers envoyés | Liste blanche de types, limite de taille, contrôle de la signature, nom aléatoire |
| CORS | Origines autorisées définies dans `CORS_ORIGINS` |
| Requêtes SQL | Passent par l'ORM, ce qui évite les injections SQL |

### Points de vigilance

- Le jeton est stocké dans le navigateur (`localStorage`) : un défaut de sécurité XSS pourrait le exposer. Les composants Angular échappent le contenu par défaut, ce qui réduit ce risque.
- Les captures sont **publiques** via `/uploads/...` (normal pour une vitrine).
- Il n'y a pas de limitation du nombre de requêtes (*rate limiting*) ni de vérification d'email.

## 11. Installation et lancement

### Prérequis

- Python 3.10 ou plus
- Node.js et Angular CLI (Angular 17 ou plus)
- MySQL 8 ou compatible

### Étape 1 — Base de données

```sql
CREATE DATABASE IF NOT EXISTS devmarket CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

### Étape 2 — Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows : venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload --port 8000
```

### Étape 3 — Frontend

```bash
ng new frontend --standalone --routing=false --style=css --skip-git
# copier le dossier src fourni par-dessus frontend/src
cd frontend
ng serve
```

L'application est alors disponible sur `http://localhost:4200`.

### Variables de configuration (fichier `.env`)

| Variable | Rôle | Exemple |
| --- | --- | --- |
| DATABASE\_URL | Connexion MySQL | `mysql+pymysql://root:password@localhost:3306/devmarket` |
| SECRET\_KEY | Clé de signature des jetons | une longue chaîne aléatoire |
| ACCESS\_TOKEN\_EXPIRE\_MINUTES | Durée de validité du jeton | `1440` (24 h) |
| CORS\_ORIGINS | Origines autorisées, séparées par des virgules | `http://localhost:4200` |

Côté Angular, l'adresse de l'API se règle dans `src/environments/environment.ts` (`apiUrl`).

### Premier test rapide

1. Créer un compte **Développeur** et publier un projet.
2. Se déconnecter, créer un compte **Client**.
3. Ouvrir le projet, cliquer sur « Contacter le développeur » et envoyer un message.
4. Se reconnecter en développeur : le badge de message non lu apparaît dans **Messagerie**.

## 12. Déploiement

| Élément | Option possible |
| --- | --- |
| Frontend Angular | Netlify ou Vercel (`ng build`, dossier de sortie `dist/`) |
| Backend FastAPI | Render, Railway ou un VPS (commande `uvicorn app.main:app --host 0.0.0.0 --port $PORT`) |
| MySQL | Service géré (PlanetScale, Railway, Aiven) ou MySQL du serveur |
| Captures d'écran | Stockage objet (Cloudinary, S3) si le disque du serveur est éphémère |

En production : changer `SECRET_KEY`, restreindre `CORS_ORIGINS` au domaine du frontend, activer HTTPS et mettre à jour `apiUrl` dans Angular.

## 13. Limites connues

- Pas de paiement ni de statut de transaction (« en négociation », « vendu »).
- Messagerie par *polling* (délai maximal d'environ 4 secondes) et non en temps réel.
- Pas de réinitialisation de mot de passe ni de vérification d'email.
- Pas de pagination du catalogue : adapté à quelques centaines de projets.
- Les tables sont créées automatiquement, sans outil de migration : tout changement de structure en production demande une migration manuelle.
- Un seul fichier image par projet.
- Les prix s'affichent en dollars américains.

## 14. Évolutions possibles

| Évolution | Intérêt |
| --- | --- |
| Statuts d'un projet (disponible, en négociation, vendu) | Clarifier l'état d'une vente |
| Offres de prix structurées dans le chat | Formaliser la négociation |
| WebSockets | Messagerie instantanée |
| Notifications par email | Prévenir d'un nouveau message |
| Paiement en ligne et séquestre | Sécuriser la transaction |
| Catégories, étiquettes et tri par prix | Mieux trouver un projet |
| Pagination et filtres | Supporter un grand catalogue |
| Galerie de plusieurs images | Mieux présenter un projet |
| Avis et notes sur les développeurs | Créer la confiance |
| Migrations avec Alembic | Faire évoluer la base proprement |
| Réinitialisation du mot de passe, vérification d'email | Sécuriser les comptes |
| Sélecteur de devise (TND, EUR, USD) | Adapter au marché local |

## 15. Dépannage

| Symptôme | Cause probable | Solution |
| --- | --- | --- |
| Le backend ne démarre pas, erreur de connexion MySQL | Mauvais `DATABASE_URL` ou base inexistante | Vérifier l'identifiant, le mot de passe, le port et créer la base `devmarket` |
| Erreur CORS dans le navigateur | L'origine du frontend n'est pas autorisée | Ajouter l'adresse du frontend dans `CORS_ORIGINS` puis redémarrer |
| « Serveur injoignable » dans l'interface | Backend arrêté ou mauvaise `apiUrl` | Lancer `uvicorn` et vérifier `environment.ts` |
| La capture est refusée | Format non pris en charge ou fichier trop lourd | Utiliser PNG, JPEG ou WEBP de moins de 5 Mo |
| Les captures disparaissent après un redéploiement | Disque éphémère de l'hébergeur | Passer à un stockage objet |
| Déconnexion brutale | Jeton expiré | Se reconnecter ; augmenter `ACCESS_TOKEN_EXPIRE_MINUTES` si besoin |
| Le bouton « Contacter » n'apparaît pas | Compte développeur ou non connecté | Se connecter avec un compte client |

## 16. Glossaire

| Terme | Définition |
| --- | --- |
| API REST | Interface de communication entre le frontend et le backend via des requêtes HTTP |
| JWT | Jeton signé prouvant l'identité de l'utilisateur à chaque requête |
| CORS | Règle du navigateur qui limite quels sites peuvent appeler l'API |
| ORM | Couche qui traduit les objets Python en requêtes SQL (ici SQLAlchemy) |
| Intercepteur | Code Angular qui s'exécute sur chaque requête HTTP (ici pour ajouter le jeton) |
| Guard | Protection de route Angular qui autorise ou redirige l'accès à une page |
| Polling | Technique qui consiste à redemander régulièrement les nouveautés au serveur |
| Multipart | Format d'envoi d'un formulaire contenant du texte et un fichier |
| Marketplace | Place de marché qui met en relation vendeurs et acheteurs |
