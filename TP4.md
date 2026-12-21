# TP 4 - Gestion de la persistance

## Ma procédure

### Exercice 1 : PostgreSQL et la persistance

**Objectif :** garder les données de PostgreSQL même si son pod est supprimé.

J'ai créé une table avec la valeur 42 dans la base du TP3, puis supprimé le pod.

```bash
kubectl exec deploy/postgres -- psql -U admin -d reviews -c "CREATE TABLE test_persistance(id int); INSERT INTO test_persistance VALUES (42);"
kubectl delete pod postgres-845796f4b9-kn2rg
kubectl exec deploy/postgres -- psql -U admin -d reviews -c "SELECT * FROM test_persistance;"
```

Le résultat est `ERROR: relation "test_persistance" does not exist` : la table n'existait plus dans le nouveau pod.

J'ai donc remplacé le Deployment par un StatefulSet avec un PVC et un Service headless pour identifier les pods. J'ai gardé le Service postgres pour que le backend puisse toujours accéder à la base.

J'ai refait le test en supprimant le pod `postgres-0`.

```bash
kubectl exec postgres-0 -- psql -U admin -d reviews -c "CREATE TABLE test_persistance(id int); INSERT INTO test_persistance VALUES (42);"
kubectl delete pod postgres-0
kubectl exec postgres-0 -- psql -U admin -d reviews -c "SELECT * FROM test_persistance;"
kubectl get pvc
```

Cette fois, la valeur 42 est toujours présente. Le pod garde le même nom et retrouve son PVC.

**Analyse :** le StatefulSet permet d'avoir un pod avec une identité stable. C'est le PVC qui permet de conserver ses données après sa suppression.

### Exercice 2 : lecture seule et emptyDir

**Objectif :** empêcher l'écriture dans les fichiers du conteneur, sauf dans un dossier temporaire.

J'ai utilisé une image Python qui écrit dans `/tmp` au démarrage et ajouté :

```yaml
securityContext:
  readOnlyRootFilesystem: true
```

Les pods se retrouvaient en erreur (`Read-only file system`) car l'application ne pouvait plus écrire dans /tmp.

J'ai ajouté un volume emptyDir monté sur /tmp. Après ça, les trois pods fonctionnaient.

- Je pouvais créer un fichier dans /tmp, mais pas dans /etc.
- Après avoir supprimé un pod, les fichiers temporaires ont disparu.

**Analyse :** la lecture seule permet de mieux protéger le conteneur. L'emptyDir sert aux fichiers temporaires : il survit au redémarrage du conteneur mais pas à la suppression du pod, contrairement au PVC utilisé pour PostgreSQL.

## Mes difficultés

Mon environnement avait été remis à zéro, donc j'ai dû refaire une bonne partie du TP3. J'ai aussi eu un problème de port sur le frontend, que j'ai corrigé en mettant 5000 dans le manifest. J'ai eu du mal à trouver la bonne classe de stockage, mais j'ai pu la retrouver dans la configuration de VSCode. J'ai également dû reprendre quelques fichiers YAML mal indentés.

Utilisation de l’IA pour la mise en forme du compte rendu.
