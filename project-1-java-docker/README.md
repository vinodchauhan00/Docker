# Project 1: Java App Dockerize

Simple Java HTTP server ko Docker me chalaya, issues debug kiye, aur image optimize ki.

## Run
docker build -t java-app:v1 .
docker run -d -p 8080:8080 --name myapp java-app:v1
curl http://localhost:8080

## Optimized (multi-stage)
docker build -f Dockerfile.v2 -t java-app:v2 .

## Issues & Fixes

| Issue | Symptom | Reason | Fix |
|---|---|---|---|
| Port not mapped | curl fail | -p flag nahi lagaya | -p 8080:8080 |
| Port already allocated | docker run error | Port pehle se use me | docker ps, stop ya naya port |
| Container exit | Exited (1) | Galat CMD | docker logs se check, CMD fix |
| Bind address | Empty reply | App 127.0.0.1 pe bind | 0.0.0.0 pe bind |
| Code change no effect | Purana output | Image immutable | Rebuild + naya container |
| Java version mismatch | UnsupportedClassVersionError | Build/run JDK alag | Dono stage me same version |
| Big image | 400MB+ | JDK final image me | Multi-stage + JRE |

## Image size
v1: ___ MB  |  v2: ___ MB