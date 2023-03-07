### Table of Contents:
1. [Ubuntu](#ubuntu)
1. [Java](#java)
1. [Docker](#docker)
1. [IoTSimulator](#iotsimulator)
1. [Kafka](#kafka)
1. [MQTT-Dumper](#mqttdumper)
1. [MongoDB](#mongodb)
1. [Mongo-DB Sink Connector](#Mongo-DB Sink Connector)
1. [Presto](#presto)


# Ubuntu

We need to create an Ubuntu virtual machine. 

The recommended ubuntu version is 20.04

# Java

To install this version, first update the package index:

```bash
sudo apt update
```

Next, check if Java is already installed:

```bash
java -version
```

Execute the following command to install the default Java Runtime Environment (JRE), which will install the JRE from OpenJDK 11:

```bash
sudo apt install default-jre
```

Verify the installation with:

```bash
java -version
```

You may need the Java Development Kit (JDK) in addition to the JRE in order to compile and run some specific Java-based software. To install the JDK, execute the following command, which will also install the JRE:

```bash
sudo apt install default-jdk
```

Verify that the JDK is installed by checking the version of javac, the Java compiler:

```bash
javac -version
```

Many programs written using Java use the `JAVA_HOME` environment variable to determine the Java installation location. To set this environment variable, first determine where Java is installed. Use the `update-alternatives` command:

```bash
sudo update-alternatives --config java
```

Copy the path from your preferred installation. Then open `/etc/environment`
 using `nano` or your favorite text editor:

```bash
sudo nano /etc/environment
```

At the end of this file, add the following line, making sure to replace the highlighted path with your own copied path, but **do not** include the `bin/`portion of the path:

```bash
JAVA_HOME="/usr/lib/jvm/java-11-openjdk-amd64"
```

Modifying this file will set the `JAVA_HOME` path for all users on your system. Save the file and exit the editor. Now reload this file to apply the changes to your current session:

```bash
source /etc/environment
```

Verify that the environment variable is set:

```bash
echo $JAVA_HOME
```

You’ll see the path you just set.

# Docker

For docker installation we just need the comand:

```bash
sudo snap install docker
```

# IoTSimulator

We can download the prof IotSimulator from github. So the only comand we need is:

```bash
git clone https://github.com/massimocallisto/iot-simulator.git
```

For starting the docker compose we need first to go inside the folder:

```bash
cd ../iot-simulator/docker-compose
```

Now we can rise up the docker service with:

```bash
docker-compose up -d
```

If we want to stop the simulator we have to write:

```bash
docker-compose down
```

# Kafka

### **Step 1 — Creating a User for Kafka**

Because Kafka can handle requests over a network, your first step is to create a dedicated user for the service. This minimizes damage to your Ubuntu machine in the event that someone compromises the Kafka server. We will create a dedicated `kafka` user in this step.

Logged in as your non-root sudo user, create a user called `kafka`:

```bash
sudo adduser kafka
```

Follow the prompts to set a password and create the `kafka` user.

Next, add the `kafka` user to the `sudo` group with the `adduser` command. You need these privileges to install Kafka’s dependencies:

```bash
sudo adduser kafka sudo
```

Your `kafka`user is now ready. Log into the account using `su`:

```bash
su -l kafka
```

Now that you’ve created a Kafka-specific user, you are ready to download and extract the Kafka binaries.

### **Step 2 — Downloading and Extracting the Kafka Binaries**

To start, create a directory in `/home/kafka`called `Downloads`to store your downloads:

```bash
mkdir ~/Downloads
```

Use `curl`to download the Kafka binaries:

```bash
curl "https://archive.apache.org/dist/kafka/2.5.0/kafka_2.12-2.5.0.tgz" -o ~/Downloads/kafka.tgz
```

Create a directory called `kafka`
 and change to this directory. This will be the base directory of the Kafka installation:

```bash
mkdir ~/kafka && cd ~/kafka
```

Extract the archive you downloaded using the `tar` command:

```bash
tar -xvzf ~/Downloads/kafka.tgz --strip 1
```

### **Step 3 — Configuring the Kafka Server**

Kafka’s configuration options are specified in `server.properties`. Open this file with `nano`
 or your favorite editor:

```bash
nano ~/kafka/config/server.properties
```

First, add a setting that will allow us to delete Kafka topics. Add the following to the bottom of the file:

```bash
delete.topic.enable = true
```

Second, change the directory where the Kafka logs are stored by modifying the `logs.dir`
property:

```bash
log.dirs=/home/kafka/logs
```

Save and close the file. Now that you’ve configured Kafka, your next step is to create systemd unit files for running and enabling the Kafka server on startup.

### **Step 4 — Creating Systemd Unit Files and Starting the Kafka Server**

In this section, you will create [systemd unit files](https://www.digitalocean.com/community/tutorials/understanding-systemd-units-and-unit-files) for the Kafka service. This will help you perform common service actions such as starting, stopping, and restarting Kafka.

Zookeeper is a service that Kafka uses to manage its cluster state and configurations. It is used in many distributed systems.

Create the unit file for `zookeeper`with following command:

```python
sudo nano /etc/systemd/system/zookeeper.service
```

Enter the following unit definition into the file:

```bash
[Unit]
Requires=network.target remote-fs.target
After=network.target remote-fs.target

[Service]
Type=simple
User=kafka
ExecStart=/home/kafka/kafka/bin/zookeeper-server-start.sh /home/kafka/kafka/config/zookeeper.properties
ExecStop=/home/kafka/kafka/bin/zookeeper-server-stop.sh
Restart=on-abnormal

[Install]
WantedBy=multi-user.target
```

The `[Unit]` section specifies that Zookeeper requires networking and the filesystem to be ready before it can start.

The `[Service]` section specifies that systemd should use the `zookeeper-server-start.sh`and `zookeeper-server-stop.sh` shell files for starting and stopping the service. It also specifies that Zookeeper should be restarted if it exits abnormally.

After adding this content, save and close the file.

Next, create the systemd service file for `kafka` with following command:

```python
sudo nano /etc/systemd/system/kafka.service
```

Enter the following unit definition into the file:

```bash
[Unit]
Requires=zookeeper.service
After=zookeeper.service

[Service]
Type=simple
User=kafka
ExecStart=/bin/sh -c '/home/kafka/kafka/bin/kafka-server-start.sh /home/kafka/kafka/config/server.properties > /home/kafka/kafka/kafka.log 2>&1'
ExecStop=/home/kafka/kafka/bin/kafka-server-stop.sh
Restart=on-abnormal

[Install]
WantedBy=multi-user.target
```

The `[Unit]` section specifies that this unit file depends on `zookeeper.service`. This will ensure that `zookeeper` gets started automatically when the `kafka` service starts.

The `[Service]` section specifies that systemd should use the `kafka-server-start.sh` and `kafka-server-stop.sh` shell files for starting and stopping the service. It also specifies that Kafka should be restarted if it exits abnormally.

Now that you have defined the units, start Kafka with the following command:

```bash
sudo systemctl start kafka
```

To ensure that the server has started successfully, check the journal logs for the `kafka`
 unit:

```bash
sudo systemctl status kafka
```

You have started the `kafka`service. But if you rebooted your server, Kafka would not restart automatically. To enable the `kafka`service on server boot, run the following commands:

```bash
sudo systemctl enable zookeeper
sudo systemctl enable kafka
```

In this step, you started and enabled the `kafka` and `zookeeper` services. In the next step, you will check the Kafka installation.

### **Step 5 — Testing the Kafka Installation**

In this step, you will test your Kafka installation. Specifically, you will publish and consume a **“Hello World”** message to make sure the Kafka server is behaving correctly.

Publishing messages in Kafka requires:

- A **producer**, who enables the publication of records and data to topics.
- A **consumer**, who reads messages and data from topics.

To begin, create a topic named `TutorialTopic`:

```bash
~/kafka/bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic TutorialTopic
```

Now publish the string `"Hello, World"` to the `TutorialTopic` topic:

```bash
echo "Hello, World" | ~/kafka/bin/kafka-console-producer.sh --broker-list localhost:9092 --topic TutorialTopic > /dev/null
```

Next, create a Kafka consumer using the `kafka-console-consumer.sh`script. It expects the ZooKeeper server’s hostname and port, along with a topic name as arguments. The following command consumes messages from `TutorialTopic`. Note the use of the `--from-beginning`
 flag, which allows the consumption of messages that were published before the consumer was started:

```bash
~/kafka/bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic TutorialTopic --from-beginning
```

If there are no configuration issues, you will see `Hello, World` appear in your terminal:

```bash
Output
Hello, World
```

### **Step 6 — Hardening the Kafka Server**

With your installation complete, you can remove the `kafka` user’s admin privileges. Before you do so, log out and log back in as any other non-root sudo user. If you are still running the same shell session that you started this tutorial with, type `exit`

Remove the `kafka` user from the sudo group:

```bash
sudo deluser kafka sudo
```

To further improve your Kafka server’s security, lock the `kafka` user’s password using the `passwd` command. This makes sure that nobody can directly log into the server using this account:

```bash
sudo passwd kafka -l
```

At this point, only root or a sudo user can log in as `kafka` by typing in the following command:

```bash
sudo su - kafka
```

# MQTT-Dumper

### ****Requirements****

Install also this package (JSON processor):

```bash
sudo apt-get install jq
```

### ****MQTT plugin installation****

Download source package from [https://www.confluent.io/hub/confluentinc/kafka-connect-mqtt](https://www.confluent.io/hub/confluentinc/kafka-connect-mqtt) and unpack in some folder MQTT_CONNECTOR.

```bash
apt install unzip
wget https://d1i4a15mxbxib1.cloudfront.net/api/plugins/confluentinc/kafka-connect-mqtt/versions/1.6.0/confluentinc-kafka-connect-mqtt-1.6.0.zip
unzip confluentinc-kafka-connect-mqtt-1.6.0.zip
```

Copy the content of  confluentinc-kafka-connect-mqtt-1.6.0/lib into /home/kafka/kafka

```bash
sudo mkdir -p /home/kafka/kafka/plugins/mqtt-connector
cd confluentinc-kafka-connect-mqtt-1.6.0/lib
sudo cp -R *  /home/kafka/kafka/plugins/mqtt-connector
```

Also set the plugin directory by editing the file `/home/kafka/kafka/config/connect-distributed.properties`

```bash
plugin.path=/home/kafka/kafka/plugins
```

Start/restart the distributed connector and check if the plugin is now available:

```bash
curl localhost:8083/connector-plugins | jq
```

If you can read `io.confluent.connect.mqtt.MqttSinkConnector` then it is ok.

### ****Start connector****

It is assumed that Kafka is already running and listening on port 9092. Set also in console the following variable.

```bash
KAFKA_HOME=/home/kafka/kafka
```

One can start a standalone connector that takes in input a config file with main parameters or a distributed connector that will wait for incoming request via REST API calls. In this example we are going to use a distribute connector.

```bash
$KAFKA_HOME/bin/connect-distributed.sh $KAFKA_HOME/config/connect-distributed.properties
```

Then open a new terminal to interact with the connector. For xample you can type the following curls:

```bash
curl localhost:8083/ | jq
curl localhost:8083/connector-plugins | jq
curl localhost:8083/connectors
```

### ****Run MQTT connector****

To run the connector we have to define a configuration as JOSN file to submit to the worker connector. Save it as `~/mqtt_connect.json`

```json
{
  "name": "mqtt-source",
  "config": {
    "connector.class": "io.confluent.connect.mqtt.MqttSourceConnector",
    "tasks.max": "1",
    "mqtt.server.uri": "tcp://localhost:1883",
    "mqtt.topics": "#",
    "kafka.topic": "mqtt.echo",
    "value.converter":"org.apache.kafka.connect.converters.ByteArrayConverter",
    "key.converter":"org.apache.kafka.connect.storage.StringConverter",
    "key.converter.schemas.enable" : "false",
    "value.converter.schemas.enable" : "false",
    "confluent.topic.bootstrap.servers": "localhost:9092",
    "confluent.topic.replication.factor": "1",
    "confluent.license": ""
  }
}
```

Then submit to the worker:

```bash
curl -s -X POST -H 'Content-Type: application/json' http://localhost:8083/connectors -d @/home/mqtt_connect.json
```

Verify that it is working:

```bash
curl -s "http://localhost:8083/connectors"
```

### ****Dump messages****

From the console if you subscribe with a simple consumer you should see messages sent to the broker

```bash
$KAFKA_HOME/bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic mqtt.echo --from-beginning
```

# MongoDB

### **Step 1 — Installing MongoDB**

To start, import the public GPG key for the latest stable version of MongoDB by running the following command.

```bash
curl -fsSL https://www.mongodb.org/static/pgp/server-4.4.asc | sudo apt-key add -
```

cURL is a command line tool available on many operating systems used to transfer data. It reads whatever data is stored at the URL passed to it and prints the content to the system’s output. In the following example, cURL prints the content of the GPG key file and then pipes it into the following `sudo apt-key add -` command, thereby adding the GPG key to your list of trusted keys.

Also, note that this `curl` command uses the options `-fsSL` which, together, essentially tell cURL to fail silently. This means that if for some reason cURL isn’t able to contact the GPG server or the GPG server is down, it won’t accidentally add the resulting error code to your list of trusted keys.

This command will return `OK` if the key was added successfully:

```bash
Output
OK
```

If you’d like to double check that the key was added correctly, you can do so with the following command:

```bash
apt-key list
```

This will return the MongoDB key somewhere in the output:

```bash
Output
/etc/apt/trusted.gpg
--------------------
pub   rsa4096 2019-05-28 [SC] [expires: 2024-05-26]
      2069 1EEC 3521 6C63 CAF6  6CE1 6564 08E3 90CF B1F5
uid           [ unknown] MongoDB 4.4 Release Signing Key <packaging@mongodb.com>
. . .
```

At this point, your APT installation still doesn’t know where to find the `mongodb-org` package you need to install the latest version of MongoDB.

```bash
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/4.4 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.4.list
```

This single line tells APT everything it needs to know about what the source is and where to find it:

- `deb`: This means that the source entry references a regular Debian architecture. In other cases, this part of the line might read `deb-src`, which means the source entry represents a Debian distribution’s source code.
- `[ arch=amd64,arm64 ]`: This specifies which architectures the APT data should be downloaded to. In this case, it specifies the `amd64` and `arm64` architectures.
- `https://repo.mongodb.org/apt/ubuntu`: This is a URI representing the location where the APT data can be found. In this case, the URI points to the HTTPS address where the official MongoDB repository is located.
- `focal/mongodb-org/4.4`: Ubuntu repositories can contain several different releases. This specifies that you only want version `4.4` of the `mongodb-org` package available for the `focal` release of Ubuntu (“Focal Fossa” being the code name of Ubuntu 20.04).
- `multiverse`: This part points APT to one of the four main Ubuntu repositories. In this case, it’s pointing to the `[multiverse` repository](https://help.ubuntu.com/community/Repositories#Multiverse).

After running this command, update your server’s local package index so APT knows where to find the `mongodb-org` package:

```bash
sudo apt update
```

Following that, you can install MongoDB:

```bash
sudo apt install mongodb-org
```

### **Step 2 — Starting the Mongmongodb ioDB Service and Testing the Database**

Run the following `systemctl` command to start the MongoDB service:

```bash
sudo systemctl start mongod.service
```

Then check the service’s status.

```bash
sudo systemctl status mongod
```

After confirming that the service is running as expected, enable the MongoDB service to start up at boot:

```bash
sudo systemctl enable mongod
```

You can further verify that the database is operational by connecting to the database server and executing a diagnostic command.

```bash
mongo --eval 'db.runCommand({ connectionStatus: 1 })'
```

`connectionStatus` will check and return the status of the database connection

```json

Output
MongoDB shell version v4.4.0
connecting to: mongodb://127.0.0.1:27017/?compressors=disabled&gssapiServiceName=mongodb
Implicit session: session { "id" : UUID("1dc7d67a-0af5-4394-b9c4-8a6db3ff7e64") }
MongoDB server version: 4.4.0
{
	"authInfo" : {
		"authenticatedUsers" : [ ],
		"authenticatedUserRoles" : [ ]
	},
	"ok" : 1
}
```

# Mongo-DB Sink Connector

### ****Mongo db Sink plugin installation****

Download source package from:

> [https://www.confluent.io/hub/mongodb/kafka-connect-mongodb](https://www.confluent.io/hub/mongodb/kafka-connect-mongodb)
> 

Now you need to open the file and **copy** the **.jar** file from the **/lib folder** and move it inside the folder of the virtual machine `/home/kafka/kafka/plugins/mongodb-connector` 

using a file manager ssh(CyberDuck for MacOS)

To run the connector we have to define a configuration as JSON file to submit to the worker connector. Save it as `~/mongodb_connect.json`

```json
{
   "name":"mongodb-sink",
   "config":{
      "connector.class":"com.mongodb.kafka.connect.MongoSinkConnector",
      "tasks.max":1,
      "topics":"mqtt.echo",
      "connection.uri":"mongodb://localhost:27017/database?retryWrites=true&w=majority",
      "database":"tbdmproject",
      "collection":"iotsimulator",
      "key.converter":"org.apache.kafka.connect.storage.StringConverter",
      "value.converter":"org.apache.kafka.connect.json.JsonConverter",
      "value.converter.schemas.enable":"false"
   }
}
```

Then submit to the worker:

```bash
curl -s -X POST -H 'Content-Type: application/json' http://localhost:8083/connectors -d @/home/mongodb_connect.json
```

Verify that it is working:

```bash
curl -s "http://localhost:8083/connectors"
```

To delete a connector, you can run:

```bash
curl -X DELETE http://localhost:8083/connectors/<connector-name>
```

# Presto

### **Installing Presto**

Download the Presto server tarball

```bash
mkdir /home/presto && cd /home/presto
wget https://repo1.maven.org/maven2/com/facebook/presto/presto-server/0.279/presto-server-0.279.tar.gz
```

Unpack it. The tarball will contain a single top-level directory, `presto-server-0.278.1`, which we will call the *installation* directory.

```bash
tar -xzf presto-server-0.279.tar.gz
mv presto-server-0.279 presto-server
```

Presto needs a *data* directory for storing logs, etc. We recommend creating a data directory outside of the installation directory, which allows it to be easily preserved when upgrading Presto.

```bash
mkdir /home/presto/presto-data
```

### **Configuring Presto**

Create an `etc` directory inside the installation directory. This will hold the following configuration:

- Node Properties: environmental configuration specific to each node
- JVM Config: command line options for the Java Virtual Machine
- Config Properties: configuration for the Presto server. See the **[Properties Reference](https://prestodb.io/docs/current/admin/properties.html)** for available configuration properties.
- Catalog Properties: configuration for **[Connectors](https://prestodb.io/docs/current/connector.html)** (data sources). The available catalog configuration properties for a connector are described in the respective connector documentation.

### **Node Properties**

The node properties file, `etc/node.properties`, contains configuration specific to each node.

```bash
sudo nano etc/node.properties
```

And paste:

```bash
node.environment=production
node.id=ffffffff-ffff-ffff-ffff-ffffffffffff				
node.data-dir=/home/presto/presto-data
```

You have to change the [node.id](http://node.id) with the uuid taken from MongoDB visible using the comand

```bash
mongo --eval 'db.runCommand({ connectionStatus: 1 })'
```

### **JVM Config**

The JVM config file, `etc/jvm.config`, contains a list of command line options used for launching the Java Virtual Machine.

The following provides a good starting point for creating `etc/jvm.config`

```json
-server
-Djdk.attach.allowAttachSelf=true
-Xmx16G
-XX:+UseG1GC
-XX:G1HeapRegionSize=32M
-XX:+UseGCOverheadLimit
-XX:+ExplicitGCInvokesConcurrent
-XX:+HeapDumpOnOutOfMemoryError
-XX:+ExitOnOutOfMemoryError
```

### **Config Properties**

The config properties file, `etc/config.properties`, contains the configuration for the Presto server. Every Presto server can function as both a coordinator and a worker, but dedicating a single machine to only perform coordination work provides the best performance on larger clusters. Use this configuration:

```json
coordinator=true
node-scheduler.include-coordinator=true
http-server.http.port=8090
query.max-memory=5GB
query.max-memory-per-node=1GB
discovery-server.enabled=true
discovery.uri=http://127.0.0.1:8090
```

### **Log Levels**

The optional log levels file, `etc/log.properties`, allows setting the minimum log level for named logger hierarchies. Every logger has a name, which is typically the fully qualified name of the class that uses the logger. Loggers have a hierarchy based on the dots in the name (like Java packages). For example, consider the following log levels file:

```json
com.facebook.presto=INFO
```

### **Catalog Properties**

Presto accesses data via *connectors*, which are mounted in catalogs. The connector provides all of the schemas and tables inside of the catalog.

Catalogs are registered by creating a catalog properties file in the `etc/catalog`directory. For example, create `etc/catalog/jmx.properties`

So **you just need to create the directory to attach later the mongo db connector**

### Installing Python

Before running Presto you need to install python on your machine. This is the command:

```python
apt-get install python3
```

Then we create a symlink to it:

```python
sudo ln -s /usr/bin/python3 /usr/bin/python
```

### **Running Presto**

The installation directory contains the launcher script in `bin/launcher`. Presto can be started as a daemon by running the following:

```bash
bin/launcher start
```

Alternatively, it can be run in the foreground, with the logs and other output being written

```bash
bin/launcher run
```

For stopping :

```bash
bin/launcher stop
```

### ****MongoDB Connector****

This connector allows the use of MongoDB collections as tables in Presto.

To configure the MongoDB connector, create a catalog properties file`etc/catalog/mongodb.properties`with the following contents, replacing the properties as appropriate:

```json
connector.name=mongodb
mongodb.seeds=127.0.0.1:27017
```

### ****Command Line Interface****

Download [presto-cli-0.279-executable.jar](https://repo1.maven.org/maven2/com/facebook/presto/presto-cli/0.279/presto-cli-0.279-executable.jar), rename it to `presto`, make it executable with `chmod +x`, then run it:

```bash
wget https://repo1.maven.org/maven2/com/facebook/presto/presto-cli/0.279/presto-cli-0.279-executable.jar
mv presto-cli-0.279-executable.jar /home/presto/presto-server/presto
chmod +x presto
```

Run the CLI:

```bash
./presto --server 127.0.0.1:8090 --catalog mongodb --schema tbdmproject
```

