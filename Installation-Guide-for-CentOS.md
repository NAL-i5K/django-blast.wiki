(Tested in CentOS 6.5)
In CentOS 6.5, Python2.7, Django1.7rc2 and mod_wsgi compiled by Python2.7+ needed by this project are not officially supported and have to be manually installed.

* [Package Installation] (/hotdogee/django-blast/wiki/Installation-Guide-for-CentOS#package-installation)

 * [Install RabbitMQ Server] (/hotdogee/django-blast/wiki/Installation-Guide-for-CentOS#install-rabbitmq-server)
 * [Install mod_wsgi module for Apache HTTP Server] (/hotdogee/django-blast/wiki/Installation-Guide-for-CentOS#install-mod_wsgi-module-for-apache-http-server)
 * [Install python packages] (/hotdogee/django-blast/wiki/Installation-Guide-for-CentOS#install-python-packages)

* [Application Deployment] (/hotdogee/django-blast/wiki/Installation-Guide-for-CentOS#application-deployment)

 * [Copy Files and Run] (/hotdogee/django-blast/wiki/Installation-Guide-for-CentOS#copy-files-and-run)
 * [Enable the Dequeuing Process] (/hotdogee/django-blast/wiki/Installation-Guide-for-CentOS#enable-the-dequeuing-process)
 * [Apache Configuration] (/hotdogee/django-blast/wiki/Installation-Guide-for-CentOS#apache-configuration)

***

## Install and Run on Development Environment
### Install RabbitMQ Server
Reference: <http://www.rabbitmq.com/download.html>
* Install EPEL package    
 `rpm -Uvh  http://download.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm`

* Install Erlang:    
 `yum install erlang`

* Install RabbittMQ server:    
 `yum install rabbitmq-server`
  
* To start the daemon by default when system boots, as an administrator run:    
 `chkconfig rabbitmq-server on`

* To start/stop server:    
 `/sbin/service rabbitmq-server start/stop/restart/status..etc`

### Install Python 2.7.8 and PIP Packages    
Reference: <http://toomuchdata.com/2014/02/16/how-to-install-python-on-centos/>
* Install necessary packages:    
 `yum groupinstall "Development tools"`    
 `yum install zlib-devel bzip2-devel openssl-devel ncurses-devel sqlite-devel readline-devel tk-devel gdbm-devel db4-devel libpcap-devel xz-devel`    

* Add `/usr/local/lib` in `/etc/ld.so.conf`, and run `ldconfig`
 
* Install python 2.7.8 from source:        
 `wget http://www.python.org/ftp/python/2.7.8/Python-2.7.8.tar.xz`    
 `xz -d Python-2.7.8.tar.xz`    
 `tar -xvf Python-2.7.8.tar`    
 `cd Python-2.7.8`    
 `./configure --prefix=/usr/local --enable-unicode=ucs4 --enable-shared LDFLAGS="-Wl,-rpath /usr/local/lib"`    
 `make`    
 `make altinstall`    

* Install pip and put other pip packages in a separated virtualenv:        
 `wget https://bitbucket.org/pypa/setuptools/raw/bootstrap/ez_setup.py`    
 `python2.7 ez_setup.py`
 `wget https://raw.github.com/pypa/pip/master/contrib/get-pip.py`    
 `python2.7 get-pip.py`    
 `pip2.7 install virtualenv`    

 Put files under `django-blast`in your project path, such `path/to/i5k/`. Switch to `/path/to/i5k/virtualenv` and run:    
`/usr/local/bin/virtualenv django1.7 --python=/usr/local/bin/python2.7`    
 Activate virtualenv by `source django1.7/bin/activate`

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

 `pip install -r requirements.txt`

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




RabbitMQ
Python 2.7.8
http://toomuchdata.com/2014/02/16/how-to-install-python-on-centos/

install python 2.7.8

xxx yum -y update
yum -y groupinstall "Development tools"
yum -y install zlib-devel bzip2-devel openssl-devel ncurses-devel sqlite-devel readline-devel tk-devel gdbm-devel db4-devel libpcap-devel xz-devel

/etc/ld.so.conf
include ld.so.conf.d/*.conf
/usr/local/lib
ldconfig

wget http://www.python.org/ftp/python/2.7.8/Python-2.7.8.tar.xz
xz -d Python-2.7.8.tar.xz
tar -xvf Python-2.7.8.tar
cd Python-2.7.8
./configure --prefix=/usr/local --enable-unicode=ucs4 --enable-shared LDFLAGS="-Wl,-rpath /usr/local/lib"
make
make altinstall

xxx cd /usr/local/lib/python2.7/config/
xxx ln -s ../../libpython2.7.so .
xxx export LD_LIBRARY_PATH=/usr/local/lib
xxx :/usr/local/bin/python2.7
xxx

PIP
wget https://bitbucket.org/pypa/setuptools/raw/bootstrap/ez_setup.py
python2.7 ez_setup.py

wget https://raw.github.com/pypa/pip/master/contrib/get-pip.py
python2.7 get-pip.py

cd /usr/local/django-blast/Python2.7.8/bin
pip2.7 install virtualenv

clone and put to right dir

VIRTUAL ENV
mkdir /usr/local/django-blast/virtualenv
cd /usr/local/django/virtualenv
/usr/local/bin/virtualenv django1.7 --python=/usr/local/bin/python2.7
xxx /usr/local/bin/virtualenv py2.7 --python=/usr/local/bin/python2.7
source django1.7/bin/activate

PIP PACKAGES
pip2.7 install https://www.djangoproject.com/download/1.7c2/tarball/
pip2.7 install -r requirements.txt

celeryd blastdb-path
settings.py USE_VIRTUALENV, VIRTURALENV_ROOT
celeryd.sysconfig
/etc/init.d/celeryd start
python2.7 manage.py migrate
(python2.7 manage.py createsuperuser)
python2.7 manage.py runserver
 
selinux=disabled
APACHE
yum install httpd-devel
httpd stop
wget https://github.com/GrahamDumpleton/mod_wsgi/archive/4.2.7.tar.gz
tar -zxf 4.2.7.tar.gz 
cd mod_wsgi-4.2.7/
./configure --with-apxs=/usr/sbin/apxs --with-python=/usr/local/i5k/virturalenv/django1.7/bin/python2.7
make
make install-->/usr/lib64/httpd/modules/mod_wsgi.so
i5k.conf, disable original LoadModule
LoadModule wsgi_module /usr/lib64/httpd/modules/mod_wsgi.so


xxx WSGIPythonHome /usr/local/django-blast/virtualenv/py2.7
xxx export LD_RUN_PATH=/usr/lib64/httpd/modules