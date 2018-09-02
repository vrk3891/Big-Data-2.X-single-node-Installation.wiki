**Install Zookeeper**

$sudo apt-get install zookeeperd

Once installation is finished, it will be started as a daemon automatically. By default ZooKeeper will run on port 2181.

You can test it by running the following command:

netstat -ant | grep :2181

If everything's fine, you should see the following Output:

tcp6       0      0 :::2181                 :::*                    LISTEN

**Install and Start Kafka Server**

**create folder**

$ sudo mkdir /usr/lib/kafka

**provide access to folder**

$ sudo chown -R hadoop /usr/lib/kafka

$ sudo chmod -R 755 /usr/lib/kafka

**download kafka**

$wget https://archive.apache.org/dist/kafka/0.11.0.3/kafka_2.11-0.11.0.3.tgz

**Untar file** 

$ tar xzvf kafka_2.11-0.11.0.3.tgz

**move file to folder**

$ mv kafka_2.11-0.11.0.3/* /usr/lib/kafka/

**add below line in /usr/lib/kafka/config/ folder**

file name server.properties 

delete.topic.enable = true

**go to $cd /usr/lib/kafka**

**Start the kafka server**

$ ./bin/kafka-server-start.sh config/server.properties

open new terminal check Jps to see Kafka running or not

**Stop kafka server**

Just press 'CTRL + D' in the terminals of kafka server.