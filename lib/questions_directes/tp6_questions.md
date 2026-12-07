# Réponses aux questions de synthèse — TP6-2 Supabase

---

## 1. Quelle est la différence entre un backend classique et un BaaS ?

Un **backend classique** nécessite de développer et gérer soi-même tous les composants serveurs : serveurs d'authentification, bases de données, API REST, stockage de fichiers, etc. Cela demande une expertise en développement backend, en DevOps et en administration système.

Un **BaaS (Backend as a Service)** est une plateforme qui fournit tous ces services préconfigurés et gérés par un tiers. Le développeur n'a qu'à intégrer des SDKs dans son application client pour utiliser ces services sans avoir à gérer l'infrastructure sous-jacente.

**En résumé :**
- Backend classique : développement complet, flexibilité totale, mais complexité élevée
- BaaS : développement rapide, infrastructure gérée, mais dépendance vis-à-vis du fournisseur

---

## 2. Quelle est la différence entre Firebase Authentication et Supabase Auth ?

**Firebase Authentication :**
- Service d'authentification propriétaire de Google
- Fournisseurs multiples : email/mot de passe, Google, Facebook, Apple, téléphone, etc.
- Intégration native avec l'écosystème Firebase
- Configuration via console Firebase

**Supabase Auth :**
- Service d'authentification basé sur PostgreSQL
- Utilise la table `auth.users` de PostgreSQL
- Fournisseurs similaires : email/mot de passe, OAuth, téléphone, etc.
- Open source et auto-hébergeable
- Intégration directe avec Row Level Security (RLS)

**En résumé :** Les deux offrent des fonctionnalités similaires, mais Supabase Auth est plus transparente et s'intègre nativement avec PostgreSQL, tandis que Firebase Auth est plus mature et intégrée à l'écosystème Google.

---

## 3. Quelle est la différence entre Cloud Firestore et PostgreSQL ?

**Cloud Firestore :**
- Base de données NoSQL documentaire
- Stocke les données dans des collections et des documents (format JSON)
- Pas de schéma fixe (schemaless)
- Scaling automatique
- Relations basées sur des références entre documents

**PostgreSQL :**
- Base de données relationnelle SQL
- Stocke les données dans des tables avec des lignes et des colonnes
- Schéma strict avec types de données définis
- Relations explicites via des clés étrangères
- Support des transactions ACID
- Langage SQL standard

**En résumé :** Firestore est plus flexible et adapté aux données hiérarchiques, tandis que PostgreSQL est plus structuré et adapté aux données relationnelles complexes avec des contraintes d'intégrité.

---

## 4. Comment sont représentées les relations entre les données dans les deux plateformes ?

**Dans Firebase (Cloud Firestore) :**
- Les relations sont représentées par des **références entre documents**
- On stocke l'ID d'un document dans un champ d'un autre document
- Exemple : `user_id: "abc123"` dans un document de tâche référence un document utilisateur
- Pas de contraintes d'intégrité (si l'utilisateur est supprimé, la référence peut devenir invalide)
- Jointures manuelles ou via sous-collections

**Dans Supabase (PostgreSQL) :**
- Les relations sont représentées par des **clés étrangères**
- On utilise `REFERENCES auth.users(id)` pour définir une relation
- Contraintes d'intégrité : `ON DELETE CASCADE` supprime automatiquement les tâches si l'utilisateur est supprimé
- Jointures SQL natives avec `JOIN`
- Relations normalisées et cohérentes

**En résumé :** Firestore utilise des références souples mais sans contraintes, tandis que PostgreSQL utilise des clés étrangères avec des contraintes d'intégrité fortes.

---

## 5. Quelle est la différence entre Firebase Security Rules et Row Level Security ?

**Firebase Security Rules :**
- Langage spécifique à Firebase (basé sur des expressions conditionnelles)
- Règles définies dans un fichier `firestore.rules` ou via la console
- Évaluées côté serveur avant chaque opération
- Exemple : `allow read: if request.auth != null && resource.data.userId == request.auth.uid;`
- Configuration centralisée mais parfois complexe à déboguer

**Row Level Security (RLS) :**
- Fonctionnalité native de PostgreSQL
- Politiques définies en SQL standard
- Évaluées au niveau de la base de données
- Exemple : `CREATE POLICY "Read own tasks" ON tasks FOR SELECT USING (auth.uid() = user_id);`
- Intégration directe avec le système de permissions PostgreSQL
- Plus flexible et puissante grâce à SQL

**En résumé :** Les deux servent à contrôler l'accès aux données, mais RLS est basé sur SQL standard et s'exécute au niveau de la base de données, tandis que Security Rules est un langage propriétaire évalué par Firebase.

---

## 6. Pourquoi ne faut-il jamais intégrer une clé service_role dans Flutter ?

La clé **service_role** (ou secret key) dispose de **privilèges administratifs complets** sur le projet Supabase :
- Elle peut contourner toutes les politiques RLS
- Elle peut lire, modifier et supprimer n'importe quelle donnée
- Elle peut gérer les utilisateurs et les rôles
- Elle a un accès illimité à toutes les fonctionnalités

Si cette clé est intégrée dans une application Flutter (côté client) :
- Elle sera visible dans le code compilé (facilement extrait)
- N'importe qui peut l'extraire et obtenir un accès complet à votre base de données
- Cela représente une faille de sécurité critique

**Bonnes pratiques :**
- Utiliser uniquement la clé **anon** (publique) dans les applications Flutter
- La clé service_role doit rester côté serveur (API, Edge Functions, scripts d'administration)
- Les politiques RLS limitent les permissions de la clé anon pour protéger les données

---

## 7. Quelle est la différence entre FutureBuilder et StreamBuilder ?

**FutureBuilder :**
- Utilisé pour des opérations **asynchrones ponctuelles** qui retournent une seule valeur
- Exemple : chargement initial des données, appel API unique
- Reconstruit l'UI quand le `Future` se termine
- États : `waiting`, `active`, `done`
- Ne se met pas à jour automatiquement après la première résolution

**StreamBuilder :**
- Utilisé pour des **flux de données continus** qui émettent plusieurs valeurs
- Exemple : temps réel, notifications, changements de base de données
- Reconstruit l'UI à chaque nouvelle valeur émise par le `Stream`
- Se met à jour automatiquement tant que le flux est actif
- Idéal pour les observables et les événements en temps réel

**Dans le contexte de Supabase :**
- `FutureBuilder` : pour récupérer les tâches une seule fois avec `supabase.from('tasks').select()`
- `StreamBuilder` : pour écouter les changements en temps réel avec `supabase.from('tasks').stream()`

---

## 8. Quelle plateforme vous a semblé la plus simple à configurer ? Justifiez votre réponse.

**Supabase semble plus simple à configurer pour les raisons suivantes :**

1. **Configuration minimale :** Contrairement à Firebase qui nécessite l'installation de Firebase CLI et FlutterFire CLI, Supabase ne nécessite que l'ajout d'une dépendance (`supabase_flutter`) et l'initialisation avec l'URL et la clé publique.

2. **Documentation claire :** Les paramètres de connexion (URL et clé) sont facilement accessibles dans le dashboard Supabase via le bouton "Connect".

3. **Base de données SQL standard :** PostgreSQL est une base de données très connue et documentée. Les développeurs peuvent utiliser leurs connaissances SQL existantes sans apprendre un nouveau langage de requête.

4. **RLS intuitif :** Les politiques Row Level Security sont écrites en SQL standard, ce qui les rend plus naturelles pour les développeurs habitués aux bases de données relationnelles.

5. **Transparence :** Supabase est open source et basé sur des technologies standards (PostgreSQL), ce qui facilite le débogage et la compréhension du fonctionnement interne.

**Cependant**, Firebase peut être plus simple pour les débutants en raison de :
- Sa console utilisateur très intuitive
- L'absence de besoin de connaissances SQL
- La documentation et les exemples très abondants

---

## 9. Pourquoi avons-nous choisi de conserver Supabase pour les prochains TP ?

Nous avons choisi Supabase pour les prochains TP (intelligence artificielle avec Ollama et FastAPI) pour les raisons suivantes :

1. **Extension pgvector :** Supabase intègre nativement l'extension PostgreSQL `pgvector`, qui est optimisée pour le stockage et la recherche de données vectorielles. C'est essentiel pour les applications d'IA (embeddings, similarité sémantique, RAG).

2. **Base de données relationnelle :** PostgreSQL permet de structurer aisément les données complexes nécessaires pour un assistant conversationnel (utilisateurs, conversations, messages) avec des relations claires et des contraintes d'intégrité.

3. **Edge Functions :** Supabase propose des Edge Functions basées sur Deno, qui peuvent exécuter du code côté serveur pour l'intégration avec Ollama et FastAPI.

4. **Open source et auto-hébergeable :** Contrairement à Firebase, Supabase peut être auto-hébergé, ce qui offre plus de flexibilité pour les projets d'IA qui peuvent nécessiter des configurations spécifiques.

5. **Compatibilité avec FastAPI :** PostgreSQL étant une base de données standard, l'intégration avec FastAPI (Python) est native et bien documentée via des ORM comme SQLAlchemy ou des librairies comme asyncpg.

6. **Tables conversations et messages :** Les tables créées (`conversations` et `messages`) avec leurs relations et politiques RLS sont parfaitement adaptées pour stocker l'historique des conversations avec un LLM.

---

## 10. Quel sera le rôle des tables conversations et messages dans notre futur assistant intelligent ?

**Table `conversations` :**
- Stocke chaque session de conversation entre un étudiant et l'assistant IA
- Chaque conversation appartient à un utilisateur (`user_id`)
- Contient un titre généré automatiquement ou défini par l'utilisateur
- Permet de conserver l'historique des différentes sessions de chat
- Exemple de structure : `id`, `user_id`, `title`, `created_at`

**Table `messages` :**
- Stocke chaque message échangé au sein d'une conversation
- Chaque message appartient à une conversation (`conversation_id`)
- Le champ `role` distingue les messages de l'utilisateur (`user`) de ceux de l'assistant (`assistant`)
- Le champ `content` contient le texte du message
- Permet de reconstruire l'historique complet d'une conversation pour le contexte du LLM
- Exemple de structure : `id`, `conversation_id`, `role`, `content`, `created_at`

**Utilisation dans l'assistant intelligent :**
1. **Historique contextuel :** Lorsqu'un utilisateur pose une question, le système récupère tous les messages de la conversation en cours pour fournir le contexte au LLM (Ollama).

2. **Persistance :** Les conversations sont sauvegardées en base de données, permettant à l'utilisateur de reprendre une discussion précédente.

3. **Gestion multi-utilisateurs :** Grâce aux politiques RLS, chaque utilisateur ne voit que ses propres conversations et messages.

4. **Analyse et amélioration :** L'historique des messages peut être analysé pour améliorer les réponses de l'assistant ou identifier les besoins des étudiants.

5. **Intégration avec FastAPI :** L'API backend (FastAPI) interagira avec ces tables pour récupérer le contexte, enregistrer les réponses du LLM, et gérer le flux de conversation.
