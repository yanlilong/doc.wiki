mysql upgrade
1.start mysql container

create a backup of mysql 5.7

`docker exec container-name sh -c 'exec mysqldump --all-databases -uroot -proot' > all-databases.sql`
2. old version stop

3. new version start

4. check logging