# TP 8 - Autoscaling avec le HPA

## Ma procédure

J'ai repris la release Helm `ma-release` du TP7, dans le namespace `user-lucasrt`.

### Resources, probes et RollingUpdate

Dans `backend-app/templates/deployment.yaml`, j'ai ajouté ce bloc au niveau du conteneur et retiré l'ancien bloc conditionnel de resources :

```yaml
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              cpu: 500m
              memory: 256Mi
```

```bash
helm upgrade ma-release ./backend-app
kubectl describe deploy ma-release-backend-app-backend | grep -A 6 -i "limits"
```

```
    Limits:
      cpu:     500m
      memory:  256Mi
    Requests:
      cpu:      100m
      memory:   128Mi
```

Les probes existaient déjà :

```yaml
          readinessProbe:
            tcpSocket:
              port: http
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            tcpSocket:
              port: http
            initialDelaySeconds: 15
            periodSeconds: 20
```

J'ai ajouté la stratégie dans le spec du Deployment :

```yaml
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
```

```bash
kubectl describe deploy ma-release-backend-app-backend | grep -i -A1 strategy
```

### Vérification du metrics-server et création du HPA

```bash
kubectl top pods
```

```
NAME                                              CPU(cores)   MEMORY(bytes)
ma-release-backend-app-backend-66785b57f5-45wtp   1m           21Mi
ma-release-backend-app-backend-66785b57f5-4jtcq   1m           21Mi
ma-release-postgresql-1                           8m           55Mi
...
```

Les métriques remontent bien : environ 1m de CPU par pod au repos, soit 1 % des 100m demandés.

Fichier `hpa.yaml`, placé en dehors du chart Helm :

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: backend-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: ma-release-backend-app-backend
  minReplicas: 3
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

```bash
kubectl apply -f hpa.yaml
kubectl get hpa
```

```
NAME          REFERENCE                                   TARGETS       MINPODS   MAXPODS   REPLICAS
backend-hpa   Deployment/ma-release-backend-app-backend   cpu: 1%/70%   3         10        3
```

Le HPA fait passer le backend de 2 à 3 réplicas dès le départ. Il vise 70 % de la request CPU (70m en moyenne) et peut monter jusqu'à 10 réplicas.

### Test de montée en charge

J'ai vérifié le port du Service avec `kubectl get svc` : c'est le port 5000 et non 8000.

```bash
kubectl run load-generator --image=busybox --restart=Never -- \
  /bin/sh -c "while true; do wget -q -O- http://ma-release-backend-app-backend:5000/; done"
```

```bash
kubectl get hpa backend-hpa --watch
kubectl get pods --watch
```

```
TARGETS         REPLICAS
cpu: 131%/70%   7
cpu: 84%/70%    7
cpu: 64%/70%    7
cpu: 59%/70%    7
cpu: 68%/70%    7
...
```

La CPU est montée à 131 % de la request. Le HPA a ajouté 4 pods, passant de 3 à 7 réplicas. Avec 7 pods, la CPU s'est stabilisée entre 51 et 68 %, sous la cible de 70 %.

### Arrêt de la charge

```bash
kubectl delete pod load-generator
```

```
AGE   TARGETS        REPLICAS
14m   cpu: 26%/70%   7
14m   cpu: 1%/70%    7
19m   cpu: 1%/70%    7
19m   cpu: 1%/70%    3
```

La CPU redescend à 1 %, mais le nombre de pods reste à 7 pendant environ 5 minutes. Ensuite, le HPA revient à 3 réplicas. Ce délai évite de supprimer les pods trop vite si la charge remonte.

## Mes difficultés

J'ai fait quelques erreurs d'indentation dans le YAML et je n'avais pas renseigné les bons noms dans le HPA. Une fois les vrais noms et le port 5000 renseignés, le test a fonctionné.

Utilisation de l’IA pour la mise en forme du compte rendu.
