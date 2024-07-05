### Processus de connexion

À l’aide de la variable d’environnement `DATABASE_URL`, il est possible de déchiffrer toutes les informations nécessaires pour établir la connexion entre l’application et la base de données. L’utilisation de la librairie `psycopg2′, nous créons un lien à la base de données à l’ouverture de l’application et nous la terminons à la fermeture de l’application.

### Données sauvegardées

#### Données

La température instantanée qu’un senseur reçoit est sauvegardée dans la base de données dès qu’il est reçu par le système. Il indique l’instant que la mesure a été prise ainsi que la température reçue.

#### Logs

Il y a aussi l’insertion de logs lorsqu’une action est appliquée. Par exemple, quand la température est montée, car il fait trop froid, ou qu’elle est descendue, car il fait trop chaud, l’application enregistre cet évènement de cette façon dans la base de données : `Action taken: {action} due to temperature: {temperature}`.

### Erreurs

Dans tous les cas, s’il y a des erreurs lors des processus (connexion, sauvegardes, etc.), les erreurs sont affichées dans la console de l’application avec un message significatif.
