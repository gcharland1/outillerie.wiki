# Ajout d'un service de courriel

Afin d'officialiser mon site web, j'ai exploré les manières d'envoyer des courriels aux utilisateurs. Initialement, le besoin était de confirmer le courriel des utilisateurs. Par la suite, le courriel permet d'envoyer des notifications aux utilisateur.


## PR qui implémentent les différents travaux de courriel

Les PR [#60](https://github.com/gcharland1/outillerie/pull/60) [#62](https://github.com/gcharland1/outillerie/pull/62), implémentent les premiers travaux de courriels.

Les PR [#70](https://github.com/gcharland1/outillerie/pull/70), [#71](https://github.com/gcharland1/outillerie/pull/71) et [#72](https://github.com/gcharland1/outillerie/pull/72) implémentent les travaux de queue de courriel pour les notifications.

## Fournisseur mail retenu

Pour mon choix de fournisseur, j'ai opté pour Brevo. La raison principale qui a justifié ce choix est qu'il promet 300 courriels gratuits chaque jour, à vie. Étant donné l'envergure de mon application, je juge que c'est suffisant pour mes besoins.

En plus des courriels gratuits, l'intégration Brevo et Cloudflare est très facile. J'avais simplement à connecter mon compte Cloudflare à mon compte Brevo et la configuration des routes et des sous-domaines dans Cloudflare se fait automatiquement. Cette intégration m'a permis de me concentrer sur l'application plutôt que de passer plusieurs heures à configurer mon serveur de courriel.

## Queue de courriel

En anticipation à un certain trafic, j'ai opté pour envoyer certains courriels via une file d'envoie. La raison principale est d'éviter de perdre des envois importants comme les confirmations de courriel si le quota de 300/jour est atteint. Les courriels qui passent par la queue sont les alertes de retard de prêt, des demandes de contact, des résumés des nouveaux outils, etc. La queue est limitée à 280 courriels, ce qui laisse un *buffer* de 20 courriels pour les réinitialisations de mot de passe ou de nouvelles inscriptions.

### Fonctionnement de la queue

J'ai choisi de na pas implémenter ActiveMq ou RabitMq. J'ai plutôt opté pour un service docker `notifications` qui est déployé sur le serveur. Il utilise la même image que l'App, mais avec une commande différente pour rouler le service "notification" en boucle. Ce service roule une boucle chaque minute pour lire la table "notification" et apporter les actions nécessaires. La table est la queue en elle même. Les entrées sont supprimées lorsqu'un message est envoyé. À l'inverse, si une action qui aurait nécessité un message (demande de contact) est annulée avant l'envoi, c'est l'app qui retire le message de la table et le courriel associé n'est jamais envoyé.

## Problème rencontré

En configurant Brevo sur mon Cloudflare, j'ai eu de la difficulté avec les sous-domaines. Initialement l'app roulait sur `dev.outillerie.ca`, mais mon serveur de courriel était basé sur `outillerie.ca` tout simplement. L'impact que j'ai eu était que mes liens courriels étaient bloqués étant donné que les domaines divergaient (Cross Site Request).

J'aurais pu mettre en place des règles de firewall et jouer dans les paramètre de l'app Flask pour permettre les différents sous-domaines, mais j'ai opté pour migrer l'app en entier à `outillerie.ca`. J'ai toutefois dû configurer les liens de courriel pour ajouter l'entête `Referrer-Policy: same-origin` tel que démontré dans la PR #62.