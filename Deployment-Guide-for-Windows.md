Tested on Windows 7, 8, 8.1

1. Make sure you have administrator rights on the machine.
2. Install Git
   * Download: http://git-scm.com/downloads
3. Download django-blast to a location of your choice, we will use D:\ as an example in the following steps.
   * Right click on D:\, click on Git bash.
   * Run `git clone https://github.com/hotdogee/django-blast.git`
4. Install Python 2.7.8 (Will not work with Python 3.x)
   * Download: https://www.python.org/downloads/
5. Install PostgreSQL server
   * Download: http://www.postgresql.org/download/windows/
   * During installation you will needs to set a password for the `postgres` superuser.
   * Create a user and a database for django-blast, as an example, we will create a user `django`, a database `django-blast`, and grant all privileges on `django-blast` to `django` using the command line tool `psql`.
     * Click all programs -> PostgreSQL 9.3 -> SQL Shell (psql)
     * Log in, accept the default values by pressing `enter`, and give it the password for `postgres` which was set during installation.
     * After logging in, you should see the command prompt `postgres=#`. Run the following three commands:
 ```
create user django; 
create database django-blast;
grant all on database django-blast to django;
```
5. Install Erlang/OTP
   * Download: http://www.erlang.org/download.html
6. Install RabbitMQ server
   * Download: http://www.rabbitmq.com/download.html