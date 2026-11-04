# Nouvelle fonctionnalité - Consulter la liste d'outil de mes contacts

Implémentation partielle de l'issue #29. L'application permet maintenant de consulter les outils de mes contacts

Implémentation assez facile et sans difficulté. Un utilisateur connecté qui accède à l'url `/contacts/<id>` il voit la liste d'outils de ce contact. S'il n'est pas en contact avec cet utilisateur, on lui renvoie un 404.

Nouveau service `catalog.py` implémente la logique pour récupérer les outils accessibles à un utilisatuer selon 1. Ses contacts 2. Le statut de prêt des outils 3. L'état des outils.

Même si les prêts ne sont pas encore implémentés, la logique de statuts des prêts est déjà en place. Il manque une seconde PR pour implémenter la fin de l'issue #29