# Principales décisions architecturales depuis le début du projet

### Application monolithique Flask en *server side rendering (voir ADR 0001)

- **Contexte**
  - Python est un language de programmation avec lequel je suis déjà à l'aise
  - Flask est un *framework* simple et léger permettant de développper rapidement des applications web
  - La nature même de l'app en fait un site web majoritairement statique.
- **Alternatives rejetées**
  - *Tout combo Backend + Frontend* (ex: Go + Angular): Page web majoritairement statique. Pas besoin de la complexité de gérer 2 technos
  - Pas beaucoup de réflexion ont été accordées au choix du language et framework. J'ai simplement débuté à faire un prototype avec un
    language que je connaissais.

### Le schéma de persistance (modèles SQLAlchemy + révisions Alembic) est le seul contrat de
données (Voir ADR 0007)

- **Contexte**
  - L'application est un monolithe flask qui fait du *server side rendering*
    - Ça implique qu'aucune donnée ne doit circuler entre différents api ou services
  - Le schéma va certainement évolué durant le développement
    - Je souhaite que chaque modification au schéma soit sûr et réversible.
    - Je veux éviter de devoir faire des manipulations manuelles pour déployer la production. ça implique les schémas de bd.
- **Alternatives rejetées**
  - *IDL (protobuf, avro, thrift, etc)*: L'app n'a aucun consommateur (monolythe)
  - *Contrat d'api http (openapi, json schema)*: Même raison, il n'existe pas d'api.
  - *Diagrammes de classe manuscrites à respecter*: Nécessite de manipuler à la fois les diagrammes et le code

### Déploiement en production avec Docker Compose sur un serveur auto-hébergé (Voir ADR 0003)

- **Contexte**
  - L'application est très petite et peu critique. Elle ne nécessite pas beaucoup de redondance
  - L'environnement de développement doit rester le plus fidèle possible à la production 
  - La gestion manuelle du serveur de production doit être limitée au strict minimum
    - Déploiements, migration de données, redémarrage, etc
- **Alternatives rejetées**
  - *Cluster Kubernetes avec gestion de déploiement ArgoCD*: Beaucoup trop complexe pour le projet
  - *`python3 main.py` directement sur la VM*: Manque grandement de stabilité et de robustesse
  - *Déploiement cloud sur AWS ou autre*: J'ai déjà un serveur dédié avec des ressources disponibles chez moi et je souhaitais expérimenter avec Cloudflare


# Obstacles rencontrés

### Gestion des changements au schéma de BD

Dès les premières implémentations de ticket, la gestion des schémas de BD était un calvère. S'assurer que la BD locale est à jour, que la BD
liée à mon Docker Compose est à jour. Colonnes manquantes, colonne qui change de nom, etc. 

J'ai décidé dès les premières embuches de schéma d'automatiser le tout avec Alembic. À chaque changement aux objets de domaine déclarés avec SQLAlchemy, Alembic génère un script de migration. `uv run flask db migrate -m "<message>"` génère le script de migration. `uv run flask db 
upgrade` s'assure que l'état de la BD correspond à la somme des scripts de migration. Docker compose l'intègre au déploiement, ce qui fait que je suis confiant que mon schéma de base de donnée est toujours à jour en production.

### Rédaction des tests

J'imagine que c'est un problème d'ethique de travail, mais lorsque je travaille de manière *manuelle* (pré-IA), j'ai tendance à négliger grandement mes suites de test et ça me rattrappe inévitablement. Avant d'intégrer l'IA dans mon projet, j'avais tout d'abord développé les bases manuellement et ai négligé la rédation. 

Depuis l'intégration de l'Agentic dans mon repo, ce problème est géré. 

# Réflexions sur le schéma de données

- **Un prêt d'outil se résume en une relation entre deux personnes liés par un objet**
  - En créant le schéma, j'ai instinctivement ajouté un `id_preteur` et `id_emprunteur` avant de réaliser que le propriétaire de l'outil est
    inévitablement le prêteur.
  - La majorité de l'application dépend au final de la table `loan` qui lie 2 *foreign keys* à 2 dates. Un emprunteur, un outil, une date de début et de fin. Le reste est du *gravy* pour améliorer l'expérience utilisateur
- **Il y a plusieurs étapes à un prêt**
  - On ne fait pas simplement "prêter" un outil. On le demande, on accepte la demande, on le prête puis on le rend.
- **La gestion des suppression a un impact sur l'historique des transactions**
  - `is_active` retire un outil de la circulation sans effacer l'historique de ses prêts.
  - Simplement supprimer en BD nécessiterait d'effacer l'historique de tous les prêts effectués.
- **Éléments que j'ai anticipé, mais que le schéma ne reflête pas encore**
  - La proximité géographique. Le champs `address` existe mais reste facultative.
  - Les règles de transition entre statuts (ex. `returned` doit suivre `lent`) sont laissés à l'applicatif.
  - La suppression d'un compte utilisateur. Pour l'instant il est interdit de supprimer un compte pour éviter de supprimer toutes les
    entrées qui dépendent de la *foreign key*. Une anlyse sera requise au moment d'implémenter la fonctionnalité.


# Schéma de données:
<img width="406" height="751" alt="image" src="https://github.com/user-attachments/assets/364b90a7-8ee1-41bc-94b2-9c67f12ebf8d" />
