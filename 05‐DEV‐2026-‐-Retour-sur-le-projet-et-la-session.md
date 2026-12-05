L'Outillerie est en ligne sur [outillerie.ca](https://outillerie.ca). Cette dernière entrée du
blogue revient sur la façon dont j'ai utilisé l'IA, sur les outils open source que j'ai choisis
et sur ce que le projet m'a appris.

## Comment j'ai utilisé l'IA

Mon utilisation de l'IA a évolué au fil de la session. Tout d'abord, je m'en servais comme
outil de recherche uniquement. Puis, une fois qu'un certain avancement a été fait sur le projet
et que les bases étaient en place, j'ai commencé à utiliser Claude de manière interactive en lui
donnant des *prompts* pour faire les différentes étapes. Finalement, j'ai commencé à travailler sur un
système pour que Claude implémente les issues de manière autonome.

### Évolution de mon utilisation

#### Recherche seulement (jusqu'au 17 octobre)

Je voulais me refamiliariser avec Flask avant de laisser l'IA faire le travail. Au début du
projet, j'ai utilisé Gemini pour faire des recherches et pour *débugger* mon application.

[Wiki du
17-OCT](https://github.com/gcharland1/outillerie/wiki/17%E2%80%90OCT%E2%80%902026-%E2%80%90-Cr%C3%A9ation-de-compte-et-authentification)

#### Claude guidé (à partir du 20 octobre)

Quand j'ai commencé à utiliser Claude Code, j'avais déjà en tête de l'automatiser
éventuellement. Pour le guider et m'assurer qu'il respecte l'architecture, je lui ai fait
rédiger des ADR selon le code en place. J'ai également ajouté OpenSpec pour le développement
*Spec Driven* et l'enregistrement des transcriptions de session.

Je lui donnais ensuite les issues une à une, en le pointant vers les issues GitHub.

[Wiki du
20-OCT](https://github.com/gcharland1/outillerie/wiki/20%E2%80%90OCT%E2%80%902026-%E2%80%90-Ajout-et-configuration-de-Claude-dans-le-repo)

#### Claude autonome derrière des *gates* d'approbation (à partir du 21 novembre)

Pour automatiser le plus possible le processus, j'ai imaginé un skill qui utilise les issues
GitHub et leurs commentaires pour gérer le *Spec Driven Development*. Le skill `/trier-issues`
lit les issues du repo et pose ses questions en commentaire. Une fois les issues comprises, le
skill `/traiter-issue` implémente les issues approuvées jusqu'au merge. Si aucun ADR n'est
exigé, mon rôle se limite alors à celui de *Product Owner* : écrire les issues, répondre aux
questions, approuver. Lorsqu'il y a des ADR à rédiger, je les lis à titre d'architecte et les
approuve ou demande des ajustements dans la session Claude.

[Wiki du
27-NOV](https://github.com/gcharland1/outillerie/wiki/27%E2%80%90NOV%E2%80%902026-%E2%80%90-D%C3%A9veloppement-automatis%C3%A9)

### Où l'IA m'a surpris

* La quantité de fonctionnalités livrées une fois les ADRs et les skills en place. Lorsque tout
  est précis (voir mes déceptions à ce sujet), Claude est extrêmement efficace pour implémenter
  les fonctionnalités.
* L'efficacité d'utiliser des skills pour le guider dans son exécution. Avec les skills, on
  peut lui donner des règles claires, un *flow* d'exécution précis et des *gates* à respecter. Un
  skill bien monté peut éviter beaucoup d'allers-retours entre moi et l'agent.
    * De bons exemples sont les skills de livraison. Je n'ai pas besoin de rappeler ce qui doit
      être fait pour livrer une issue, le skill
      [`/verifier`](https://github.com/gcharland1/outillerie/blob/main/.claude/skills/verifier/SKILL.md) connaît tout ce qui doit être validé localement avant d'ouvrir
      une PR, et Claude le lance de lui-même avant de proposer chaque commit. Le skill
      [`/traiter-issue`](https://github.com/gcharland1/outillerie/blob/main/.claude/skills/traiter-issue/SKILL.md) sait quelles étapes prendre pour faire
      l'implémentation d'une issue qui a le label `ready-to-implement` jusqu'au merge de la PR.

### Où l'IA m'a déçu

Le nombre de questions posées sur chaque issue, même simple. Comme mentionné plus haut, je suis
très impressionné lorsque les choses sont claires. Par contre, ce qui est clair pour un humain
ne l'est pas toujours pour une IA. C'est probablement une bonne chose pour éviter les erreurs,
mais je trouve que mon skill pose beaucoup de questions « triviales ». Jusqu'à présent,
j'ai presque toujours répondu de prendre l'option qu'il proposait parce que les autres étaient
beaucoup moins bonnes.

Exemple : l'issue [#57](https://github.com/gcharland1/outillerie/issues/57) pose la question 1
suivante :

> Compteur des utilisateurs quand plus de 25 comptes correspondent : la recherche s'arrête au
> 26e compte et l'issue [Recherche - Plafonner le nombre de comptes listés #40](https://github.com/gcharland1/outillerie/issues/40) (plafonner la
> recherche d'utilisateurs) a refusé un total exact, qui rebalaie la table et révèle combien
> de comptes correspondent — A : « 5 de plus de 25 » ; B : vrai total par un COUNT. Recommandé :
> A, parce qu'il garde la décision de l'issue Recherche - Plafonner le nombre de comptes
> listés #40.

Ma lecture : soit A) on prend une décision sécuritaire qui respecte les décisions
passées du repo ou B) on change la convention et expose un risque… J'ai choisi A !

Je n'ai pas encore assez joué avec pour que les options « stupides » ne soient plus proposées,
mais j'ai l'intention d'y venir dans les prochaines semaines.

## Bibliothèques et outils open source

| Outil                               | Pourquoi                                                                                                |
| ---                                 | ---                                                                                                     |
| Python et Flask                     | Un langage et un *framework* que je connaissais déjà. Le site est surtout statique (ADR 0001)              |
| PostgreSQL 17                       | BD relationnelle que je connaissais bien (ADR 0002)                                                    |
| OpenSpec                            | Développement *Spec Driven* : la spec est écrite et validée avant le code (ADR 0004)                    |
| Docker Compose                      | Le même environnement en développement et en production (ADR 0003)                                      |
| SQLAlchemy, Alembic (Flask-Migrate) | Chaque changement est versionné et réversible, et le schéma de données est défini par le code (ADR 0007) |
| uv                                  | Dépendances verrouillées et installation rapide et portable en local et dans le CI/CD (ADR 0003)        |
| claude-code-log                     | Export des transcriptions de session en Markdown (ADR 0005)                                             |
| MADR                                | Gabarit des ADRs (ADR 0000)                                                                             |

Cloudflare et Brevo ne sont pas open source, mais leurs offres gratuites me permettent d'être
auto-hébergé et d'envoyer suffisamment de courriels pour mes besoins
([04-DEC](https://github.com/gcharland1/outillerie/wiki/04%E2%80%90DEC%E2%80%902026-%E2%80%90-Service-d'envoi-par-courriel-(Impl%C3%A9ment%C3%A9-le-22%E2%80%90NOV))).

## Ce que ce projet m'a appris

* **Les agents ont besoin de beaucoup d'encadrement** : les ADRs, le développement *Spec Driven*
  et les conventions écrites sont vraiment nécessaires si on veut un projet qui évolue bien. Je
  le savais déjà à cause de mon emploi, mais l'implémentation de l'Outillerie me l'a confirmé,
  surtout pour un jeune projet. Où je travaille, il y a déjà des millions de lignes de code
  qui respectent nos conventions écrites et sur lesquelles les agents peuvent se calquer. Malgré tout,
  on a dû implémenter des ADR *AI first* pour guider Claude. Dans mon projet, j'ai ajouté
  Claude alors qu'il n'y avait qu'une ou deux pages statiques. Si je ne l'avais pas guidé avec
  l'ADR 0000 qui exige des ADR, je ne sais pas à quoi ressemblerait le code source aujourd'hui.
* **Les rôles annexes sont plus importants que celui de *codeur*** : mon expérience professionnelle
  des derniers mois m'indique que de moins en moins de développeurs seront requis pour faire
  évoluer une compagnie. Avec de bonnes règles d'architecture et de QA, des *Product Owners* qui
  peuvent exprimer clairement leur vision et un gestionnaire qui peut coordonner les projets
  entre eux, une entreprise n'a plus besoin d'une armée de *codeurs* pour évoluer.
  Personnellement, je commence à mettre de l'avant mes aptitudes de gestion puisque dans mon
  milieu, je ne suis pas assez qualifié pour être architecte. *What a time to be alive!*
* **L'auto-hébergement est rendu très facile** : avec des services comme Cloudflare qui
  permettent des connexions sécurisées vers mon serveur sans avoir à exposer moi-même mon
  domaine, l'auto-hébergement est vraiment facile à mettre en place. Toute la portion DNS est
  gérée de leur côté et je n'ai qu'à ouvrir un tunnel sécurisé entre mon application et leurs
  services pour déployer mon site web sur Internet. Même chose avec Brevo. Je n'ai pas eu à
  déployer un serveur de courriels branché à mon DNS ni le faire approuver pour éviter qu'il se
  fasse *flagger* comme spam. J'ai créé un compte, connecté mon Cloudflare et le tour était
  joué.
