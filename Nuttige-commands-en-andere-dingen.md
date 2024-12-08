## Iemand admin maken (oude site)
Heb deze query gebruikt: this might be useful to someone ever, here it is.

*  databanken tonen
```
sudo docker exec b531ed7fb475 sh -c 'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "SHOW DATABASES;"'
```
* list all users
```
sudo docker exec b531ed7fb475 sh -c "exec mysql -uroot -p\"\$MYSQL_ROOT_PASSWORD\" -e 'SELECT * FROM \`stuff-prod\`.user;'"
```
* maak user admin voor een site (CARE: DB NAAM MOET 2 KEER VERANDERD WORDEN):
```
sudo docker exec b531ed7fb475 sh -c "exec mysql -uroot -p\"\$MYSQL_ROOT_PASSWORD\" -e 'SET @user_id := (SELECT id FROM \`stuveco-prod\`.user WHERE email = \"emily.deschamphelaere@UGent.be\"); INSERT INTO \`stuveco-prod\`.roles_users (user_id, role_id) VALUES (@user_id, 1);'"
```