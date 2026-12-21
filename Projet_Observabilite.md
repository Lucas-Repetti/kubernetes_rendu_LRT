# Projet observabilité - Logs avec Loki et Alloy

## Objectif

Centraliser les logs des pods du cluster k3s pour pouvoir les consulter dans Grafana et retrouver plus facilement les erreurs.

## Ma procédure

### Installation

**Objectif :** récupérer les logs des différents nœuds et les regrouper au même endroit.

Dans le namespace `groupe-observability`, j'ai installé Loki et Alloy avec Helm.

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm repo update
helm upgrade --install loki grafana/loki -n groupe-observability -f values-loki.yaml
helm upgrade --install alloy grafana/alloy -n groupe-observability -f values-alloy.yaml
```

- Loki stocke les logs avec un volume persistant.
- Alloy est déployé sur chaque nœud grâce à un DaemonSet. Il récupère les logs des pods et les envoie à Loki.

**Analyse :** Alloy s'occupe de la collecte, Loki du stockage. Chaque Alloy ne lit que les pods de son nœud, ce qui évite les doublons.

### Vérification et consultation

**Objectif :** vérifier que Loki reçoit les logs et pouvoir les retrouver dans Grafana.

J'ai utilisé un port-forward pour accéder à Loki et vérifier quels namespaces et nœuds remontaient leurs logs.

```bash
kubectl port-forward -n groupe-observability svc/loki 3100:3100
```

Dans un autre terminal :

```bash
curl http://localhost:3100/loki/api/v1/label/namespace/values
curl http://localhost:3100/loki/api/v1/label/node/values
```

Résultat : Loki recevait les logs de 8 namespaces et 7 nœuds.

Pour accéder à Grafana :

```bash
kubectl port-forward -n groupe-observability svc/prometheus-grafana 3000:80
```

Dans Grafana, Loki est la source de données à ajouter (`http://loki.groupe-observability.svc.cluster.local:3100`). On peut ensuite filtrer les logs d'un groupe, par exemple avec cette requête LogQL :

```logql
{namespace="groupe-chaos"}
```

**Analyse :** on peut consulter au même endroit les logs de plusieurs applications et les filtrer par namespace ou par nœud. Cela facilite le diagnostic lorsqu'une application rencontre un problème.

## Difficultés rencontrées

Au départ, je n'étais pas connecté au bon réseau Tailscale, donc k3s n'arrivait pas à joindre le cluster. J'ai dû reconnecter la machine au réseau du projet et relancer k3s.

J'ai ensuite eu un problème de communication entre les pods sur un des nœuds. La route Tailscale n'était probablement pas approuvée. J'ai donc placé Loki sur l'autre nœud du groupe.

Une ancienne installation de Loki et Alloy posait aussi problème. J'ai désinstallé les deux releases avant de les réinstaller dans le bon namespace.
