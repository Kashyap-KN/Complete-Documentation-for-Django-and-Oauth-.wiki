# Documentaion for Setting up Django for production environment

##  Install Django

****Currently we are using `django version 1.9.5`****
```
pip install django==1.9.5
```

## Dependencies

****You will need to install basic dependencies****

****MySQL****
```
sudo apt-get install libssl-dev
sudo apt-get install mysql-server libmysqlclient-dev
```

****nferx_utils****

```
sudo pip install git+https://github.com/lumenbiomics/nferx_utils
```

****mango_cache****
```
sudo pip install git+https://github.com/lumenbiomics/mongo_cache

```
## Get the Code Base

****Download the codebase and extract it.****

```
unzip nferx-api-master.zip
```
****`or`****

****Clone the repo using****
```
git clone https://github.com/lumenbiomics/nferx-api.git
```

****Install all dependencies present in `requirements.txt`****

```
cd nferx-api/web/
sudo pip install -r requirements.txt

```
## Configuration

****Create mysql database if not exists:****
```
sudo mysqladmin -u <DB-USER> -p create <ARBITRARY-DB-NAME>
```
****Update `local_settings.py` with database details:****

Following lines need to be updated
```
DATABASES['default']['NAME']
DATABASES['default']['USER']
DATABASES['default']['PASSWORD']
```

****For Example****

```
DATABASES['default']['NAME'] = 'test_dev'
DATABASES['default']['USER'] = 'root'
DATABASES['default']['PASSWORD'] = '687>:"{L8w490r'
```
## Apply Migrations
```
cd /nferx-api/web
sudo python manage.py makemigrations
sudo python manage.py migrate
```
## Create a superuser
****Creates user to log in to the application.****
```
sudo python manage.py createsuperuser
```

****Run the server:****
```
sudo python manage.py runserver 0.0.0.0:8080
```

****Open in browser:****
http://localhost:8080

## Note:
****Update Admin details in Django settings to access Heatmap
In `local_settings.py` update ADMIN_USER and ADMIN_SECRET with
superuser username and secret key present in `http://localhost:<port>/settings` of application.
Following lines need to be updated****
```
ADMIN_USER
ADMIN_SECRET
```
## Configuration of application in supervisor
****Supervisor website home page link:**** http://supervisord.org/

****To install supervisor in our machine****
```
sudo apt-get install supervisor
```
****Configuring Supervisor****

Here we write config file of supervisor
```
cd /etc/supervisor/conf.d
touch setup_name.conf
```
****Sample config file of supervisor****
```bash
[program:setup_name]
command=uwsgi --socket 127.0.0.1:16657 --master --module web.wsgi --chdir /home/deepcompute/setup_name/project/web/ --env DJANGO_SETTINGS_MODULE=web.settings --processes 32 --threads 100 --max-requests=5000 --listen 65535 --vacuum -b 65535
redirect_stderr=true
autorestart=true
stopsignal=QUIT
```
****To start supervisor:****
```bash
sudo supervisorctl start
```
****To check supervisor status****
```bash
sudo supervisorctl status
```
## Configuration of application in Nginx
****Nginx homepage link : https://nginx.org/en/docs/****

****To install nginx in our machine****
```bash
sudo apt-get install nginx
```
****Configuring nginx****

Here we write config file of nginx
```bash
cd /etc/nginx/sites-enabled/
```
Sample config file of nginx
```bash
server {
    listen 80;
    server_name setup.com setup.com;
    return 301 https://setup.com$request_uri;
}

****setup example****
upstream django_setup_name {
    server 127.0.0.1:16657;
}

server {
    listen 443 ssl;
    charset utf-8;

    server_name setup_name.com;

    ssl_certificate /etc/nginx/ssl/setup.com.crt;
    ssl_certificate_key /etc/nginx/ssl/setup.com.key;

    client_max_body_size 75M;

    location /static {
        alias /var/www/setup_name_static;
    }

    location / {
        uwsgi_pass  django_setup_name;
        include     /etc/nginx/uwsgi_params;
        uwsgi_read_timeout 900s;
    }
}
```
****To start Nginx:****
```bash
sudo /etc/init.d/nginx start
```
****To check if nginx is running use command****
```
htop
```

****To restart Nginx****
```bash
sudo /etc/init.d/nginx restart
```

## Note:

****When adding any sensitive information like secret key or OAuth keys for social login , initialize the values in `settings.py` and then add the actual values in `local_settings.py` for security purposes. Also the `local_settings.py` must be kept only locally and should not be pushed to github repos.(Ref example below)****

****`settings.py`****
```
SOCIAL_AUTH_GOOGLE_OAUTH2_KEY = ""
SOCIAL_AUTH_GOOGLE_OAUTH2_SECRET = ""
```

****`local_settings.py`****
```
SOCIAL_AUTH_GOOGLE_OAUTH2_KEY  ='44fd4145a8d85fda4ff1'
SOCIAL_AUTH_GOOGLE_OAUTH2_SECRET = '2de7904bdefe32d315805d3b7daec7906cc0e9e7'
```

# Steps to update Django app

### Step1: 

Put hetzner django in maintainance mode by using Vishy's ansible script

### Step2: 

Connect to hetzner django server

### Step 3: 

Run 
`sudo git fetch --tags`

### Step 4:  

Run
`sudo git checkout <tag name>`

### Step 5: 

Apply migrations if there are any
```  
    cd /home/deepcompute/pre-staging/nferx-api/web/    
    sudo python manage.py makemigrations
    sudo python manage.py migrate
```
    
### Step 6: 

Restart supervisor

```
     sudo supervisorctl stop <supervisor-program-name>
     sudo supervisorctl start <supervisor-program-name>
```

### Step 7: 

Put hetzner django in ready mode by using Vishy's Ansible script

1. Repeat the same for ovh django EXCEPT step5


## Ansible script commands:

1. Clone the repository https://github.com/lumenbiomics/nferx_Devops

2. Check usage `./manage.sh`

3. Command prototype
```
./manage.sh -s <setup> -c cluster -u <mode> -a <code> -p <password>
```
4. Maintainance mode example command
```
./manage.sh -s dev -c hz -u maint -a api -p passwd
```
5. Ready mode example command
```
./manage.sh -s dev -c hz -u ready -a api -p passwd
```