Cette entrée de blogue fait le tour des problèmes rencontrés depuis le jalon 1. Les billets
pertinents sont liés là où ça s'applique. À la fin, je reviens sur les plus gros problèmes et
sur ce que je ferais aujourd'hui pour les éviter ou les identifier plus vite.

## Liste des problèmes

### Technologie

#### Changements au schéma de BD appliqués à la main

* **Billets** :
  [17-OCT](https://github.com/gcharland1/outillerie/wiki/17%E2%80%90OCT%E2%80%902026-%E2%80%90-Cr%C3%A9ation-de-compte-et-authentification),
  [21-OCT](https://github.com/gcharland1/outillerie/wiki/21%E2%80%90OCT%E2%80%902026-(Remise-Jalon-2))
* Chaque modification au schéma de données devait être répliquée dans ma BD locale de
  développement et dans celle de Docker Compose.
* **Solution** : Utiliser Alembic via Flask-Migrate pour faire les migrations au démarrage de
  Docker Compose. Le CI vérifie que chaque migration est valide pour attraper les problèmes le
  plus tôt possible.

#### Tests unitaires sans BD

* **Billets** :
  [17-OCT](https://github.com/gcharland1/outillerie/wiki/17%E2%80%90OCT%E2%80%902026-%E2%80%90-Cr%C3%A9ation-de-compte-et-authentification),
  [20-OCT](https://github.com/gcharland1/outillerie/wiki/20%E2%80%90OCT%E2%80%902026-%E2%80%90-Ajout-et-configuration-de-Claude-dans-le-repo)
* Les tests ne pouvaient pas instancier l'app faute de BD, ce qui bloquait la PR #13.
* **Solution** : Ajout d'un service PostgreSQL 17 au workflow GitHub pour permettre de rouler
  les tests unitaires contre une BD.

#### Liens des courriels bloqués

* **Billet** :
  [04-DEC](https://github.com/gcharland1/outillerie/wiki/04%E2%80%90DEC%E2%80%902026-%E2%80%90-Service-d'envoi-par-courriel-(Impl%C3%A9ment%C3%A9-le-22%E2%80%90NOV))
* L'app roulait sur `dev.outillerie.ca` et les courriels partaient de `outillerie.ca`. Les
  liens des courriels étaient bloqués parce que les domaines divergeaient.
* **Solution** : l'app a migré sur `outillerie.ca`, et les liens de courriel ajoutent l'entête
  `Referrer-Policy: same-origin` (PR #62).

### Bonnes pratiques

#### Versions de Python divergentes

* **Billet** :
  [20-OCT](https://github.com/gcharland1/outillerie/wiki/20%E2%80%90OCT%E2%80%902026-%E2%80%90-Ajout-et-configuration-de-Claude-dans-le-repo)
* **Solution** : Uniformiser la version de Python à 3.13 partout (développement, images Docker,
  workflow GitHub) tel que stipulé dans l'ADR 0003.

#### Portabilité des postes de développement

* **Billet** :
  [20-OCT](https://github.com/gcharland1/outillerie/wiki/20%E2%80%90OCT%E2%80%902026-%E2%80%90-Ajout-et-configuration-de-Claude-dans-le-repo)
* En clonant le repo sur un autre poste, il a fallu que je rebâtisse mon poste de développement
  à partir de zéro. Des configurations *hardcodées* pointaient sur une BD déployée manuellement
  sur le poste initial.
* **Solution** : Docker Compose comme seul environnement de développement et une procédure
  documentée dans le repo.

#### Suites de tests négligées

* **Billet** :
  [21-OCT](https://github.com/gcharland1/outillerie/wiki/21%E2%80%90OCT%E2%80%902026-(Remise-Jalon-2))
* Les premiers travaux sur le site web ont été faits entièrement manuellement et,
  personnellement, j'ai tendance à négliger les tests.
* **Solution** : Imposer une convention de tests, mais surtout, faire faire les tests par
  Claude.

### IA

#### Issues révisées en boucle par le skill de tri

* **Billet** :
  [27-NOV](https://github.com/gcharland1/outillerie/wiki/27%E2%80%90NOV%E2%80%902026-%E2%80%90-D%C3%A9veloppement-automatis%C3%A9)
* Sans état explicite, le skill de tri relisait les mêmes issues et ne savait pas lesquelles
  implémenter. C'était coûteux en tokens et ralentissait les processus de révision.
* **Solution** : des labels GitHub comme *gates* (`needs-clarification`, `understood`,
  `ready-to-implement`).

## Si c'était à refaire

De loin, les problèmes qui m'ont couté plus de temps étaient ceux lié à l'hygiène du repo. Des
versions Python différentes aux tests unitaires manquants, j'ai dû passer de nombreuses
sessions à corriger les conséqunces de mon manque d'hygiène dans les débuts du projet. Dès le
début, j'aurais dû penser à mon *flow* de développement plutôt que de me concentrer sur « coder
quelque chose ». Je savais dès le départ que l'application serait portable, que je voulais
aller vers Docker sur mon serveur personnel. L'excitation du début de projet a fait en sorte
que j'ai dû rattraper les erreurs plus tard.

Les tests unitaires à faire au fur et à mesure, les configurations manuelles du poste de dev,
les versions de Python non synchronisées : ce sont toutes de bonnes pratiques que je connais,
mais que j'ai omis de mettre en place. Si j'avais travaillé en équipe, j'aurais probablement
été incité à mieux travailler. Même le choix de la technologie (Flask) a été fait hâtivement
parce que je voulais créer quelque chose. Si c'était à refaire aujourd'hui, j'aurais
probablement pris quelques séances pour explorer l'architecture, la vision moyen terme, les
langages de programmation (Go, Java, etc.) et j'aurais mis en place des règles d'hygiène du
repo avant de commencer.
