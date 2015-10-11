This page provides instructions on how to setup a Microsoft Visual Studio 2015 development environment on Windows 10 64-bit.

1. Make sure you have administrator rights on the machine.
1. Install Git
   * Download: http://git-scm.com/downloads
1. Download django-blast to a location of your choice, we will use `D:\` as an example in the following steps.
   * Right click on `D:\`, click on Git bash
   * Run `git clone https://github.com/hotdogee/django-blast.git`, this creates a new directory `D:\django-blast\` and downloads the application into it.
1. Install PostgreSQL server 9.4.x 64-bit
   * Download: http://www.enterprisedb.com/products-services-training/pgdownload
   * During installation you will needs to set a password for the `postgres` superuser, and a connection port (default: 5432) which will be needed in later steps.
   * Create a user and a database for django-blast, as an example, we will create a user `django`, a database `django_blast`, and grant all privileges on `django_blast` to `django` using the command line tool `psql`.
     * Start Menu -> All programs -> PostgreSQL 9.3 -> SQL Shell (psql)
     * Log in, accept the default values by pressing `enter`, and give it the password for `postgres`.
     * After logging in, you should see the command prompt `postgres=#`. Run the following three commands, and change 'myPassword' to something else:
     ```
CREATE USER django WITH PASSWORD 'myPassword'; 
CREATE DATABASE django_blast;
GRANT ALL PRIVILEGES ON DATABASE django_blast TO django;
\c django_blast
CREATE EXTENSION IF NOT EXISTS hstore;
```
   * Install psycopg2, the PostgreSQL database adapter for python
     * Download the correct version (psycopg2‑2.6.1‑cp27‑none‑win_amd64.whl) from: http://www.lfd.uci.edu/~gohlke/pythonlibs/#psycopg
     * Install psycopg2 in the virtualenv
   ```
D:\django-blast\virtualenv\py2.7\Scripts\activate
easy_install psycopg2‑2.6.1‑cp27‑none‑win_amd64.whl
```
     * Note: `pip install psycopg2` requires a correctly configured C compiler, since psycopg2 is a C extension module. Installing the compiled binary is much simpler.
1. Install Python 2.7.x 64-bit (Does not work with Python 3.x)
   * Download: https://www.python.org/ftp/python/2.7.10/python-2.7.10.amd64.msi
   * The default installation location is `C:\Python27`, if you do not use the default, modify all following steps accordingly.
   * Install pip
     * Download get-pip.py: https://bootstrap.pypa.io/get-pip.py
     * Run `C:\Python27\python get-pip.py`
     * `pip.exe` should now be in `C:\Python27\Scripts`
   * Make sure `C:\Python27` and `C:\Python27\Scripts` are in your PATH. There is a script included with python that automatically does this: `C:\Python27\Tools\Scripts\win_add2path.py`
   * Install `virtualenv`
     * `pip install virtualenv`
     * Learn more: http://docs.python-guide.org/en/latest/dev/virtualenvs/
   * Create a python 2.7 virtual environment under `D:\django-blast\virtualenv`
     * Note: if your path to `virtualenv` has spaces in it, you’ll need to `pip install win32api`
   ```
D:
cd D:\django-blast\virtualenv
virtualenv py2.7 --python=C:\Python27\python.exe
```
   * Install django-blast requirements.txt in the virtualenv
   ```
D:\django-blast\virtualenv\py2.7\Scripts\activate
pip install -r D:\django-blast\requirements.txt
```
1. Install Erlang/OTP 64-bit
   * This is required for RabbitMQ server
   * Download: http://www.erlang.org/download.html
1. Install RabbitMQ server
   * Download: http://www.rabbitmq.com/download.html
   * Start the RabbitMQ service after installation
     * http://technet.microsoft.com/en-us/library/cc736564(v=ws.10).aspx
1. Start a celery worker
   * celery workers pulls tasks from RabbitMQ and runs them
   * You can start a worker manually using: `celery -A i5k worker --loglevel=info`
   * Once you confirm the worker is running, you can schedule it to start automatically when Windows starts using the built in Task Scheduler so you don't have to manually start it every time the server reboots
     * http://windows.microsoft.com/en-us/windows/schedule-task
     * http://www.calazan.com/windows-tip-run-applications-in-the-background-using-task-scheduler/
1. Configure django-blast
   * Assuming you downloaded to `D:\`
   * Create a file `D:\django-blast\i5k\secret_key` and put some random characters in it, example: `n(bd1f1c%e8=_xad02x5qtfn%wg2pi492e$8_erx+d)!tpeoim`
   * Modify the file `D:\django-blast\i5k\settings.py`
     * Change `USE_PROD_SETTINGS = True`
   * Modify the file `D:\django-blast\i5k\settings_prod.py`
     * Change `ALLOWED_HOSTS` and `DATABASES`: https://docs.djangoproject.com/en/1.7/ref/settings/
   * Initialize the database and collect static files:
   ```
D:\django-blast\virtualenv\py2.7\Scripts\activate
python D:\django-blast\manage.py migrate
python D:\django-blast\manage.py collectstatic
```
   * Create a superuser account, we will use this account to log in to the website later
   ```
python D:\django-blast\manage.py createsuperuser
```
1. Test using django's built in web server
   * make sure we got everything working so far
   ```
python D:\django-blast\manage.py runserver
```
   * Check if the page `http://127.0.0.1:8000` loads, CTRL-BREAK to quit.
1. Install Apache 2.4 64-bit
   * Download the VS10 binaries: https://www.apachelounge.com/download/win64/
     * Current mod_wsgi binaries are linked against the VS10 binaries.
   * Unzip the Apache24 folder to C:\Apache24 (that is the ServerRoot in the config).
     * When you unzip to an other location, change ServerRoot in the httpd.conf, and change in httpd.conf the Documenroot, Directories, ScriptAlias, also when you use the extra folder config file(s) change to your location there.
   * Install as a service:
     * Run `C:\Apache24\bin\httpd.exe -k install`
   * Use ApacheMonitor to start/stop/restart the http server:
     * `C:\Apache24\bin\ApacheMonitor.exe`
1. Install mod_wsgi 3.5
   * Download the correct version (mod_wsgi‑3.5.ap24.win‑amd64‑py2.7.zip) from: http://www.lfd.uci.edu/~gohlke/pythonlibs/#mod_wsgi
   * Unzip `mod_wsgi.so` to `C:\Apache24\modules`
1. Configure the Apache web server
   * Add a line to the end of the file `C:\Apache24\conf\httpd.conf`:
   ```
Include conf/extra/httpd-django.conf
```
   * Create a new text file `C:\Apache24\conf\extra\httpd-django.conf`. An example configuration is given below, adjust the paths, review carefully, and tweak to your preferences and needs!
     * mod_wsgi configuration docs: https://code.google.com/p/modwsgi/wiki/ConfigurationDirectives
     * Apache 2.4 docs: http://httpd.apache.org/docs/2.4/en/
   ```
LoadModule filter_module modules/mod_filter.so
LoadModule deflate_module modules/mod_deflate.so
LoadModule headers_module modules/mod_headers.so
LoadModule wsgi_module modules/mod_wsgi.so

WSGIPythonPath G:/Django/django-blast;G:/Django/django-blast/virtualenv/py2.7/Lib/site-packages
WSGIScriptAlias / G:/Django/django-blast/i5k/wsgi.py

Alias /static/ G:/Django/django-blast/static/
Alias /media/ G:/Django/django-blast/media/
<Directory G:/Django/django-blast/static>
Require all granted
</Directory>
<Directory G:/Django/django-blast/media>
Require all granted
</Directory>
<Directory G:/Django/django-blast/i5k>
<Files wsgi.py>
Require all granted
</Files>
</Directory>
<Directory G:/Django/django-blast/media/>
	SetEnvIf Request_URI "^.*/([^/]*)$" FILENAME=$1
	Header set "Content-disposition" "attachment; filename=%{FILENAME}e"
	UnsetEnv FILENAME
</Directory>

# mod_deflate configuration
<IfModule mod_deflate.c>
	# Restrict compression to these MIME types
	AddOutputFilterByType DEFLATE text/plain
	AddOutputFilterByType DEFLATE text/html
	AddOutputFilterByType DEFLATE application/xhtml+xml
	AddOutputFilterByType DEFLATE text/xml
	AddOutputFilterByType DEFLATE application/xml
	AddOutputFilterByType DEFLATE application/x-javascript
	AddOutputFilterByType DEFLATE text/javascript
	AddOutputFilterByType DEFLATE text/css
	# Level of compression (Highest 9 - Lowest 1)
	DeflateCompressionLevel 9
	# Netscape 4.x has some problems.
	BrowserMatch ^Mozilla/4 gzip-only-text/html
	# Netscape 4.06-4.08 have some more problems
	BrowserMatch ^Mozilla/4\.0[678] no-gzip
	# MSIE masquerades as Netscape, but it is fine
	BrowserMatch \bMSI[E] !no-gzip !gzip-only-text/html
	<IfModule mod_headers.c>
	# Make sure proxies don't deliver the wrong content
	Header append Vary User-Agent env=!dont-vary
	</IfModule>
</IfModule>
```
   * Restart Apache using ApacheMonitor