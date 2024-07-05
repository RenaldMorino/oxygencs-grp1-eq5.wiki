### Travail fait avant le laboratoire 2

Avant le laboratoire 2, le principe d’avoir un fichier d’environnement avait déjà été adopté par l’équipe. Pour ce qui est du `GITHUB_TOKEN` ou du `DATABASE_PASSWORD`, deux variables nécessaires au fonctionnement de l’application `metrics-e24-grp1-eq5`. Dans le ­­­`README` de ce répertoire, leur utilisation est documentée.

### Différentes variables d'environnement

L’URL de l’API est construite comme ceci : `HOST/api/hvac/TOKEN/action/TICKS`

#### `HOST`: The host of the sensor hub and HVAC system.

Cette variable représente une habitation dans le contexte de l’application, elle correspond à l’adresse de l’API des requêtes de l’application.
Ceci est une adresse IP.

#### `TOKEN`: The token for authenticating requests.

Cette variable représente une pièce spécifique dans l’habitation, elle correspond à un objet spécifique dans la base de données de l’API. En d’autres mots, c’est l’ID d’une pièce.
Ceci est une chaîne de caractères.

#### `T_MAX`: maximum allowed temperature.

Cette variable représente la température maximale de l’habitation. Lorsqu’un senseur envoie des données au hub, celui-ci vérifie que la température lue ne dépasse pas `T_MAX`. Si elle la dépasse, le hub fait partir l’air climatisé.
Ceci est un nombre.

#### `T_MIN`: The minimum allowed temperature.

Cette variable représente la température minimale de l’habitation. Lorsqu’un senseur envoie des données au hub, celui-ci vérifie que la température lue ne dépasse pas `T_MIN`. Si la température courante est égale ou plus basse, le hub fait partir le chauffage.
Ceci est un nombre.

#### `DATABASE_URL`: The database connection URL.

Cette variable est l’adresse pour écrire les données dans une base de données privée. Elle devrait être formatée de cette façon : `postgresql : //username:mdp@host : port/db_name`.

> L’utilisation de variables d’environnement permet non seulement de rendre les clés et les données sensibles de l’application sécuritaires, mais elles permettent aussi d’utiliser la même application pour plusieurs systèmes. Dans notre cas, plusieurs habitations différentes.
