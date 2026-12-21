# TP 1 - Conteneurisation

## Ma procédure

### Exercice 1 : API Python

Dockerfile :

```dockerfile
FROM python:3.12-slim

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY src/ .

EXPOSE 8000

CMD ["uvicorn", "main:app", "--host", "0.0.0.0"]
```

- `FROM` : image de base avec Python.
- `COPY` : copie les dépendances puis le code.
- `RUN` : installe les dépendances.
- `EXPOSE` : indique le port de l'API.
- `CMD` : lance uvicorn au démarrage du conteneur.

```bash
docker build -t python-api .
docker run -d --name python-api -p 8000:8000 python-api
docker ps
```

Le conteneur était bien en cours d'exécution, sur le port 8000.

```
$ curl http://localhost:8000/hello
"world"
```

```
$ docker logs python-api
INFO:     Started server process [1]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     Uvicorn running on http://0.0.0.0:8000 (Press CTRL+C to quit)
INFO:     172.17.0.1:55276 - "GET /hello HTTP/1.1" 200 OK
```

J'ai ensuite envoyé l'image sur Docker Hub : [python-api](https://hub.docker.com/r/lucasrt6/python-api).

```bash
docker tag python-api lucasrt6/python-api:1.0
docker push lucasrt6/python-api:1.0
```

### Exercice 2 : API Java

Dockerfile multi-stage :

```dockerfile
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline
COPY src ./src
RUN mvn package

FROM eclipse-temurin:21-jre
COPY --from=build /app/target/java-api-1.0.0.jar app.jar
EXPOSE 8080
CMD ["java", "-jar", "app.jar"]
```

Le premier stage utilise Maven et le JDK pour télécharger les dépendances et compiler le projet. Le second récupère le jar et l'exécute avec le JRE.

```bash
docker build -t java-api .
docker run -d --name java-api -p 8080:8080 java-api
```

```
$ curl http://localhost:8080/hello
world
```

```
INFO 1 --- [main] o.s.b.w.embedded.tomcat.TomcatWebServer : Tomcat started on port 8080 (http) with context path ''
INFO 1 --- [main] com.example.Application : Started Application in 2.614 seconds
```

Tomcat écoute bien sur le port 8080.

Pour comparer les tailles, j'ai aussi utilisé un Dockerfile en un seul stage (`Dockerfile.single`) :

```dockerfile
FROM maven:3.9-eclipse-temurin-21
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline
COPY src ./src
RUN mvn package
EXPOSE 8080
CMD ["java", "-jar", "target/java-api-1.0.0.jar"]
```

```bash
docker build -f Dockerfile.single -t java-api:single .
docker images java-api
```

| Image | Disk usage | Content size |
|---|---:|---:|
| Multi-stage | 517 Mo | 140 Mo |
| Mono-stage | 996 Mo | 326 Mo |

L'image multi-stage est plus petite d'environ 48 % : elle ne garde que le JRE et le jar pour l'exécution.

J'ai publié l'image : [java-api](https://hub.docker.com/r/lucasrt6/java-api).

```bash
docker tag java-api lucasrt6/java-api:1.0
docker push lucasrt6/java-api:1.0
```

## Mes difficultés

Pour Python, j'ai eu du mal avec la syntaxe du Dockerfile, surtout `CMD` et le lancement d'uvicorn. J'ai utilisé la correction et un peu l'IA pour comprendre les instructions et les commandes Docker.

Pour Java, la difficulté était de comprendre le principe du multi-stage et de construire l'image mono-stage pour faire la comparaison.

Utilisation de l’IA pour la mise en forme du compte rendu.
