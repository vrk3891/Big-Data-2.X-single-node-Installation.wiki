**1) Install jupyter**

**check python version if not install python**

$python --version

**check pip installed if not install pip**

$ sudo apt install python-pip

**check jupyter typing jupyter notebook**

**install jupyter**

sudo -H pip install jupyter

**start jupyter**

$jupter notebook

**stop jupyter**

press ctrl+c and type Y


**2) install airflow**

**Set the airflow home in ~/.bashrc**

export AIRFLOW_HOME=~/airflow

**Install from pypi using pip**

pip install airflow

**initialising the metadata DB**

airflow initdb

**starting the webserver**

airflow webserver -p 8081

open browser and go to localhost:8081 to view and use UI

**3) Zeppelin installation**

**create folder**

$ sudo mkdir /usr/lib/Zeppelin

**provide access to folder**

$ sudo chown -R hadoop /usr/lib/Zeppelin

$ sudo chmod -R 755 /usr/lib/Zeppelin

**check supported interpreter**

https://zeppelin.apache.org/supported_interpreters.html

**download zeppelin**

link - http://mirror.ox.ac.uk/sites/rsync.apache.org/zeppelin/zeppelin-0.8.0/zeppelin-0.8.0-bin-all.tgz

$wget http://mirror.ox.ac.uk/sites/rsync.apache.org/zeppelin/zeppelin-0.8.0/zeppelin-0.8.0-bin-all.tgz

**Untar file**

$tar xzvf zeppelin-0.8.0-bin-all.tgz

**move file to under spark folder**

$ mv zeppelin-0.8.0-bin-al/* /usr/lib/zeppelin/

change port number from 8080 to 8090 if you use 8080 for other services

edit zeppelin-site.xml and replace 8080 to 8090

**start zeppelin**

$ cd /usr/lib/zeppelin/

$ bin/zeppelin-daemon.sh start

**check web ui**

http://localhost:8090


**Add Spark connection in zeppelin**

Rename zeppelin-env.sh.template to zeppelin-env.sh in usr/lib/zeppelin/conf/

**add below line in zeppelin-env.sh file**

export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64

export SPARK_HOME=/usr/lib/spark

**stop zepplein**

$ cd /usr/lib/zeppelin/

$ bin/zeppelin-daemon.sh stop


**Luigi Install**

just install module from python

$ pip install luigi

**To run the server as a daemon run**

$ luigid

**check web UI.**

http://localhost:8082/


