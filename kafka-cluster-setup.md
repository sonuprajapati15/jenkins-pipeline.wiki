# kafka cluster setup

***
## Formatting Disk :-
* if you want to store events and Kafka meta data on Attach extra Disk follow this [link](https://github.com/sonuprajapati15/jenkins-pipeline/wiki/Attach-disk-to-vm)



***

## Kafka installation:-
* Here we will be going to install the Kafka with the kraft and zookeeper controller
* Here 3 instances of the controller and 4 Kafka broker configurations are going to do.

## Install Java
*  we are installing java 11.
### using binaries on each machine

     Install java

     mkdir /opt/jdk

     tar -zxf /home/sonu_prajapati/jdk-11.0.17_linux-x64_bin.tar.gz -C /opt/jdk

     ls /opt/jdk

     update-alternatives --install /usr/bin/java java /opt/jdk/jdk-11.0.17/bin/java 100
     
     update-alternatives --install /usr/bin/javac javac /opt/jdk/jdk-11.0.17/bin/javac 100
     
     update-alternatives --display java

     update-alternatives --display javac

     java -version


### With internet on each machine

      sudo apt-get update;
      
      sudo apt-get install -y java-11-amazon-corretto-jdk

   Add JAVA PATH to your PATH, if it's not already there:

      echo PATH=$PATH:$HOME/bin >> ~/.bashrc`

      source ~/.bashrc


## Install Apache Kafka

 * Download the latest version of Apache Kafka from https://kafka.apache.org/downloads under Binary downloads. or use below command.

       wget https://archive.apache.org/dist/kafka/3.0.0/kafka_2.13-3.0.0.tgz
    
       tar xzf kafka_2.13-3.0.0.tgz
  
       mv kafka_2.13-3.0.0 ~

 * Open a Shell and navigate to the root directory of Apache Kafka. For this example, we will assume that the Kafka download is expanded into the `~/kafka_2.13-3.0.0` directory.

### Follow the below steps in every machine of your cluster based on your controller (zookeeper/Kraft).
#### ZOOKEEPER
1. 
#### KRAFT
1. change directory to `cd ~/kafka_2.13-3.0.0/config/kraft` directory.
2. copy file server.properties file to `server-setup.properties` as we don't want to touch the original Kafka-provided a property
    
        cp server.proprerties . 
3. open the file in the vim editor.
        
        vi server-setup.properties
4. choose the first three machines in which you want to make the controller as well as a broker as in 4th machine we will not mark its role as controller. `for more scalable solution then you can create a sub-cluster of kraft and  broker separately by specify roles.`

4. assign node.id with distinct no to each machine config
 
       node.id= <a 32 bit distinct no on each node of cluster>

5. assign role of the node. for first three machine it is controller,broker and forth machine it will be broker only.
       
       process.roles= <controller/broker/controller,broker>
6. mention controller servers with node.id@ip-address:port_no
       
       Controller = 1@10.166.188.70:9093,2@10.166.188.72:9093,3@10.166.188.74:9093

8. In 4th machine remove controller in 4th machine
  
       listeners=PLAINTEXT://:9092,CONTROLLER://:9093
7. extra properties

       broker.heartbeat.interval.ms=3000
       broker.session.timeout.ms=18000
       default.replication.factor=3


## Assign storage format
* assign storage format for storing logs and events
1. generate random-uuid for cluster storage

        bin/kafka-storage.sh random-uuid
2. Store this id
3. run below command with sever.properties file w.r.t. to your controller in every machine 

        bin/kafka-storage.sh format -t <UUID> -c <path_to_your_config_based_on_controller>/server-setup.properties

4. Allow heap storage with  max 2048mb and min 1024 mb by exporting path

        export KAFKA_HEAP_OPTS="-Xmx2048M -Xms1024M"
5. refer [kraft](https://github.com/sonuprajapati15/jenkins-pipeline/tree/main/kafka/kraft) of all 4 server properties for kRaft.
        

## Extra configuration for server.properties file


Configuration Name | Possible Values | Notes
-- | -- | --
Configuration Name | Possible Values | Notes
process.roles | null broker controller broker,controller | If this is null (absent) then we are in legacy mode. Otherwise, we are in KIP-500 mode and this configuration determines what roles this process should play: broker, controller, or both.
controller.listener.names | If non-null, this must be a comma-separated list of listener names. When communicating with the controller quorum, the broker will always use the first listener in this list. | A comma-separated list of the names of the listeners used by the KIP-500 controller. This configuration is required if this process is a KIP-500 controller. The legacy controller will not use this configuration Despite the similar name, note that this is different from the "control plane listener" introduced by KIP-291.
listeners | A comma-separated list of the configured listeners.  For example, INTERNAL://192.1.1.8:9092, EXTERNAL://10.1.1.5:9093, CONTROLLER://192.1.1.8:9094 | This configuration is now required.
sasl.mechanism.controller.protocol | SASL mechanism used for communication with controllers. Default is GSSAPI. | This is analogous to sasl.mechanism.inter.broker.protocol, but for communication with the controllers.
controller.quorum.voters | If non-null, this must be a comma-separated list of all the controller voters, in the format: {controller-id}@{controller-host):{controller-port} | When in KIP-500 mode, each node must have this configuration, in order to find out how to communicate with the controller quorum. Note that this replaces the "quorum.voters" config described in KIP-595. This configuration is required for both brokers and controllers.
node.id | a 32-bit ID | This configuration replaces `broker.id` for zk-based Kafka processes in order to reflect its more general usage. It serves as the ID associated with each role that the process is acting as. For example, a configuration with `node.id=0` and `process.roles=broker,controller` defines two nodes: `broker-0` and `controller-0`.
initial.broker.registration.timeout.ms | 60000 | When initially registering with the controller quorum, the number of milliseconds to wait before declaring failure and exiting the broker process.
broker.heartbeat.interval.ms | 3000 | The length of time between broker heartbeats.
broker.session.timeout.ms | 18000 | The length of time that a broker lease lasts if no heartbeats are made.
metadata.log.dir | If set, this must be a path to a log directory. | This configuration determines where we put the metadata log.  if it is not set, the metadata log is placed in the first log directory from log.dirs.
controller.quorum.fetch.timeout.ms | Maximum time without a successful fetch from the current leader before a new election is started. | New name for quorum.fetch.timeout.ms
controller.quorum.election.timeout.ms | Maximum time without collected a majority of votes during the candidate state before a new election is retried | New name for quorum.election.timeout.ms
controller.quorum.election.backoff.max.ms | Maximum exponential backoff time (based on the number if retries) after an election timeout, before a new election is triggered. | New name for quorum.election.backoff.max.ms
controller.quorum.request.timeout.ms | Maximum time before a pending request is considered failed and the connection is dropped | New name for quorum.request.timeout.ms
controller.quorum.retry.backoff.ms | Initial delay between request retries. This config and the one below is used for retriable request errors or lost connectivity and are different from the election.backoff configs above | New name for quorum.retry.backoff.ms
controller.quorum.retry.backoff.max.ms | Max delay between requests. Backoff will increase exponentially beginning from quorum.retry.backoff.ms | New name for quorum.retry.backoff.max.ms




