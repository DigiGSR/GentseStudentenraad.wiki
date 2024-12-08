## How to setup from nothing (use this if trying to get site running)

1) On GSR server run the following command with container id of mariadb `sudo docker exec <container_id> sh -c 'exec mysqldump --all-databases -uroot -p"$MYSQL_ROOT_PASSWORD"' > ~/dump.sql` (dont have to change $MYSQL_ROOT_PASSWORD just leave it be)
2) now copy the file to the dev computer `scp -P 2222 celeste@gsr.ugent.be:dump.sql . `
3) setup docker containers with following docker compose file
```
# Use postgres/example user/password credentials
version: '3.1'

services:
  mariadb:
    container_name: database
    ports:
      - 3306:3306
    environment:
      - MYSQL_ROOT_PASSWORD=pass
    image: 'mariadb:10.2'
  db:
    image: postgres
    restart: always
    environment:
      POSTGRES_DB: mydb
      POSTGRES_USER: root
      POSTGRES_PASSWORD: pass
    ports:
      - 5432:5432

```
4) now import database into the mariadb container (locally). Takes like 10 seconds, just wait.
```
sudo docker exec -i 80ee40b2896d sh -c 'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD"' < ~/all-databases.sql
```
5) clone the GSR repo (current link: https://github.com/ceselder/GentseStudentenraad)

6) use the following .env file
```
# Docker Compose
POSTGRES_PASSWORD=pass

# Prisma ORM
DATABASE_URL="postgresql://root:pass@localhost:5432/mydb?schema=public"
```
7) Change line 432 in migrate script to this (permissions are set up a bit differently on GSR server, but for local env this works just fine)
![image](https://github.com/user-attachments/assets/660ee48d-d0a6-4248-ab3d-e1ba69f38ee4)

8) Run the following commands:
```
$ npm i
$ npx prisma migrate dev
$ npx prisma generate
$ npm run migrate
$ npm run dev
```

9) verify db is populated correctly with `npx prisma studio`