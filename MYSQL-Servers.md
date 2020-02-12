## Context

Galera combines U1 and U2, while mysqldump and scp provides a backup that is sent to U3.


## U1: Galera

IP: 10.0.5.10

Installed Packages:
Mariadb (MYSQL) with Galera

Galera Config

![Galera Config](https://i.imgur.com/ykSbIiN.png)

## U2: Galera
IP: 10.0.5.11

Installed Packages:
Mariadb (MYSQL) with Galera

Galera Config

![Galera Config](https://i.imgur.com/FkRivn1.png)

## U3: Backup Server
IP: 10.0.5.12

Installed Packages:
Mariadb (MYSQL)
