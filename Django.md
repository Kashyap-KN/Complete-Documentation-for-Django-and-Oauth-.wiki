# Documentaion for Setting up Django for production environment

## Install Dependencies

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

****Example of `local_settings.py`****

```
from settings import DATABASES
DATABASES['default']['ENGINE'] = 'django.db.backends.mysql'
DATABASES['default']['NAME'] = 'test_dev'
DATABASES['default']['USER'] = 'root'
DATABASES['default']['PASSWORD'] = ''
DATABASES['default']['OPTIONS'] = {"init_command": "SET GLOBAL max_connections = 100000"}

MONGO_CACHE = '' # Mongo cache URL

# TODO Need to update based on your environment
ADMIN_USER = '<ADMIN>' # Superuser of the application
ADMIN_SECRET = '<ADMIN-SECRET>' # Get this from <http://localhost:<port>>/settings

STATIC_ROOT = '/var/www/nferx_static_dev' # Static file location for nginx configuration

# version number for css/js files
REVISION_NUMBER = "v2"

# Github auth url
GITHUB_AUTH = '<GITHUB-AUTH>'

##Social auth
SOCIAL_AUTH_GOOGLE_OAUTH2_KEY = ''
SOCIAL_AUTH_GOOGLE_OAUTH2_SECRET = ''

SOCIAL_AUTH_LINKED_OAUTH2_KEY = ""
SOCIAL_AUTH_LINKED_OAUTH2_SECRET = ""

# mongo db
MONGO_HOST = ""
MONGO_PORT = ""
MONGO_USERNAME = ""
MONGO_PASSWORD = ""
MONGO_AUTH_SOURCE = ""
MONGO_AUTH_MECHANISM = ""

MONGO_BIONCO_DB = ""
MONGO_FAERS_COLLECTIONS = ""

MONGO_CACHE = ""
MONGO_URL = "mongodb://nfer:udemandain@mongo2.servers.nferx.com:27017"
FAERS_MONGO_INDEX = ""

GENAPP_SRC = '/home/deepcompute/dev/nferxweb/html/base/static/genapp/genapp.js'
APP_BASE_DIR = '/home/deepcompute/dev/nferxweb/html/'
MONGO_CACHE = "mongodb://nfer:udemandain@mongo2.servers.nferx.com:27017"
ADMIN_USER = "root"
ADMIN_SECRET = ""
SKIP_DATA_VERSION_CHECK = False
CLIQUEMAP_SERVER = 'http://n3-r7.w2v.servers.nferx.com:9091'
GITHUB_AUTH = ""
ALLOWED_HOSTS = ['staging.nferx.com', "new-staging.nferx.com", 'staging1.nferx.com', '.nferx.com']
DEBUG = False
GET_VOCAB_MATCH_URL = 'http://nferdedupe.deepcompute.com:6789/rpc/json'
ACCESS_ID = ""
ACCESS_KEY = ""
DOC2COLLECTION_FUNC_URL = 'https://doc2collection.nferx.com'
ENTITY_DISTRIBUTION_PATH = 'nferx/entity_distribution/v8_entity_nn_results.csv'
FIND_ENTITIES_URL = 'http://nferdedupe.deepcompute.com:9876'
OPBEAT = {
    'ORGANIZATION_ID': '',
    'APP_ID': '',
    'SECRET_TOKEN': '',
}
STOPWORDS_COLLECTION_ID = "root-stopwords"
ADJACENCY_VERSION_URL = 'api/v1/adjgen/adjacency_gen'
DEFAULT_DRUG_COLLECTION = "root-fda-approved-drugs"
DOC2COLLECTION_FUNC_URL = 'https://doc2collection.nferx.com'
ENTITY_DISTRIBUTION_COLLECTION = 'entity_distribution_v8'
CACHES = {
    'default': {
        'BACKEND': 'redis_cache.RedisCache',
        'LOCATION': '/var/run/redis/redis.sock',
        'OPTIONS': {
            'PASSWORD': ''
            },
        'TIMEOUT': None
    },  
}   
SESSION_ENGINE = 'django.contrib.sessions.backends.cached_db'
    
#TODO Need to add multiple redis urls
HP_TCOL_SERVICE = ["http://hz-devgw.nferx.com"]

HP_GATEWAY = ["http://hz-devgw.nferx.com"]
HP_TEMPORAL_SERVICE = ["http://hz-devgw.nferx.com"]
HP_TCOL_HOST_PREFIX = "dev"

W2V_SERVERS = {}  
SLICES = {}

ADAGRAM_SERVERS = [
    "http://n9-r1.w2v.servers.nferx.com:10001",
    "http://n9-r2.w2v.servers.nferx.com:10001"
]   
ADJACENCY_LIVE_SERVERS = {
    "corpus": ["https://dev-adj-service.nferx.com"]
}
SYNONYMS_SERVICE_URL = 'https://synonyms.nferx.com/api/synonyms/v1/get_synonyms'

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
    server_name dev.nferx.com www.dev.nferx.com;
    return 301 https://dev.nferx.com$request_uri;
}

# nferX dev 
upstream django_nferx_dev {
    keepalive 100;
    server 127.0.0.1:16668;
}

server {
    listen 443 ssl http2;
    charset utf-8;

    server_name dev.nferx.com;

    ssl_certificate /etc/nginx/ssl/digicert/star_nferx_com.pem;
    ssl_certificate_key /etc/nginx/ssl/digicert/star_nferx_com.key;

    client_max_body_size 100M;
    gzip_disable "msie6";

    gzip_vary on; 
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_buffers 16 8k; 
    gzip_http_version 1.1;
    gzip_types text/plain text/css application/json application/javascript application/x-javascript text/xml application/xml application/xml+rss text/javascript;


    location /static {
        alias /var/www/nferx_static_dev/static;
        expires 7d; 
    }   

    location /app/ {
        alias /var/www/nferx_static_dev/app/;

    location /admin_static {
        alias /var/www/nferx_static_dev;
    }

    location / {
        uwsgi_pass  django_nferx_dev;
        include     /etc/nginx/uwsgi_params;
        uwsgi_read_timeout 900s;
    }   
        
    # For Word2vec API calls
    location /high_performance/ {
        proxy_pass http://hz-devgw.nferx.com/;
        proxy_set_header HOST $host;
        proxy_set_header X-Real_IP $remote_addr;
    }

    # For Word2vec API calls
    location /api/is_authenticated/ {
        proxy_pass https://dev.nferx.com/api/is_authenticated;
        proxy_set_header HOST $host;
        proxy_set_header X-Real_IP $remote_addr;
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