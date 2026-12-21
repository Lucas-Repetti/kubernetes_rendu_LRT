# TP 7 - Helm et CloudNativePG

## Ma procédure

TP réalisé sur SSP Cloud, dans le namespace `user-lucasrt`.

### Exercice 1 : prise en main

```bash
helm version
helm repo add cnpg https://cloudnative-pg.github.io/charts
helm repo update
helm search repo cnpg
helm show values cnpg/cluster
```

`cnpg/cloudnative-pg` est le chart de l'opérateur et `cnpg/cluster` sert à créer un cluster PostgreSQL géré par cet opérateur.

Principaux paramètres du chart :
- cluster.instances : nombre d’instances (3 par défaut).
- cluster.storage.size : taille du stockage (8Gi par défaut).
- cluster.initdb : configuration de la base de données et de son propriétaire.

### Exercice 2 : chart du backend

```bash
helm create backend-app
cd backend-app/templates
rm -rf hpa.yaml serviceaccount.yaml ingress.yaml httproute.yaml tests/
```

J'ai gardé uniquement les templates du Deployment et du Service, ainsi que `_helpers.tpl` et `NOTES.txt`.

`Chart.yaml` :

```yaml
apiVersion: v2
name: backend-app
description: Chart Helm pour le backend de l'application 3-tier
type: application
version: 0.1.0
appVersion: "1.1"
```

Dans `values.yaml`, j'ai changé l'image pour `hugosmn5/backend-3-tier:1.1`, ajouté le port du conteneur (5000), mis le port du Service à 5000 et ajouté `env.DB: reviews`. Les requests et limits étaient à 100m de CPU et 128Mi de mémoire.

Dans les templates, j'ai utilisé les valeurs Helm pour l'image, les ports, les réplicas et les variables d'environnement. Le Deployment et le Service portent le nom `ma-release-backend-app-backend` et le label `app.kubernetes.io/component: backend`.

```bash
cd ~/work
helm lint ./backend-app
helm template ma-release ./backend-app
helm install ma-release ./backend-app
kubectl get deployments,svc,pods
kubectl logs deployment/ma-release-backend-app-backend --previous
```

Le lint passe sans erreur, le Service et le Deployment sont créés, mais le pod reste en `CrashLoopBackOff` :

```
  File "app.py", line 6, in <module>
      DB_USER = os.environ["DB_USER"]
  KeyError: 'DB_USER'
```

La variable DB_USER manque car PostgreSQL n'est pas encore intégré.

### Exercice 3 : ajout de PostgreSQL

J'ai nettoyé les anciennes ressources PostgreSQL :

```bash
kubectl delete statefulset postgres --ignore-not-found
kubectl delete service postgres postgres-headless --ignore-not-found
```

```bash
helm search repo cnpg/cluster     # CHART VERSION : 0.9.0
```

J'ai mis à jour `Chart.yaml` (version 0.2.0) pour ajouter la dépendance :

```yaml
apiVersion: v2
name: backend-app
description: Chart Helm pour le backend de l'application 3-tier
type: application
version: 0.2.0
appVersion: "1.1"

dependencies:
  - name: cluster
    version: "0.9.0"
    repository: "https://cloudnative-pg.github.io/charts"
    alias: postgresql
```

```bash
helm dependency update ./backend-app
```

Le fichier `Chart.lock` et le chart `cluster-0.9.0.tgz` sont créés.

Dans `values.yaml` :

```yaml
postgresql:
  cluster:
    instances: 1
    storage:
      size: "1Gi"
    initdb:
      database: reviews
      owner: admin
```

J'ai choisi une seule instance PostgreSQL, 1Gi de stockage, la base `reviews` et l'utilisateur `admin`.

Dans le template du Deployment, en plus de DB :

```yaml
            - name: DB_HOST
              value: "{{ .Release.Name }}-postgresql-rw"
            - name: DB_USER
              valueFrom:
                secretKeyRef:
                  name: {{ .Release.Name }}-postgresql-app
                  key: username
            - name: DB_PASS
              valueFrom:
                secretKeyRef:
                  name: {{ .Release.Name }}-postgresql-app
                  key: password
```

Le backend utilise le Service `ma-release-postgresql-rw` et récupère les identifiants dans le Secret créé par CNPG.

```bash
helm lint ./backend-app
helm template ma-release ./backend-app | grep -E "kind: Cluster|name: ma-release-postgresql|DB_HOST" -A1
helm upgrade ma-release ./backend-app
kubectl rollout status deployment/ma-release-backend-app-backend
kubectl get deployments,clusters.postgresql.cnpg.io,svc,pods
kubectl describe cluster ma-release-postgresql
kubectl get secrets | grep postgresql
kubectl logs deployment/ma-release-backend-app-backend
```

Ressources observées :

- Cluster `ma-release-postgresql` et pod `ma-release-postgresql-1` (PostgreSQL 16).
- Services `ma-release-postgresql-rw` pour le primaire, `-r` pour la lecture et `-ro` pour les réplicas.
- Secret applicatif `ma-release-postgresql-app` avec les clés username et password.

Au bout d'environ 1 min 30, le Cluster était en `Cluster in healthy state`, le backend en `1/1 Running` et ses logs indiquaient qu'il écoutait sur le port 5000. Le backend a redémarré une fois avant que la base soit prête.

### Exercice 4 : mise à jour et rollback

Dans `values.yaml`, j'ai passé le nombre de réplicas à 2 :

```bash
sed -i 's/^replicaCount: 1/replicaCount: 2/' backend-app/values.yaml
helm upgrade ma-release ./backend-app
kubectl get pods -l app.kubernetes.io/component=backend
helm history ma-release
```

Un deuxième pod est créé (même ReplicaSet) et Helm passe à la révision 3.

```bash
helm rollback ma-release 2
kubectl get pods -l app.kubernetes.io/component=backend
helm history ma-release
```

Le rollback remet le backend à 1 réplica et crée la révision 4.

```
REVISION  STATUS      CHART              DESCRIPTION
1         superseded  backend-app-0.1.0  Install complete
2         superseded  backend-app-0.2.0  Upgrade complete
3         superseded  backend-app-0.2.0  Upgrade complete
4         deployed    backend-app-0.2.0  Rollback to 2
```

J'ai ensuite créé `values-prod.yaml` :

```yaml
replicaCount: 3
```

```bash
helm upgrade ma-release ./backend-app -f values-prod.yaml
kubectl get pods -l app.kubernetes.io/component=backend
kubectl get clusters.postgresql.cnpg.io
helm history ma-release
```

Résultat : 3 pods backend, PostgreSQL toujours à 1 instance et révision 5 déployée.

### Nettoyage

```bash
helm uninstall ma-release
kubectl get all
kubectl get pvc
kubectl delete pvc ma-release-postgresql-1 --ignore-not-found
```

## Mes difficultés

J'ai perdu un peu de temps avec le chemin du chart et les fichiers de configuration Helm. J'avais supprimé certaines valeurs qui étaient encore utilisées, il a donc fallu corriger les fichiers. J'ai aussi dû attendre que PostgreSQL et le nouveau backend démarrent pour vérifier que tout fonctionnait.

Utilisation de l’IA pour la mise en forme du compte rendu.
