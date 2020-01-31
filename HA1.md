HA1:

IP: 10.0.6.5

Gateway: 10.0.6.1

Applications:

HaProxy: Load Balancer service

Round robin configured to Web01 (10.0.5.100) and Web02 (10.0.5.200), with priority to Web01.

When Web01 fails, switches to Web02.

Listens on: 10.0.6.7 (Virtual IP)

KeepAlive: Redundancy service

Configured between HA1 and HA2 to transfer a Virtual IP between the servers.

Virtual IP: 10.0.6.7

HA1 is master with priority 101. 

Script to check haproxy service using killall will check if service is down.

2 other scripts:

notify_master: if becoming master again, start HaProxy

notify_backup: if becoming backup, stop HaProxy



