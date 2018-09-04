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