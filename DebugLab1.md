# Debug Lab 1 - Le Service qui perd des requêtes

## Ma procédure

J'ai appliqué le fichier `debug-lab-service.yaml` avec deux Deployments (Alpha et Beta, 2 réplicas chacun) et le Service `api-service` (port 80, targetPort 5678).

```bash
kubectl apply -f debug-lab-service.yaml
kubectl get pods
```

Les quatre pods sont en `Running`. Depuis un pod de test, j'ai lancé plusieurs requêtes :

```
~ $ curl http://api-service
curl: (7) Failed to connect to api-service:80 after 225 ms: Could not connect to server
~ $ curl http://api-service
Reponse du deploiement Alpha
~ $ curl http://api-service
curl: (7) Failed to connect to api-service:80 after 12 ms: Could not connect to server
~ $ curl http://api-service
Reponse du deploiement Alpha
~ $ curl http://api-service
curl: (7) Failed to connect to api-service:80 after 1 ms: Could not connect to server
```

Environ une requête sur deux échoue, et seul Alpha répond. J'ai donc comparé les logs des deux Deployments :

```bash
kubectl get pods
kubectl logs api-alpha-fd845d97b-7kc6s
kubectl logs api-beta-5df6b7557d-gfxdh
```

```
# api-alpha
2026/11/23 13:14:44 [INFO] server is listening on :5678
2026/11/23 13:17:40 api-service 10.233.127.207:36722 "GET / HTTP/1.1" 200 29 "curl/8.5.0" 17.465µs

# api-beta
2026/11/23 13:14:44 [INFO] server is listening on :8080
```

Le problème vient de Beta, qui écoute sur le port 8080 alors que le Service envoie les requêtes sur 5678.

J'ai modifié les arguments du conteneur Beta :

```diff
-            - "-listen=:8080"
+            - "-listen=:5678"
```

```bash
kubectl apply -f debug-lab-service.yaml
kubectl get pods
```

```
~ $ curl http://api-service
Reponse du deploiement Beta
```

Après la correction, les requêtes aboutissent et les deux Deployments répondent.


## Mes difficultés

J'ai eu du mal à trouver le problème car tous les pods étaient en Running.

Utilisation de l’IA pour la mise en forme du compte rendu.
