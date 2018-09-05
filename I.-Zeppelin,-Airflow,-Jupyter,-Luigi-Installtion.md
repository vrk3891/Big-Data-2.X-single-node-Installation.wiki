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

link - http://archive.apache.org/dist/zeppelin/zeppelin-0.7.3/zeppelin-0.7.3-bin-all.tgz

$wget http://archive.apache.org/dist/zeppelin/zeppelin-0.7.3/zeppelin-0.7.3-bin-all.tgz

**Untar file**

$tar xzvf zeppelin-0.7.3-bin-all.tg

**move file to under spark folder**

$ mv zeppelin-0.7.3-bin-all/* /usr/lib/zeppelin/

change port number from 8080 to 8090 if you use 8080 for other services

edit zeppelin-site.xml and replace 8080 to 8090

**start zeppelin**

$ cd /usr/lib/zeppelin/

$ bin/zeppelin-daemon.sh start

**check web ui**

http://localhost:8090

**stop zepplein**

$ cd /usr/lib/zeppelin/

$ bin/zeppelin-daemon.sh stop



