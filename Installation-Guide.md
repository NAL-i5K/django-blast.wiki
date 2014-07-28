* [Package Installation] (/hotdogee/django-blast/wiki/Installation-Guide#package-installation)
 * [Install RabbitMQ Server] (/hotdogee/django-blast/wiki/Installation-Guide#install-rabbitmq-server)
 * [Install mod_wsgi module for Apache HTTP Server] (/hotdogee/django-blast/wiki/Installation-Guide#install-mod_wsgi-module-for-apache-http-server)
 * [Install Django] (/hotdogee/django-blast/wiki/Installation-Guide#install-django)
* [Application Deployment] (/hotdogee/django-blast/wiki/Installation-Guide#application-deployment)
 * [Copy Files and Run] (/hotdogee/django-blast/wiki/Installation-Guide#copy-files-and-run)
 * [Enable the Dequeuing Process] (/hotdogee/django-blast/wiki/Installation-Guide#enable-the-dequeuing-process)
 * [Apache Configuration] (/hotdogee/django-blast/wiki/Installation-Guide#apache-configuration)

***

## Package Installation
### Install RabbitMQ Server
Reference: <http://www.rabbitmq.com/download.html>
* Install EPEL package:

 `rpm -Uvh  http://download.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm`

* Install Erlang:

 `yum install erlang`

* Install RabbittMQ server:

 `yum install rabbitmq-server`
   
 or for the latest version,

 `rpm --import http://www.rabbitmq.com/rabbitmq-signing-key-public.asc`   
 `yum install http://www.rabbitmq.com/releases/rabbitmq-server/v3.3.4/rabbitmq-server-3.3.4-1.noarch.rpm`

* To start the daemon by default when system boots, as an administrator run:

 `chkconfig rabbitmq-server on`

* To start/stop server:

 `/sbin/service rabbitmq-server start/stop/restart/status..etc`

### Install mod_wsgi module for Apache HTTP Server
* Make sure Apache HTTP Server is installed, and then:

 `yum install mod_wsgi`

* To restart Apache HTTP Server:

 `apachectl restart`

* To verify if the module is loaded, run:

 `httpd -M | grep "wsgi"`

### Install Django
* Install pip:

 `yum install python-pip`

* Install Django:

 `pip install Django`

* To test if Django is installed, run the following to show it's version:

 `python -c "import django; print(django.get_version())"`

* Install necessary packages:

 `pip install pika poster pytz requests psycopg2`

## Application Deployment
### Copy Files and Run
* Create a directory named i5k, and put all files into it.
* `cd /path/to/i5k`, make sure the permission of `db.sqlite3` is 666
* `python manage.py runserver`, and see if <http://localhost:8000/newblast/> shows   
**(ATTENTION: The blast queries made in this page won't be processed until the dequeuing process is enabled.)**

### Enable the Dequeuing Process
* Before running the dequeuing process, set environment variable BLASTDB to the location of your BLAST db files by `export BLASTDB="/path/to/blastdb/"`. Also, modify `/path/to/i5k/i5k-db.sh` with:

 `export BLASTDB="/path/to/blastdb/"`, and then   
 `cp /path/to/i5k/i5k-db.sh /etc/profile.d/`

* Run the dequeuing process by: 

 `cd /path/to/i5k/rabbitmq`   
 `python consumer.py &` (by default it invokes 3 dequeuing threads)   
 (**To start the dequeuing process when system boots, add these 2 lines to /etc/rc.d/rc.local**)

* To clear expired query results periodically, run: 

 `cp /path/to/i5k/rabbitmq/clear_files.sh /etc/cron.daily/`

* The processed results will be stored in `/path/to/i5k/media/[task_id]/`, and the processing log is in `/path/to/i5k/rabbitmq/consumer.log`

### Apache Configuration
* Reference: <https://docs.djangoproject.com/en/1.6/howto/deployment/wsgi/modwsgi/>
* Create `/etc/httpd/conf.d/i5k.conf` with the following settings: 

        # Ensure that Apache listens on port 80
        Listen 8088 
        # Listen for virtual host requests on all IP addresses
        NameVirtualHost *:8088 
        WSGISocketPrefix /var/run/wsgi
        <VirtualHost *:8088>
            WSGIDaemonProcess i5k python-path=/path/to/i5k:/usr/lib/python2.6/site-packages
            WSGIProcessGroup i5k
            WSGIScriptAlias / /path/to/i5k/i5k/wsgi.py
            Alias /static/ /path/to/i5k/static/
            Alias /media/ /path/to/i5k/media/
            <Directory /path/to/i5k>
                <IfVersion < 2.3 >
                    Order allow,deny
                    Allow from all
                </IfVersion>
                <IfVersion >= 2.3>
                    Require all granted
                </IfVersion>
            </Directory>
        </VirtualHost>

* To restart Apache HTTP Server by `apachectl restart`, and see if <http://localhost:8088/newblast/> shows 

* If errors of "permission denied" or "connection error" show in httpd log, check the following: 
 1. Make sure Apache can read/write/execute `/path/to/i5k directory`
 2. Try to disable SELinux by setting `SELINUX=disabled` in `/etc/sysconfig/selinux`