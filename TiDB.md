# Install
```sh
$ git clone https://github.com/pingcap/tidb-docker-compose.git
$ cd tidb-docker-compose && docker-compose pull # Get the latest Docker images
$ docker-compose up -d
```

# Change root pwd
```sh
$ /usr/local/mariadb10/bin/mysql -h 127.0.0.1 -P 4000 -uroot

MySQL [(none)]> set password for 'root'@'%' = 'ga.*10'
```

# Add admin user
```sql
CREATE USER 'admin'@'%' IDENTIFIED BY 'supermxxx';
GRANT ALL PRIVILEGES ON openwms.* TO 'admin'@'%';
```