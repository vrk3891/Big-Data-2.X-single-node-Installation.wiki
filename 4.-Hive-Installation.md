**download Hive**

$wget https://archive.apache.org/dist/hive/hive-2.1.1/apache-hive-2.1.1-bin.tar.gz

**Untar file**

$sudo tar -xzvf apache-hive-2.1.1-bin.tar.gz

**Create folder**

$ sudo mkdir /usr/lib/hive

**give access to user**

$ sudo chown -R hadoop /usr/lib/hive

$ sudo chmod -R 755 /usr/lib/hive

**Move file to hive folder**

mv apache-hive-2.1.1-bin/* /usr/lib/hive

**Edit bashrc file**

export HIVE_HOME=/usr/lib/hive

export PATH=$PATH:$HIVE_HOME/bin

run source .bashrc

**create directory in hdfs**

$hdfs dfs -mkdir -p /user/hive/warehouse

$hdfs dfs -mkdir -p /tmp/hive

**give permission to user this folder**

$hdfs dfs -chmod 777 /user/hive/warehouse

$hdfs dfs -chmod 777 /tmp/

$hdfs dfs -chmod 777 /tmp/hive

**delete log4j-slf4j-impl-2.4.1.jar**

$cd /usr/lib/hive/lib

$rm log4j-slf4j-impl-2.4.1.jar


**Initialize the database to be used with hive. **


Hive 2.1.1 installation is bit tricky here as in pervious version before 2.x the default database was derby and was initialized after the installation but in here we have to manually do the same by the following steps:-

Before you run hive for the first time, remove previous metastore information:

Go to hive bin directory and run the below command:

$ cd /usr/lib/hive/bin

$mv metastore_db metastore_db.tmp


Now run the schematool command:

Open a new terminal and give following command:-

$schematool -initSchema -dbType derby

(If successful it will display success else error will be shown schematool not found, etc).

**Start hive**

$hive