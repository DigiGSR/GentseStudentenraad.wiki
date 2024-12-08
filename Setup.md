## How to setup from nothing (use this if trying to get site running)

**DISCLAIMER:** **Zorg dat je SSH toegang hebt naar GSR server** (contact GSR hiervoor als je hier werkt lol)
**Dit is ook als je de site werkend wil laten krijgen met een gemigreerde versie van de mariadb server van de oude site, de nieuwe databanken zijn eigenlijk al mature en hebben veel nieuwe data erin, dus moet dit eigenlijk updaten, maar iets van documentatie is beter dan niets van documentatie**.

1) Op GSR server run de volgende command: `sudo docker exec database sh -c 'exec mysqldump --all-databases -uroot -p"$MYSQL_ROOT_PASSWORD"' > ~/dump.sql` (dont have to change $MYSQL_ROOT_PASSWORD just leave it be)

2) Kopieer bestand van server naar local met volgend command op local `scp -P 2222 celeste@gsr.ugent.be:dump.sql . ` (Obviously verander gebruiker van celeste naar jou user)

3) maak een map met een docker-compose.yaml met volgende contents:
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

4) run de docker container met "sudo docker compose up -d"

5) Import databank naar de lokale mariadb server (run dit lokaal). Duurt 10 secondjes, gewoon wachten.
```
sudo docker exec -i 80ee40b2896d sh -c 'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD"' < ~/all-databases.sql
```
5) clone the GSR repo (current link: https://github.com/DigiGSR/GentseStudentenraad)

6) gebruik deze .env file voor de repo (maak .env, zet deze contents erin)
```
# Docker Compose
POSTGRES_PASSWORD=pass

# Prisma ORM
DATABASE_URL="postgresql://root:pass@localhost:5432/mydb?schema=public"
```
7) Verander lijn 432 in migratie script (migrate/index.ts) naar dit (permissions are set up a bit differently on GSR server, but for local env this works just fine)

![image](https://github.com/user-attachments/assets/660ee48d-d0a6-4248-ab3d-e1ba69f38ee4)

8) Run deze commands:
```
$ npm i
$ npx prisma migrate dev
$ npx prisma generate
$ npm run migrate
$ npm run dev
```

9) Check nu met `npx prisma studio` of de databank juist gepopulate is