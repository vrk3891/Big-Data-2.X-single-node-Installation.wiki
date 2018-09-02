**Install and Start Nifi**

**create folder**

$ sudo mkdir /usr/lib/nifi

**provide access to folder**

$ sudo chown -R hadoop /usr/lib/nifi

$ sudo chmod -R 755 /usr/lib/nifi

**Download nifi**

$wget http://www.mirrorservice.org/sites/ftp.apache.org/nifi/1.7.1/nifi-1.7.1-bin.tar.gz

**Untar file**

$tar xzvf nifi-1.7.1-bin.tar.gz

**move file to folder**

$ mv nifi-1.7.1/* /usr/lib/nifi/

**go to nifi folder**

$cd /usr/lib/nifi/


**Installing as a service**

run under nifi folder to install services

$sudo bin/nifi.sh install

**start nifi**

$sudo bin/nifi.sh start

**check nifi status**

$sudo bin/nifi.sh status

**UI Url**

http://localhost:8080/nifi


**stop nifi **

$sudo bin/nifi.sh stop