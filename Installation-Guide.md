### Install RabbitMQ Server
Reference: http://www.rabbitmq.com/download.html
* Install EPEL Package:

 `rpm -Uvh  http://download.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm`

* Install Erlang:

 `yum install erlang`

* Install rabbittmq server:

 `rpm --import http://www.rabbitmq.com/rabbitmq-signing-key-public.asc`   
 `yum install rabbitmq-server`, or for the latest version,   
 `yum install http://www.rabbitmq.com/releases/rabbitmq-server/v3.3.4/rabbitmq-server-3.3.4-1.noarch.rpm`

* To start the daemon by default when system boots, as an administrator run:

 `chkconfig rabbitmq-server on`

* To start/stop server:

 `/sbin/service rabbitmq-server start/stop/restart/status..etc`


##d* d

## Rabbitmq 
### Server