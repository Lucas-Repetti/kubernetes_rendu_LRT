# TP 5 - Mises à jour

## Ma procédure

### Préparation

L'API du TP2 n'était plus disponible et Docker n'était pas installé sur Onyxia. J'ai donc reconstruit l'image v1 à partir du code Python du TP1 et utilisé kaniko dans le cluster pour la publier sur Docker Hub.

- Image de base : `python:3.12-slim`.
- ConfigMap `api-src-v1` avec le Dockerfile, main.py et requirements.txt.
- Job Kubernetes `build-api-v1` avec un init container pour copier les fichiers, puis kaniko pour construire et pousser l'image.
- Secret `dockerhub` pour l'authentification.
- Deployment de 3 réplicas, avec un Service hello-api (80 vers 8000).

J'ai testé la v1 (`lucasrt6/python-api-tp5:v1`) : `curl http://hello-api/hello` renvoie "world" et `curl -i http://hello-api/health` renvoie 404 Not Found.

### Exercice 1 : ajout des probes

J'ai ajouté la route /health dans main.py :

```python
@app.get("/health")
def health():
    return {"status": "ok"}
```

J'ai construit et publié `lucasrt6/python-api-tp5:v2` avec la ConfigMap `api-src-v2` et le Job `build-api-v2`. Le Job est passé en Complete et les logs de kaniko indiquent que l'image a été poussée. La v1 reste disponible séparément.

J'ai modifié la version de l'image et ajouté les deux probes dans le Deployment :

```yaml
    spec:
      containers:
      - name: hello-api
        image: lucasrt6/python-api-tp5:v2
        ports:
        - containerPort: 8000
        readinessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 5
          periodSeconds: 5
        livenessProbe:
          httpGet:
            path: /health
            port: 8000
          initialDelaySeconds: 10
          periodSeconds: 10
```

Le rollout s'est terminé avec `deployment "hello-api" successfully rolled out`. Les trois pods sont en `1/1 Running`. Avec `kubectl describe deploy hello-api`, je retrouve les deux probes et les délais configurés.

`curl http://hello-api/health` renvoie maintenant `{"status":"ok"}`.

Pour tester les échecs sans casser hello-api, j'ai créé deux Deployments dans `probe-tests.yaml` avec l'image v2 et une probe vers `/inexistant` (404).

| Test | Résultat |
|---|---|
| probe-readiness | Pod `0/1 Running`, RESTARTS à 0, Service sans endpoint prêt. Erreur : `Readiness probe failed: HTTP probe failed with statuscode: 404`. |
| probe-liveness | RESTARTS à 1 après 41 s, puis à 2 après 81 s. Erreur : `Container api failed liveness probe, will be restarted`. |

La readiness retire le pod du trafic s'il n'est pas prêt, sans le redémarrer. La liveness redémarre le conteneur si les tests échouent plusieurs fois. Son délai est plus long pour que l'application ait le temps de démarrer.

### Exercice 2 : RollingUpdate

Pas eu le temps de finir.

## Mes difficultés

J'ai surtout eu du mal à reconstruire l'image car Docker n'était pas disponible sur Onyxia. Je me suis aidé de l'IA pour me débloquer et c'est elle qui m'a conseillé d'utiliser Kaniko. J'ai eu quelques problèmes de configuration, mais j'ai finalement réussi à publier les deux versions de l'image.

Utilisation de l’IA pour la mise en forme du compte rendu.
