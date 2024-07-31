## Secrets

Les secrets utilisés par le cluster Kubernetes sont les mêmes que les variables d’environnement privées. En d’autres mots, le `TOKEN` et la `DATABASE_URL`. Il n’est pas sécuritaire de publier ces valeurs sur le répertoire Git, alors celui-ci contient un fichier `infra\secrets.yaml`.

### Pour l’adapter à votre solution

- Avoir installé l’outil `kubectl`
- S’assurer que le contexte et que le fichier de configuration `kubeconfig.yaml` soit le bon
- Modifier les valeurs du fichier `infra\secrets.yaml` avec les valeurs encryptées en `base64` de vos variables d’environnement
- Dans un terminal, naviguer vers `/infra`, puis exécuter la commande suivante : `kubectl apply -f .\secrets.yaml`

Si tout est fait à la perfection, en faisant la commande suivante : `kubectl get secrets`, votre cluster Kubernetes devrait contenir un secret avec vos valeurs.
Une nouvelle ressource de type `secret` devrait avoir été rajoutée dans le cluster. ![k9s secrets screenshot](image.png)

## Config Map

Les "Config Maps" sont utilisées comme fichiers de configuration qui n'ont pas besoin d'êtres privés. Ce sont comme les secrets, mais pas secret. Dans notre cas, nous avons trois valeur qui servent à configurer notre application. Il y a le `host`, la `t_min` et la `t_max`.

### Pour l'adapter à votre solution

Comme pour l'étape des secrets, voici les étapes:

- Avoir installé l’outil `kubectl`
- S’assurer que le contexte et que le fichier de configuration `kubeconfig.yaml` soit le bon
- Modifier les valeurs du fichier `infra\configMap.yaml` avec les valeurs de vos variables d’environnement
- Dans un terminal, naviguer vers `/infra`, puis exécuter la commande suivante : `kubectl apply -f .\configMap.yaml`

Si tout est fait à la perfection, en faisant la commande suivante : `kubectl get configmap`, votre cluster Kubernetes devrait contenir une nouvelle `config map` avec vos valeurs.
![k9s config map added](image-1.png)

## Deployment

Le déploiement de l'application OxygenCS n'est pas compliqué, il n'y à qu'une réplique qui redémarre en cas de problème. Celle-ci contient un pod avec un conteneur qui exécute l'application.

De cette manière, l'application peut fonctionner 24/7 sur le cluster Kubernetes fournis.

Le déploiement utilise les `secrets` ainsi que la `config map` décris précedemment.

### Pour l'adapter à votre système

Vous n'avez rien besoin de faire! Tout est déjà configuré et est prêt à être utilisé avec vos fichiers de configuration.

Il ne faut que faire ceci: 
- Dans un terminal, naviguer vers `/infra`, puis exécuter la commande suivante : `kubectl apply -f .\deployment.yaml`