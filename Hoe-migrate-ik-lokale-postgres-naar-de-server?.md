   1) `sudo docker exec website-postgres pg_dump -U root -d mydb > ./backup_new.sql` (run dit command op **server**)
   2) `scp -P 2222 ./backup_new.sql celeste@gsr.ugent.be:`
   3) `sudo docker compose down` (run dit command **lokaal**)
   4) `sudo rm -R /home/jens/volumes/staging/postgresql/pgdata` (run dit command **lokaal**)
   5) `sudo docker compose up -d` (run dit command **lokaal**)
   6) `sudo docker exec website-postgres sh -c 'exec psql -U $POSTGRES_USER -d mydb' < /home/celeste/backup_new.sql` (run dit command **lokaal**)

**Obviously verander celeste met jou gebruiker, jens is hardcoded for now daar blijf je best af**