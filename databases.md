https://hub.docker.com/_/mysql

```
docker pull mysql
docker run --name shop-db -e MYSQL_ROOT_PASSWORD=1234 -d mysql:latest
```

```
docker run \
    -e MYSQL_ROOT_PASSWORD=1234 \
    -e MYSQL_DATABASE=CLIENT_DB \
    -e MYSQL_USER=dbuser \
    -e MYSQL_PASSWORD=1234 \
    -p 3306:3306 \
    -d \
    --name shop-db \
    mysql:latest \
    --character-set-server=utf8mb4 \
    --collation-server=utf8mb4_unicode_ci \
```

połączenie:
```
hostname: 127.0.0.1
username: root
password: 1234
default database: CLIENT_DB
```

na roocie (to docelowo będzie deployowane przy pomocy Liquibase - póki co manual :/ ):

```sql
CREATE SCHEMA CLIENT_DB;
CREATE SCHEMA MAGAZINE_DB;
CREATE SCHEMA TRANSACTIONS_DB;
```

żeby ponownie wstać mysql-a:
```
docker start shop-db
```