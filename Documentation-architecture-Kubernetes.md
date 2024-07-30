## Secrets

Les secrets utilisés par le cluster Kubernetes sont les mêmes que les variables d’environnement privées. En d’autres mots, le `TOKEN` et la `DATABASE_URL`. Il n’est pas sécuritaire de publier ces valeurs sur le répertoire Git, alors celui-ci contient un fichier `infra\secrets.yaml`.

### Pour l’adapter à votre solution

- Avoir installé l’outil `kubectl`
- S’assurer que le contexte et que le fichier de configuration `kubeconfig.yaml` soit le bon
- Modifier les valeurs du fichier `infra\secrets.yaml` avec les valeurs encryptées en `base64` de vos variables d’environnement
- Dans un terminal, naviguer vers `/infra`, puis exécuter la commande suivante : `kubectl apply -f .\secrets.yaml`

Si tout est fait à la perfection, en faisant la commande suivante : `kubectl get secrets`, votre cluster Kubernetes devrait contenir un secret avec vos valeurs.
Une nouvelle ressource de type `secret` devrait avoir été rajoutée dans le cluster. ![k9s secrets screenshot](image.png)