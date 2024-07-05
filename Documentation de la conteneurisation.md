### Processus de contenurisation

Avec l’utilisation d’un `Dockerfile`, l’application est en mesure d’être convertie en conteneur Docker. En indiquant la version de python, `3.8-alpine`, et les commandes pour générer l’environnement du conteneur, celui-ci sera en mesure d’exécuter du code Python. Ensuite, il faut copier le contenu du répertoire dans le conteneur et exécuter la commande `pipenv run start`.

> Afin de minimiser le plus possible la taille des images générées, plusieurs dossiers et fichiers peuvent être ignorés. Par exemple, tous les tests ne sont pas copiés, car une fois exécutés, ils ne servent plus à rien au déroulement de l’application.

### Intégration continue du processus

Pour automatiser la construction et le déploiement des applications conteneurisées, l’utilisation d’un workflow GitHub est employée. Plusieurs actions sont utilisées comme `actions/checkout@v3`, `docker/metadata-action@v5` et `docker/build-push-action@v5`. Cette intégration continue est lancée à chaque fois qu’une pull request est fermée sur la branche `main`. En d’autres mots, dès qu’une mise à jour de la branche principale est faite, les images Docker sont mises à jour.

> Pour faciliter l’utilisation du versionnage, à chaque exécution du pipeline fait deux choses : le build `latest` est mis à jour avec la version courante, et une version spécifique avec le numéro ` 1.github.run_number` est créée. Ceci permet d’avoir les versions spécifiques ainsi que la dernière version automatiquement.
