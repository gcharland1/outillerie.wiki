# Ajout d'authentification et création des usagers

Une table User a été ajouté pour enregistrer les usagers dans la BD. La page de connexion et de création de compote ont été ajoutés au UI. Côté expérience utilisateur, c'est minimaliste, mais fonctionnel.

Côté technique, j'ai rencontré des problèmes de migration de données. Puisque j'ajoutais, modifiais et supprimais des colonnes dans la BD, je devais gérer beaucoup de changements SQL autant environnement flask que sous docker compose. Anticipant ce genre de problèmes sur un serveur de production, j'ai finalisé le setup de `flask_migrate`. La gestion des BD se fait maintenant avec 2 commandes pour mon environnement flask, et est intégré automatiquement dans Docker compose.

J'ai cependant un problème qu'il me reste à corriger avec les UnitTests: Ils n'ont pas accès à une BD pour instancier l'app etc... À corriger plus tard.

### Utilisation de l'IA

Jusqu'à présent je n'ai pas utilisé d'Agent de développement. La raison est que je souhaite au minimum me (re)familiariser avec Flask et ses sous-modules avant de laisser les reines de l'implémentation à Claude. J'ai toutefois utilisé gemini pour m'aider dans mes recherches et déverminage.

## À faire dans le futur proche

### ADR - Avant d'aller trop loin
Avant d'aller trop loin, des ADR sont de mise. Pour la gestion des formulaires, la migration des BD, etc. 