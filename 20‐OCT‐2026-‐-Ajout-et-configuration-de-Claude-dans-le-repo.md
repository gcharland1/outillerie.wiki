# Ajout et initialisation de Claude Code dans le registre

Afin d'accélérer le développement de l'application, j'ai jugé qu'il était temps d'ajouter Claude Code au registre git. Cependant, mon objectif n'est pas seulement de "vibe coder" le projet en entier, sans réellement tenir les rênes. Cette entrée au journal de développement décrit comment j'ai procédé pour ajouter Claude Code.

J'ai fait le choix, selon mon expérience sur le marché du travail, d'interagir avec Claude en anglais.

## Paramétrer un environnement de développement Claude en utilisant Claude

Tout d'abord, j'ai lancé Claude Code en mode "plan mode" et lui ai fourni ce *prompt*:
```
Let's plan how to initialize a claude environment in this repository. I want to 1) have adr's to guide devloppement 2) Use a spec-driven-developpement tool 3) I want a session-following tool setup (such as claude-code-transcript) 4) Do you think I should consider other tools and safeguards in this repository?
```

De ce *prompt* initial s'en est suivi un va-et-viens pour établir les limites initiales; ADR initiales, Outils spec-driven-developpement à utiliser, format des tanscripts de session, etc. Cette conversation sera la seule qui ne figure pas dans les transcripts de l'app puisqu'elle précède les décisions sur le format et les outils à utiliser. Je ne juge pas que ce soit très pertinent puisque le résultat complêt de la conversation se trouve dans la [PR #14](https://github.com/gcharland1/outillerie/pull/14). Voici ce qui en a découlé:

**ADR:**
- Format: MADR 4.0.0 (gabarit « minimal »). Fichiers NNNN-titre-en-kebab.md, statuts `proposed | accepted | superseded by NNNN`.
- Fichiers:
  - docs/decisions/README.md: index et règles (quand écrire un ADR, immuabilité, remplacement).
  - docs/decisions/adr-template.md
- ADR de départ, qui documentent les choix déjà faits pour que Claude les respecte (voir PR pour la liste et leur contenu)
- Skill /adr (.claude/skills/adr/SKILL.md) pour les formatter correctement

**Installation d'outils:**
- OpenSpec
- claude-code-log

**Skills:**
- Voir la PR pour les skills ajoutés. Ils couvrent les ADR et les 

# Correctifs en cours de route

Étant donné la mise en place des ARD et des requis de conformités, l'agent a corrigé des bugs dès qu'il les a détecté. 
1. `.github/worflows/ci.yaml`: Les tests de CI ne permettaient pas de charger une BD pour effectuer les tests (bloquant connu de la PR#13). L'agent a ajouté une BD Psql17 pour rouler la suite de test
2. Version python: L'agent a remarqué des différences entre les différentes versions Python utilisées dans le code. Elles sont maintenant uniformisées à Python 3.13 tel que stipulé dans l'ADR 0003
3. Formattage des fichiers avec ruff en au passage

# Finalisation des travaux de login en utilisant les nouveaux ADR et problèmes d'environnements de dev

Étant donné l'environnement Claude installé dans le repo, j'ai repris mon travail de login précédent et l'ai fait complété par Claude. 

## Problèmes rencontrés

Étant donné le changement de poste de dev, j'ai frappé un problème. Pour utilise Claude, j'ai obtenu la permission de mon employeur et j'ai donc cloné le repo sur mon poste de travail. En essayant de déployer sur cet ordinateur, j'ai rencontré les problèmes suivants:

1. Base de donnée manquante: Nulle part je ne documentais comment initialiser une base de donnée et la mettre à jour avec l'état actuel du repo en utilisant Alambic
2. Dépendance à une BD mysql en local: Durant mes tests j'avais pointé l'app vers une bd mysql pour la simplicité d'installation. Cette bd ne respecte aucun ADR et posait des risques de "ça marche sur mon poste"... Dans la philosophie de Docker où justement on veut éviter les "ça marche sur mon poste", j'ai uniformisé et documenté comment se mettre à jour.

Les travaux de cette seconde session de la soirée sont dans la [PR#13](https://github.com/gcharland1/outillerie/pull/13)

# Implémentation des mécaniques de *logout*

Afin de respecter la Definition of Done du ticket en cours, j'ai décidé de faire implémenter le ticket #11 pour se déconnecter. Cette implémentation était un bon test pour tester OpenSpec et le Spec Driven Developpement. 

L'implémentation de #11 est également dans la [PR#13](https://github.com/gcharland1/outillerie/pull/13)

# Conversaion avec Claude

Le résumé de la conversation avec Claude se trouve dans le fichier docs/sessions/2026-10-20-2d5bac5c.md

# Photos du résultat de la session

Page de connexion:

<img width="470" height="174" alt="image" src="https://github.com/user-attachments/assets/0e595607-9288-41fb-98a1-6bf90798c80f" />

Page d'accueil (connecté)

<img width="506" height="94" alt="image" src="https://github.com/user-attachments/assets/bc58453c-cf04-4839-be02-c95fe0cdba53" />

Page de déconnexion:

<img width="560" height="200" alt="image" src="https://github.com/user-attachments/assets/884dd64a-88dc-435f-a98f-9b53a190f015" />

Page de création de compte:

<img width="504" height="270" alt="image" src="https://github.com/user-attachments/assets/f78c560f-38d6-49b3-b559-13ba892f221f" />
