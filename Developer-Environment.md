# How to set up your developer environment

## Set up local development database

### Install Postgres

###### Mac

Install Homebrew

```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Download & run postgres

```
brew install postgres
brew services start postgres
```

A postgres user is created and it's the same as the user on your computer. No password needed.

```
whoami
```

###### Windows
[Postgres Downloads](https://www.postgresql.org/download/)

More help - [Postgres Installation Wiki](https://wiki.postgresql.org/wiki/Detailed_installation_guides)

Take note of installation directory (Windows), Admin username and password.

### Create and fill evaluations database

Download and run shell script

Windows - (Link coming soon)

Linux/Mac - (Link coming soon)

### Set environment variables to connect to database

Script will prompt to set system environment variables

Alternatively, set these environment variables for the interview evaluations project in your IDE:

INTEVAL_USER: evaluations

INTEVAL_PASSWORD: p4ssw0rd

INTEVAL_URL: jdbc:postgresql://localhost:5432/evaluations

# For the impatient

### From command line

```
mvn clean package -DskipTests=true && java -jar target/*.jar
```

### From IDE
* It's a Maven project, so it should easily import into any IDE
* We're using Spring Boot, so run the `main` method of `com.revature.InterviewEvaluationsApplication`

# For the curious - Build & Run Docker container

### Maven package

```
mvn clean package -DskipTests=true
```

### Build Docker image

```
docker build -t revature/interview-evaluations:0.1 .
```

### Run Docker container
* `--rm` removes container when it exits *(optional)*
* `-d` run container in background *(optional)*
* `-p 8080:8080` maps [**host port**]:[**container port**]
* `revature/interview-evaluations:0.1` is the [**image name**]:[**tag**]

```
docker run --rm -d -p 8080:8080 revature/interview-evaluations:0.1
```

If above failed, then run the following.  It passes in environment variables for the Postgres connection.
* Note you have to supply values for url, user, and pass.

```
docker run --rm -d -p 8080:8080 \
-e INTEVAL_URL=<someUrl> \
-e INTEVAL_USER=<someUser> \
-e INTEVAL_PASS=<somePass> \
revature/interview-evaluations:0.1
```

### List running containers

```
docker ps
```

### Make sure app is working

visit `http://localhost:8080/swagger-ui.html` to see swagger documentation
