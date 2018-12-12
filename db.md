TiDB
```sh
/usr/local/mariadb10/bin/mysql -h 127.0.0.1 -P4000 -uroot

set password for 'root'@'%' = 'ga.*10'
```


```sql
CREATE USER 'admin'@'%' IDENTIFIED BY 'superxxx';
GRANT ALL PRIVILEGES ON openwms.* TO 'admin'@'%';
```