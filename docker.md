Każdy microservice będzie wystawiał docker container. Start całego środowiska dobrze jest zrobić przez docker compose up

**client microservice**:
z poziomu customer/ :
```
docker build -f Dockerfile -t customer-microservice:latest .
docker run -p 8080:8080 -d --name customer customer-microservice
```
logi:
```
docker logs customer -f
```