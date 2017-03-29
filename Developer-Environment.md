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
* Windows 10 Professional: [Docker for Windows](https://docs.docker.com/docker-for-windows/install/)
* Windows 10 Home, Windows 7, 8: [Docker Toolbox for Windows](https://docs.docker.com/toolbox/toolbox_install_windows/)

## Windows: Install make

* [GNU Make for Windows](http://www.equation.com/servlet/equation.cmd?fa=make)
* Copy make.exe to a directory on `$PATH`, e.g. ~/bin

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
