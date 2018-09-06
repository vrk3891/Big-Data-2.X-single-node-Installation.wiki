**spark installation**

**create folder**

$ sudo mkdir /usr/lib/spark

**provide access to folder**

$ sudo chown -R hadoop /usr/lib/spark

$ sudo chmod -R 755 /usr/lib/spark

**download spark**

link - https://archive.apache.org/dist/spark/spark-2.3.0/spark-2.3.0-bin-hadoop2.7.tgz

$wget https://archive.apache.org/dist/spark/spark-2.3.0/spark-2.3.0-bin-hadoop2.7.tgz

**Untar file**

$tar xzvf spark-2.3.0-bin-hadoop2.7.tgz

**move file to under spark folder**

$ mv spark-2.3.0-bin-hadoop2.7/* /usr/lib/spark/

**edit bashrc file**

export SPARK_HOME=/usr/lib/spark

export PATH=$PATH:$SPARK_HOME/bin

run source .bashrc

**type spark-shell to scala**

$spark-shell

**quit**

$:quit

**type pyspark to spark**

$pyspark

**quit**

press ctrl+D

**Web UI**

http://localhost:4040


