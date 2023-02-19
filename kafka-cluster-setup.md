# kafka cluster setup

***
## Formatting Disk :-
* if you want to store events and Kafka meta data on Attach extra Disk follow this [link](https://github.com/sonuprajapati15/jenkins-pipeline/wiki/Attach-disk-to-vm)



***

## Kafka installation:-
* Here we will be going to install the Kafka with the kraft and zookeeper controller
* Here 3 instances of the controller and 4 Kafka broker configurations are going to do.

## Install Java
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

     
 








