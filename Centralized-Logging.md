# CENTRALIZED LOGGING USING FILEBEAT AND LOGSTASH

****Note : For Complete Information and Installation of Filebeat and Logstash refer to the later part of the Documentation****

## Setting up Filebeat in a new server 

****Step 1 :****

Install Filebeat - [Filebeat Installation](https://github.com/Kashyap-KN/Complete-Documentation-for-Django-and-Oauth-/wiki/Centralized-Logging#installation)

 or

To Deploy Filebeat to a remote server using Ansible - [Setting up Ansible for Deployment](https://github.com/Kashyap-KN/Complete-Documentation-for-Django-and-Oauth-/wiki/Centralized-Logging#deployment-using-ansible) 

****Step 2 :**** 

Configure Filebeat

Example : To add a file called mongo.log

****Step 3 :****

Open Filebeat config file 

```
sudo vim /etc/filebeat/filebeat.yml
```

****Step 4 :****

Add the following 

```
=========================== Filebeat prospectors =============================

filebeat.prospectors:
- type: log
  paths:
    - /path/to/log/mongo.log
  
  fields:
     app_id: mongo
     #app_id: nferxapps
     #app_id: dcapps
     #app_id: dcapps2

  Enable this to push only json serialized logs
  #include_lines: ['^{']

################Closes file handler when a file gets rotated############
  file_renamed: true 
  close_inactive: 10m
  scan_frequency: 30s

=========================== Filebeat modules =============================
filebeat.config.modules:
   ###################Glob pattern for configuration loading##############
   path: ${path.config}/modules.d/*.yml
   ##################Set to true to enable config reloading##############
   reload.enabled: false

#================================ General =====================================
name: "hetzner" # the data provider of the VM. eg, Hetzner, Ovh, etc.,
fields:
  env: staging # environment dev/staging/production
max_procs: 2 #limit CPU usage to 200%

=========================== Logstash output ============================
output.logstash:
  hosts: ["138.201.64.232:5046"] #ip address of central machine where logstash runs
  protocol: "http"
```

****Step 5 :****

To check syntax of filebeat config file run the following command

```
sudo filebeat test config
```

****Step 6 :****

Restart Filebeat using the following command

```
sudo service filebeat restart
```

****Note : Do not restart filebeat if it is run using option `--config-reload-automatic` as Filebeat will read the config file automatically if any changes are made.****

****Step 7 :****

Configure Logstash by connecting to central machine(`logs.servers.nferx.com`).Add ufw rule to allow requests from mongo server where we configured filebeat.

```
sudo ufw allow from 97234.8972349.234
```

****Step 8 :****

Open the logstash conf file using the following command

```
sudo vim /etc/logstash/conf.d/logstash.conf
```

****Step 9 :****

Add the below config the output file location to store the logs of mongo app.

```
#Output Here 
output {
   
    if [fields][app_id] == 'mongo'  {
        file {
            path => "/home/deepcompute/central_logs/%{[fields][env]}/%{[beat][name]}/%{[fields][app_id]}/mongo.%{+dd-MM-YYY}.log"
            codec => line{format => "%{message}"}
         }
     }
}
```

****Step 10 :****

Run the following command to check the syntax errors
```
sudo service logstash configtest
```

****Step 11 :****

Restart Logstash using the following command
```
sudo service logstash restart
```

## Detailed documentation

## Introduction 

Logs are stored for each and every request made by the user. For each request, one server is assigned. To check for any event we need to search the particular server. This is where the Central  Logging System comes to play.

## Using Filebeat and Logstash 

Filebeat is one of the best log file shippers out there today — it’s lightweight, supports SSL and TLS encryption, supports back pressure with a good built-in recovery mechanism, and is extremely reliable. It cannot, however, in most cases, turn your logs into easy-to-analyze structured log messages using filters for log enhancements. That’s the role played by Logstash.

Logstash acts as an aggregator — pulling data from various sources before pushing it down the pipeline.

The relationship between the two log shippers can be better understood in the following diagram

![](https://i.imgur.com/IVlO2sr.png)

## Installation

### Filebeat

To download and install Filebeat, use the commands that work with your system.

****deb:****
```
curl -L -O https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-6.5.4-amd64.deb
sudo dpkg -i filebeat-6.5.4-amd64.deb
```

****mac:****
```
curl -L -O https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-6.5.4-darwin-x86_64.tar.gz
tar xzvf filebeat-6.5.4-darwin-x86_64.tar.gz
```
****linux****
```
curl -L -O https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-6.5.4-linux-x86_64.tar.gz
tar xzvf filebeat-6.5.4-linux-x86_64.tar.gz
```


### Logstash

Logstash requires Java 8. Java 9 is not supported. Use the official Oracle distribution or an open-source distribution such as OpenJDK.

****To check your Java version, run the following command:****
```
java -version
```
****On systems with Java installed, this command produces output similar to the following:****

```
java version "1.8.0_65"
Java(TM) SE Runtime Environment (build 1.8.0_65-b17)
Java HotSpot(TM) 64-Bit Server VM (build 25.65-b01, mixed mode)
```

****Download and install the Public Signing Key:****

```
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
```
****You may need to install the `apt-transport-https` package on Debian before proceeding:****
```
sudo apt-get install apt-transport-https
```
****Save the repository definition to `/etc/apt/sources.list.d/elastic-6.x.list`:****
```
echo "deb https://artifacts.elastic.co/packages/6.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-6.x.list
```
****Install `logstash` using the following command:****
```
sudo apt-get install logstash
```

****Try [official_page](https://www.elastic.co/guide/en/logstash/current/installing-logstash.html#installing-binary) for installation using Yum,Docker,etc.****

## Working
 
### Step 1: Configure Filebeat

To configure Filebeat, you need to edit the configuration file. The default configuration file is called ****`filebeat.yml`****. The location of the file varies by platform. To locate the file, see Directory layout.

There’s also a full example configuration file called ****`filebeat.reference.yml`**** that shows all non-deprecated options.

****Open /etc/filebeat/filebeat.yml****
```
=========================== Filebeat prospectors =============================

filebeat.prospectors:
- type: log
  paths:
    - /path/to/log/file
    - /other/path/to/file
  
  fields:
     app_id: xyz_apps
     
################Closes file handler when a file gets rotated############
  file_renamed: true 
  close_inactive: 10m
  scan_frequency: 30s

max_procs: 2 #limit CPU usage to 200%

=========================== Filebeat modules =============================
filebeat.config.modules:
   ###################Glob pattern for configuration loading##############
   path: ${path.config}/modules.d/*.yml
   ##################Set to true to enable config reloading##############
   reload.enabled: false

=========================== Logstash output ============================
output.logstash:
   hosts: ["127.0.0.1:5046"]
   protocol: "http"
```

****Try [configure_filebeat](https://www.elastic.co/guide/en/beats/filebeat/current/filebeat-configuration.html) for more info****

### Step 2: Configure Logstash

To configure Logstash, you create a config file that specifies which plugins you want to use and settings for each plugin. You can reference event fields in a configuration and use conditionals to process events when they meet certain criteria. When you run logstash, you use the ****-f**** to specify your config file.
A Logstash config file has a separate section for each type of plugin you want to add to the event processing pipeline.

****Open /etc/logstash/conf.d/logstash.conf****

```
# Input Here
input {
    beats {
        port => 5046
          }
      }

# Manipulate Input
filter {
   if "xyz.log" in [source] {
        mutate {
           replace => ["[fields][app_id]", "xyz"]
         }
       }
    }

#Output Here 
output {
   # xyz logs
    if "xyz.log" in [source] {
        file {
            path => "/path/to/central_logs/%{[fields][env]}/%{[beat][name]}/%{[fields][app_id]}/xyz.%{+dd-MM-YYY}.log"
            codec => line{format => "%{message}"}
         }
     }
}
```

****Try [configure_logstash](https://www.elastic.co/guide/en/logstash/current/configuration.html) for more info****


### Step 3: Run Commands

****To avoid missing any logs, we start with logstash.****

****1. Run Logstash****
```
/usr/share/logstash/bin/logstash -f /path/to/configation_file.conf
```
****2. Check Status****
```
sudo service logstash status
```
****3.  Running service should look like this![](https://i.imgur.com/bOj4q3k.png)****


****There are many other [options](https://www.elastic.co/guide/en/logstash/current/running-logstash-command-line.html) available to run logsatash.****

****We can now run filebeat to send the logs.****

****1. Start filebeat****
```
sudo service filebeat start
```

****2. Check  Status****
```
sudo service filebeat status
```
****3. Running filebeat should look like this****

![](https://i.imgur.com/V3N6eCZ.png)

****Try [start_filebeat](https://www.elastic.co/guide/en/beats/filebeat/current/filebeat-starting.html) for more info on starting filebeat****

## Deployment using Ansible

### Ansible

Ansible is a configuration management and orchestration tool. It works as an IT automation engine. Ansible can be run directly from the command line without setting up any configuration files. You only need to install Ansible on the control server or node. It communicates and performs the required tasks using SSH. No other installation is required. This is different from other orchestration tools like Chef and Puppet where you have to install software both on the control and client nodes.

Ansible uses configuration files called playbooks for a series of tasks. The playbooks are written in YAML syntax.

****We can use `Ansible` to deploy `Filebeat` and `Logstash` to designated servers.****

****Install Ansible using following command****

```
sudo apt-get install ansible
```
### Configuring Ansible

****Once you have Ansible installed, you can check using the following command:****

```
ansible --version
```

****The Configuration file for Ansible is present in `/etc/ansible/` .We can add the address of the remote machines in `hosts` file****

![](https://i.imgur.com/7nXO7ya.png)

****Create a file called `playbook.yml` in `ansible` directory:****

```
touch playbook.yml
```

****Add the following in `playbook.yml`****

```
---
- hosts: all 
  become: true
  roles:
          - basic
```

****Create the following directories. The Directory structure should look like this****

![](https://i.imgur.com/R9tY4Yj.png)

****`main.yml` is where we add commands to perform deployment. But before this we need to check if we are connected to all the servers****

```
ansible -m ping all
```
****Add the `filebeat` and `logstash` config files in `files` directory. The directory layout should look like this****

![](https://i.imgur.com/qTAmzpq.png)

### Deploying filebeat

****Add the following in `main.yml`****

```
---
- hosts: servers
  gather_facts: false
  become: yes

  tasks:
    - name: Copying filebeat package
      command: src=config_files/filebeat-6.5.4-amd64.deb dest=/tmp/filebeat-6.5.4-amd64.deb

    - name: Downloading filebeat package
      command: curl -L -o /tmp/filebeat-6.5.4-amd64.deb "https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-6.5.4-amd64.deb"

    - name: Installing filebeat
      command: dpkg -i /tmp/filebeat-6.5.4-amd64.deb

    - name: Copying filebeat config
      template: src=/etc/ansible/roles/basic/files/filebeat.yml dest=/etc/filebeat/filebeat.yml

    - name: Stoping Filebeat
      command: service filebeat stop

    - name: Starting Filebeat
      command: service filebeat start

# vim:ft=ansible:

```
### Deploying logstash

****Deploy logstash to only the machine where you want to collect logs from servers.****

****To Deploy logstash add the following in `main.yml`****

```
- name: "Installing Java8"
  command: sudo apt-get install openjdk-8-jdk

- name: "Getting Logstash Link"
  command: wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -

- name: "Installing Transport ca-certificates"
  command: sudo apt-get install apt-transport-https ca-certificates -y

- name: "Creating Logstash source list"
  command: echo "deb https://artifacts.elastic.co/packages/6.x/apt stable main"| sudo tee -a /etc/apt/sources.list.d/elastic-6.x.list

- name: "Installing Logstash"
  command: sudo apt-get install logstash

- name: "Configuring logstash.yml"
  copy: src=/etc/ansible/roles/basic/files/logstash.yml dest=/etc/logstash/conf.d/logstash.yml owner=root group=root mode=0644
       
```

****Finally to deploy run the following command****

```
ansible-playbook -K playbook.yml
```

****Then restart logstash in the central server to reread the config file****




