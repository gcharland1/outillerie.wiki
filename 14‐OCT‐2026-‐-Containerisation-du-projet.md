Afin de favoriser un déploiement efficace et agnostic du système d'opération, le projet aété *containerisé* avec Docker Compose.

## Justification

Les containers Docker sont une excellente solution pour déployer une application. Leur conception fait en sorte que l'on n'a pas besoin de répliquer l'installation de plusieurs outils sur le serveur de production, de test, de développement, de staging etc. Tout ce dont nous avons besoin pour déployer l'application est le daemon docker. Tout ce dont l'application a besoin est packagée dans l'image.

Compose vient ajouter une couche supplémentaire en orchestrant plusieurs images entre elles, permettant de lier des volumes persistants, des réseaux privés, etc.

## Implémentation initiale

Pour l'implémentation initiale, j'ai été avec la solution la plus minimale qui me permettra de *scaler* dans le futur. 

L'app Flask a tout d'abord été containerisé avec sa propre Dockerfile où j'installes les requis minimum, copie le code source et lance l'app.

Par la suite, j'ai ajouté un fichier compose.yaml à la racine du projet. Dans ce fichier, j'ajoute deux services: L'app python qui est sourcée depuis le chemin relatif au Dockerfile et une base de donnée psql. Afin que les données soient persistées, je pointe le volume de la psql vers un chemin précis sur mon poste. Dans un environnement de production, je pourrai pointer vers un volume externe qui se réplique périodiquement pour éviter les pertes de données.

## Considérations futures

Puisque l'app va grossir rapidement dans les premières semaines, je devrai trouver un moyen de faire la migration des tables automatiquement pour éviter de rouler du SQL manuellement à chaque ajout de colonne ou de table.