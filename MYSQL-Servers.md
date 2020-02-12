## Context

Galera combines U1 and U2, while mysqldump and scp provides a backup that is sent to U3. Keepalive between U1 and U2 allows a single IP between both servers, incase one goes down.


## U1: Galera

IP: 10.0.5.10

Installed Packages:
Mariadb (MYSQL) with Galera, Keepalived

Galera Config

![Galera Config](https://i.imgur.com/ykSbIiN.png)

Keepalived Config

![](https://i.imgur.com/VyEJZT1.png)

## U2: Galera
IP: 10.0.5.11

Installed Packages:
Mariadb (MYSQL) with Galera, Keepalived

Galera Config

![Galera Config](https://i.imgur.com/FkRivn1.png)

Keepalived Config

![](https://i.imgur.com/gFdcbkT.png)

## U3: Backup Server
IP: 10.0.5.12

Installed Packages:
Mariadb (MYSQL)
