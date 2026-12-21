# TP 3 - Exposition

## Ma procédure

### Exercice 1 : Service

Manifest `service.yaml` :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: hello-api
spec:
  selector:
    app: hello-api
  ports:
    - port: 80
      targetPort: 8000
```

```bash
kubectl apply -f service.yaml
```

```
$ kubectl get service hello-api
NAME        TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
hello-api   ClusterIP   10.233.62.199   <none>        80/TCP    13s

$ kubectl get endpoints hello-api
NAME        ENDPOINTS                                                     AGE
hello-api   10.233.112.167:8000,10.233.127.105:8000,10.233.127.186:8000   24s
```

Le Service de type ClusterIP donne une adresse stable aux trois pods. Il sélectionne les pods ayant le label `app: hello-api` et redirige le port 80 vers le port 8000.

Depuis mon terminal VSCode :

```
$ curl http://hello-api/hello
"world"
```

```
$ kubectl logs -l app=hello-api --prefix
[pod/hello-api-76fcb58f46-d7l76/hello-api] INFO:  10.233.127.207:35842 - "GET /hello HTTP/1.1" 200 OK
[pod/hello-api-76fcb58f46-mdvqn/hello-api] INFO:  10.233.127.207:45604 - "GET /hello HTTP/1.1" 200 OK
[pod/hello-api-76fcb58f46-stb84/hello-api] INFO:  10.233.127.207:35840 - "GET /hello HTTP/1.1" 200 OK
(extrait)
```

Les trois pods reçoivent des requêtes, contrairement au port-forward du TP2.

### Exercice 2 : Ingress

Manifest `ingress.yaml` :

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: hello-api
spec:
  rules:
    - host: lucasrt6-hello-api.lab.sspcloud.fr
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: hello-api
                port:
                  number: 80
```

```bash
kubectl apply -f ingress.yaml
```

```
$ kubectl get ingress
NAME                     CLASS    HOSTS                                       ADDRESS   PORTS     AGE
hello-api                <none>   lucasrt6-hello-api.lab.sspcloud.fr                    80        7s
vscode-python-74536-ui   onyxia   user-lucasrt-74536-0.user.lab.sspcloud.fr             80, 443   22h
```

Test depuis mon poste :

```
C:\Users\lucas> curl http://lucasrt6-hello-api.lab.sspcloud.fr/hello
Moved Permanently

C:\Users\lucas> curl https://lucasrt6-hello-api.lab.sspcloud.fr/hello
"world"
```

Le HTTP est redirigé vers HTTPS et l'API répond bien depuis l'extérieur du cluster.

### Exercice 3 : Application 3 tiers

J'ai déployé PostgreSQL, le backend puis le frontend. Chacun a son Deployment et son Service. Seul le frontend est exposé par un Ingress.

**PostgreSQL - postgres.yaml**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
  labels:
    app: postgres
spec:
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      containers:
      - name: postgres
        image: postgres:13
        ports:
        - containerPort: 5432
        env:
        - name: POSTGRES_USER
          value: "admin"
        - name: POSTGRES_PASSWORD
          value: "password"
        - name: POSTGRES_DB
          value: "reviews"
---
apiVersion: v1
kind: Service
metadata:
  name: postgres
spec:
  selector:
    app: postgres
  ports:
    - protocol: TCP
      port: 5432
      targetPort: 5432
  type: ClusterIP
```

```
$ kubectl logs deployment/postgres
CREATE DATABASE
...
LOG:  listening on IPv4 address "0.0.0.0", port 5432
LOG:  database system is ready to accept connections
```

```
$ kubectl get service postgres
NAME       TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
postgres   ClusterIP   10.233.26.29   <none>        5432/TCP   11s

$ kubectl get endpoints postgres
NAME       ENDPOINTS             AGE
postgres   10.233.106.158:5432   18s
```

**Backend - backend.yaml**

J'ai vérifié le port d'écoute du backend :

```
$ kubectl exec deployment/backend -- cat /proc/net/tcp
  sl  local_address rem_address   st ...
   0: 00000000:1388 00000000:0000 0A ...

$ printf '%d\n' 0x1388
5000
```

Le port est donc 5000.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend
  labels:
    app: backend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: backend
        image: hugosmn5/backend-3-tier:1.1
        ports:
        - containerPort: 5000
        env:
        - name: DB_USER
          value: "admin"
        - name: DB_PASS
          value: "password"
        - name: DB
          value: "reviews"
        - name: DB_HOST
          value: "postgres"
---
apiVersion: v1
kind: Service
metadata:
  name: backend
spec:
  selector:
    app: backend
  ports:
    - protocol: TCP
      port: 5000
      targetPort: 5000
  type: ClusterIP
```

```
$ kubectl get service backend
NAME      TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
backend   ClusterIP   10.233.12.235   <none>        5000/TCP   6s

$ kubectl get endpoints backend
NAME      ENDPOINTS             AGE
backend   10.233.106.163:5000   11s

$ curl http://backend:5000/
<title>404 Not Found</title>
```

La réponse 404 indique que le Service atteint bien Flask, mais que l'API n'a pas de route `/`.

**Frontend - frontend.yaml**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  labels:
    app: frontend
spec:
  replicas: 1
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
      - name: frontend
        image: hugosmn5/frontend-3-tier:1.1
        ports:
        - containerPort: 5000
---
apiVersion: v1
kind: Service
metadata:
  name: frontend
spec:
  selector:
    app: frontend
  ports:
    - protocol: TCP
      port: 80
      targetPort: 5000
  type: ClusterIP
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: frontend
spec:
  rules:
  - host: lucasrt6-frontend.lab.sspcloud.fr
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: frontend
            port:
              number: 80
```

```
$ kubectl get service frontend
NAME       TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
frontend   ClusterIP   10.233.24.127   <none>        80/TCP    7s

$ kubectl get endpoints frontend
NAME       ENDPOINTS             AGE
frontend   10.233.106.251:5000   13s
```

Depuis le cluster, `curl http://frontend/` renvoie la page du formulaire (Submit Review, Read Reviews).

```
$ kubectl get pods
NAME                         READY   STATUS    RESTARTS   AGE
backend-fb5668454-wgdp8      1/1     Running   0          3m47s
frontend-f85bd6d8b-vd29p     1/1     Running   0          5s
postgres-845796f4b9-kn2rg    1/1     Running   0          13m
```

Lien du frontend : https://lucasrt6-frontend.lab.sspcloud.fr. Ça marche, on peut maintenant publier un avis et le voir s'afficher.

## Mes difficultés

J'ai eu du mal à trouver le port du backend et du frontend. J'ai aussi dû faire attention aux noms des Services pour que les trois parties de l'application puissent communiquer.

Utilisation de l’IA pour la mise en forme du compte rendu.
