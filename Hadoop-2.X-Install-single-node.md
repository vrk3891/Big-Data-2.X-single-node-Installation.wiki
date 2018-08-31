**Download Ubuntu version 16.04.5**
link - http://releases.ubuntu.com/16.04/ubuntu-16.04.5-desktop-amd64.iso

**Update the OS packages and their dependencies**
$sudo apt-get update

**Install the Java**
$sudo apt-get install openjdk-8-jdk

**download Hadoop**
$wget https://archive.apache.org/dist/hadoop/core/hadoop-2.7.3/hadoop-2.7.3.tar.gz

**untar hadoop**
$tar -xvf hadoop-2.7.3.tar.gz

Open bashrc file

press ctrl+H to see hidden file under home/hadoop/

add below line in bashrc file

export HADOOP_HOME=$HOME/hadoop-2.7.3
export HADOOP_CONF_DIR=$HOME/hadoop-2.7.3/etc/hadoop
export HADOOP_MAPRED_HOME=$HOME/hadoop-2.7.3
export HADOOP_COMMON_HOME=$HOME/hadoop-2.7.3
export HADOOP_HDFS_HOME=$HOME/hadoop-2.7.3
export YARN_HOME=$HOME/hadoop-2.7.3
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
export PATH=$PATH:$HOME/hadoop-2.7.3/bin:$JAVA_HOME/bin

add JAVA_HOME in hadoop-env.sh file under home/hadoop/hadoop-2.7.3/etc/hadoop/

# The java implementation to use.
# export JAVA_HOME=${JAVA_HOME}
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64

**Create NameNode folder**
$ mkdir /home/hadoop/namenode

**create datanode folder**
$ mkdir /home/hadoop/datanode

**Configure below file in home/hadooop/hadoop-2.7.3/etc/hadoop/**

**core-site.xml**  
`<configuration>  
<property>  
<name>fs.default.name</name>  
<value>hdfs://localhost:9000</value>  
</property>  
</configuration>`  


**hdfs-site.xml**

<property>
<name>dfs.replication</name>
<value>1</value>
</property>
<property>
<name>dfs.namenode.name.dir</name>
<value>file:/home/hadoop/namenode</value>
</property>
<property>
<name>dfs.datanode.data.dir</name>
<value>file:/home/hadoop/datanode</value>
</property>

**yarn-site.xml**

<property>
<name>yarn.nodemanager.aux-services</name>
<value>mapreduce_shuffle</value>
</property>
<property>
<name>yarn.nodemanager.auxservices.
mapreduce.shuffle.class</name>
<value>org.apache.hadoop.mapred.ShuffleHandler</value>
</property>

**mapred-site.xml **

<configuration>
<property>
<name>mapreduce.framework.name</name>
<value>yarn</value>
</property>
</configuration>

**run source bashrc command**

$source .bashrc


sqoop

hive
flume - http://flume.praveendeshmane.co.in/flume/flume-1-6-0-installation-on-ubuntu-14-04.jsp
kaffa - http://kafka.praveendeshmane.co.in/kafka/kafka-2.9.2-0.8.1.1-installation-on-ubuntu-14-04.jsp
nifi
spark
python
zeeplin
airflow
zookeeper
jenkins
docker
github
jupyter