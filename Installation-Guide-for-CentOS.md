(Tested in CentOS 6.5)

* [Package Installation] (/hotdogee/django-blast/wiki/Installation-Guide-for-CentOS#package-installation)
 * [Install RabbitMQ Server] (/hotdogee/django-blast/wiki/Installation-Guide-for-CentOS#install-rabbitmq-server)
 * [Install mod_wsgi module for Apache HTTP Server] (/hotdogee/django-blast/wiki/Installation-Guide-for-CentOS#install-mod_wsgi-module-for-apache-http-server)
 * [Install python packages] (/hotdogee/django-blast/wiki/Installation-Guide-for-CentOS#install-python-packages)
* [Application Deployment] (/hotdogee/django-blast/wiki/Installation-Guide-for-CentOS#application-deployment)
 * [Copy Files and Run] (/hotdogee/django-blast/wiki/Installation-Guide-for-CentOS#copy-files-and-run)
 * [Enable the Dequeuing Process] (/hotdogee/django-blast/wiki/Installation-Guide-for-CentOS#enable-the-dequeuing-process)
 * [Apache Configuration] (/hotdogee/django-blast/wiki/Installation-Guide-for-CentOS#apache-configuration)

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

### Install python packages:
Reference: <https://docs.djangoproject.com/en/1.6/intro/install/>
* Make sure python is installed and install pip:

 `yum install python-pip`

* Install Django:

 `pip install Django`

* To test if Django is installed, run the following to show it's version:

 `python -c "import django; print(django.get_version())"`

* Install necessary packages:

 `pip install pika poster pytz celery django-suit`

## Application Deployment
### Copy Files and Run
* Create a directory named i5k, and put all files under django-blast/ into it.
* `cd /path/to/i5k`, make sure the permission of `db.sqlite3` is 666
* `python manage.py runserver`, and see if <http://localhost:8000/blast/> shows   
**(ATTENTION: The blast queries made in this page won't be processed until the dequeuing process is enabled.)**

### Enable the Dequeuing Process
 Reference: <http://docs.celeryproject.org/en/latest/tutorials/daemonizing.html>

* Set environment variable and project path in Celery daemon files

 In `/path/to/i5k/celeryd`, modify `export BLASTDB="/path/to/blastdb/"` with your BLAST DB file path.  
 In `/path/to/i5k/celeryd.sysconfig`, modify `CELERYD_CHDIR="/path/to/i5k"` with correct project path. Then

 `cp /path/to/i5k/celeryd /etc/init.d/`  
 `cp /path/to/i5k/celeryd.sysconfig /etc/sysconfig/celeryd`

* Run the dequeuing process by: 

 `/etc/init.d/celeryd start`
 (usage: /etc/init.d/celeryd {start|stop|restart|status})
 
 **To start the dequeuing process when system boots, you may want to add celeryd in chkconfig by `chkconfig --add celeryd`**

* To clear expired query results periodically, in `/path/to/i5k/clear_files.sh`, modify `find /path/to/i5k/media/` with correct project path. and run: 

 `cp /path/to/i5k/clear_files.sh /etc/cron.daily/`

* The BLAST query results will be stored in `/path/to/i5k/media/[task_id]/`

### Apache Configuration
Reference: <https://docs.djangoproject.com/en/1.6/howto/deployment/wsgi/modwsgi/>
* Replace `/path/to/` with your real path storing the files, and modify the port you want to listen (default 8088) and python version (default 2.6) in `i5k.conf`. Then 

 `cp /path/to/i5k.conf /etc/httpd/conf.d/` 

* To restart Apache HTTP Server by `apachectl restart`, and see if <http://localhost:8088/blast/> shows 

* If errors of "permission denied" or "connection error" show in httpd log, check the following: 
 1. Make sure Apache can read/write/execute `/path/to/i5k` and `/path/to/i5k/media`
 2. Try to disable SELinux by setting `SELINUX=disabled` in `/etc/sysconfig/selinux`