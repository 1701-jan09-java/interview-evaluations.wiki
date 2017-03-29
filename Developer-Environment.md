# How to set up your developer environment

## Fork

Fork the [Interview Evaluations repo](https://github.com/1701-jan09-java/interview-evaluations)

## Clone
```
git clone https://github.com/YOUR-USERNAME/interview-evaluations.git
```

## Create upstream remote
```
git remote add upstream https://github.com/1701-jan09-java/interview-evaluations.git
```

## Download Docker

* [Docker for Mac](https://docs.docker.com/docker-for-mac/install/)
* [Docker for Windows](https://docs.docker.com/docker-for-windows/install/)

## Spin up environment
```
make up
```

## Rebuild Interview Evaluations API *(during development)*
```
make
```

## Shut down environment
```
make down
```

See [Makefile wiki](https://github.com/1701-jan09-java/interview-evaluations/wiki/Makefile) for more information about how to use our Makefile.
