# TP 2 - Premiers pas sur Kubernetes

## Ma procédure

### Deployment de l'API Python

J'ai repris l'image Docker du TP1 et utilisé un Deployment avec 3 réplicas.

```yaml
# Version de l'API Kubernetes pour cet objet
apiVersion: apps/v1
# Un Deployment gère un ensemble de Pods identiques
kind: Deployment
metadata:
  # Nom du Deployment
  name: hello-api
spec:
  # Nombre de Pods à maintenir en permanence
  replicas: 3
  # Le Deployment retrouve ses Pods grâce à ce label
  selector:
    matchLabels:
      app: hello-api
  # Modèle utilisé pour créer chaque Pod
  template:
    metadata:
      # Label des Pods : doit correspondre au selector
      labels:
        app: hello-api
    spec:
      containers:
        # Nom du conteneur
        - name: hello-api
          # Image publiée sur Docker Hub au TP 1
          image: lucasrt6/python-api:1.0
          ports:
            # Port d'écoute de l'API (informatif)
            - containerPort: 8000
```

```bash
kubectl apply -f deployment.yaml
```

```
$ kubectl get pods
NAME                         READY   STATUS    RESTARTS   AGE
hello-api-76fcb58f46-6ths8   1/1     Running   0          22s
hello-api-76fcb58f46-mdvqn   1/1     Running   0          22s
hello-api-76fcb58f46-stb84   1/1     Running   0          23s
vscode-python-74536-0        1/1     Running   0          3m39s

$ kubectl get deployments
NAME        READY   UP-TO-DATE   AVAILABLE   AGE
hello-api   3/3     3            3            67s
```

Les trois pods de l'API sont en `Running`.

### Test de l'API

Sans Service, j'ai utilisé un port-forward :

```bash
kubectl port-forward deployment/hello-api 8000:8000
```

Dans un autre terminal :

```
$ curl http://localhost:8000/hello
"world"
```

Les logs montrent que seul le pod `hello-api-76fcb58f46-stb84` a reçu les requêtes. Le port-forward cible un seul pod même si on indique le Deployment.

### Suppression d'un pod

```
$ kubectl delete pod hello-api-76fcb58f46-6ths8
pod "hello-api-76fcb58f46-6ths8" deleted

$ kubectl get pods
NAME                         READY   STATUS    RESTARTS   AGE
hello-api-76fcb58f46-d7l76   1/1     Running   0          8s
hello-api-76fcb58f46-mdvqn   1/1     Running   0          3m49s
hello-api-76fcb58f46-stb84   1/1     Running   0          3m50s
vscode-python-74536-0        1/1     Running   0          7m6s
```

Un nouveau pod (`d7l76`) remplace celui que j'ai supprimé.

## Mes difficultés

J'ai eu du mal à comprendre la structure du YAML, en particulier le lien entre le selector et les labels, et le rôle du template. Je me suis aidé d'une IA pour écrire et comprendre le manifest.

Utilisation de l’IA pour la mise en forme du compte rendu.
