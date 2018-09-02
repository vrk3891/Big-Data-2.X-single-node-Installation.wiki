Install and Start Kafka Server

create folder

$ sudo mkdir /usr/lib/nifi

provide access to folder

$ sudo chown -R hadoop /usr/lib/nifi

$ sudo chmod -R 755 /usr/lib/nifi

Download nifi

$wget https://www.apache.org/dyn/closer.lua?path=/nifi/1.7.1/nifi-1.7.1-bin.tar.gz

$tar xvzf nifi-1.7.1-bin.tar.gz

move file to folder

$ mv nifi-1.7.1-bin.tar.gz/* /usr/lib/nifi/
