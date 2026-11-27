# Exploration de développement 100% automatisé avec Claude

J'ai profité du projet du cours pour essayer d'automatiser le plus possible le processus de développement avec Claude. Mon but était de voir jusqu'où je pourrais automatiser le développement et le déploiement de nouvelles issues. 

## Hypothèses et vision

Mon hypothèse initiale était que l'app avait atteint un niveau de maturité suffisante pour que les ADR et les conventions de code couvrent la majorité des décisions techniques à prendre. Le déploiement automatisé sur mon serveur personnel utilise déjà le dernier commit validé sur main pour migrer le schéma de donnée et redéployer l'application. Je n'ai donc déjà pas à faire de manipulations sur le serveur pour mettre à jour l'application et la seule manipulation manuelle est l'interaction avec Claude pour faire l'implémentation et la gestion des PR.

Mon idée était d'utiliser les *Issues* Github comme description des changements à faire. Un skill Claude pourrait ensuite lire les issues et poser ses questions en commentaire. Un issue qui a besoin de clarification reçoit un label pour que je puisse y répondre et un issue qui est comprise par Claude, un label différent. Par la suite, j'applique un second label "à implémenter" sur les issues "comprises" et un second Skill pourrait les implémenter en lot, jusqu'au merge de la PR. Mon déploiement automatisé lirait ensuite le nouveau commit validé et redéploierait le serveur.

## Stratégie

**Issue Github comme input:** 

* Les issues github servent de point d'entrée pour les fonctionnalités. 
* Leurs commentaires permettent de gérer les clarifications

**Labels Github comme _gates_:** 

* Pour m'aiguiller, le label "needs-clarification" indique les issues que je dois clarifier
* Pour éviter de brûler des tokens, le label "understood" indique à Claude qu'il n'y a plus rien à clarifier
* Pour contrôler l'implémentation, le label "ready-to-implement" indique à Claude qu'il peut l'implémenter

## Problèmes rencontrés

Le premier problème que j'ai rencontré est lié aux gates. Je n'avais pas de labels et le skill révisait plusieurs fois les mêmes issues, ou encore ne savait pas quels issues implémenter. La gestion des labels aide beaucoup ce flow. 

Un problème que j'ai actuellement est la quantité de questions posées par Claude sur chaque issue. Une meilleure documentation initiale pourrait aider et j'envisage ajouter des gabarits à mes issues pour m'aider à bien documenter ce que je veux.

# À suivre - Loop qui roule périodiquement depuis un serveur dédié

Présentement, je dois encore lancer les deux skills manuellement depuis mon poste. Mon idéal serait de déployer Claude Code sur un serveur dédié et programmer un tâche récurrente qui fait le triage des issues et lance l'implémentation des issues. J'envisage lancer les deux skills hebdomadairement puisque l'application évolue de moins en moins vite. Ça limiterait la consommation de tokens Claude et me permettrait de m'en sortir avec une petite licence.

Le second avantage d'automatiser sur un serveur serait d'avoir des worktrees git sur le serveur où Claude peut commencer à rédiger ses Specs `open-specs`. Je n'ai pas encore fait d'analyse sur les bénéfices, mais j'anticipe que d'Avoir les specs pré-écrites sur un feature-branch qui attend la prochaine roulade limiterait les risques d'hallucinations et limiterait la consommation de tokens

# Liens utiles

* [Skill trier-issue](https://github.com/gcharland1/outillerie/blob/main/.claude/skills/trier-issues/SKILL.md)
* [Skill traiter-issue](https://github.com/gcharland1/outillerie/blob/main/.claude/skills/traiter-issue/SKILL.md)
* [Exemple d'issue implémenté avec cette méthode](https://github.com/gcharland1/outillerie/issues/57)