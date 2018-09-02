**Download flume**

link https://archive.apache.org/dist/flume/1.6.0/apache-flume-1.6.0-bin.tar.gz

$wget https://archive.apache.org/dist/flume/1.6.0/apache-flume-1.6.0-bin.tar.gz

**untar file**

$tar xzvf apache-flume-1.6.0-bin.tar.gz

**create flume folder**

$ sudo mkdir /usr/lib/flume

**give access to user**

$ sudo chown -R hadoop /usr/lib/flume

$ sudo chmod -R 755 /usr/lib/flume

**move file to flume folder**

$ mv apache-flume-1.6.0-bin/* /usr/lib/flume

**add bashrc**

export FLUME_HOME=/usr/lib/flume/

export PATH=$PATH:$FLUME_HOME/bin/

run source .bashrc

**Change the directory to /usr/lib/flume/bin**

$ cd $FLUME_HOME/bin

**Verify Installation**

$ ./flume-ng version
