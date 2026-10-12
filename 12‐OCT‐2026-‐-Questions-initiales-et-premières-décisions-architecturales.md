# Pourquoi L'Outillerie?

## Problème et solution proposée

Le problème auquel L'Outillerie s'attaque est la duplication d'outils entre voisins. Dans un rayon de 500m, on peut facilement retrouver 50 tondeuses, 40 perceuses, 30 machines à coudre, 20 échelles et 10 bancs de scie. Ces outils ne servent que quelques heures par années et, le reste du temps, ne font qu'accumuler la poussière et encombrer les maisons. 

La solutions proposée est simple: Un service en ligne sécuritaire où les personnes peuvent afficher leurs outils auprès de personnes de confiances. Cette plateforme peut ensuite servir à organiser des prets et aider à se souvenir à qui tel outil été prêté. Ultimement, le voisinage peut réduire la quantité d'outils qu'ils ont en double, réduisant ainsi le coût de leurs travaux, mais également l'encombrement de leur maison et leur empreinte écologique.

## À qui s'adresse L'Outillerie

L'Outillerie s'adresse à deux personnas:

1. **L'emprunteur**: Ça peut être un jeune couple qui vient d'enménager et n'a pas les moyens d'acheter chaque outil à chaque fois que quelque chose est à entretenir sur sa nouvelle demeure. Un deuxième exemple d'emprunteur est le locataire qui, par exemple, aime travailler sur sa voiture, mais n'a pas l'espace pour entreposer tous les outils nécessaires. En empruntant à un voisin, il peut ainsi  travailler sur sa voiture sans encombrer son appartement.
2. **Le prêteur**: Le prêteur est typiquement quelqu'un qui est plus avancé dans la vie et a eu plusieurs années pour acheter graduellement des outils. Une _Shop Vac_, une échelle, un banc de scie, etc. Le prêteur est consciant que tous ses outils peuvent servir à autruit et est heureux d'aider son voisin.

# Choix initiaux d'architecture

## Bases de données
La ou les bases de données seront des bases de données Postgresql. Non seulement le choix est imposé par le cours, mais c'est également un excellent choix pour entreposer des objets qui entrent en relation l'un avec l'autre.

Puisque le site permettra de téléverser des images pour chaque Outil, et probablement pour l'image utilisateur, un bucket S3 sera considéré lorsque le site prendra de l'empleur. Pour l'instant, un simple BYTEA suffira.

## Backend
Le backend de l'Application sera écrit en Python avec le module Flask. C'est un module avec lequel je suis à l'aise, qui est simple et qui est très versatile. 

Je n'ai pas vraiment considéré d'autres alternatives pour le language Backend. Je crois fortement que mon aisance avec un language a beaucoup plus d'impact sur le développement que la performance théorique d'un language. 

## Frontend
Le frontend sera de simples pages Html statiques rendues côté serveur (via Flask) pour la première version du site. J'ai initialement considéré écrire l'app en Angular, mais je crois que cette complexité est innutile. Le site que j'envisage ne requiert aucun élément dynamique si ce n'est que de quelques formulaires. Si, dès les premières fonctionnalités je remarque que les pages statiques sont limitantes, j'ajouterai du Javascript au besoin. 

## Hébergement
Je vais héberger le site web sur mon serveur personnel initialement. Ce serveur est alimenté par un UPS (batterie) qui limite les risques de pannes de courant. La gestion de l'hébergement se fera via Cloudflare. 

J'ai considéré héberger chez AWS ou autre, mais puisque je possède déjà un serveur, j'ai préféré bénéficier de l'opportunité d'apprentissage d'héberger moi-même.