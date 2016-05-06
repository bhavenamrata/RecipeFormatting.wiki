<!---PACKAGE:Elasticsearch--->
<!---DISTRO:SLES 12:2.3.1--->
<!---DISTRO:RHEL 7.1:2.3.1--->
<!---DISTRO:Ubuntu 16.04:2.3.2--->

# Building Elasticsearch

The instructions provided below specify the steps to build [Elasticsearch](https://www.elastic.co/products/elasticsearch) v2.3.2 on Linux on the IBM z Systems for RHEL 7, SLES 12 and Ubuntu 16.04.

##### General Notes
      
i) When following the steps below please use a standard permission user unless otherwise specified.

ii) A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it.

#### Install Build Dependencies

1. RHEL7
    
    	sudo yum install java-1.8.0-openjdk.s390x java-1.8.0-openjdk-devel.s390x tar wget unzip curl which
        
2. SLES12
  
    	sudo zypper install java-1_7_0-openjdk java-1_7_0-openjdk-devel tar wget unzip curl which

3. Ubuntu 16.04
  
    	sudo apt-get install tar wget unzip curl maven openjdk-8-jdk

#### Download Maven and add it to the path 

1. Download Maven (Only for RHEL7 and SLES12)
	```
    cd /<source_root>/
    wget http://archive.apache.org/dist/maven/maven-3/3.3.3/binaries/apache-maven-3.3.3-bin.tar.gz
    tar -zxvf apache-maven-3.3.3-bin.tar.gz
    ```
	
2. Set the Environment variables
   
   a. On RHEL7 and SLES12

	 ```
         MAVEN="/<source_root>/apache-maven-3.3.3/bin"
         export PATH=$PATH:$MAVEN
         export MAVEN_OPTS="-Xms1024m -Xmx1024m -XX:MaxPermSize=1024m"
         export _JAVA_OPTIONS="-Xmx5g"  
       ```
   b. On Ubuntu 16.04

       ```
         export _JAVA_OPTIONS="-Xmx5g"  
       ``` 


3. Increase the maximum number of files that are allowed to be opened on the system
   "ulimit -n" should be greater than 32k or 64k. 32k and 64k are the suggested sizes.

	In order to increase this limit, follow the given steps.
 
	As root, edit the file /etc/security/limits.conf, add the given line
	```
    *       -       nofile      65535
    ```
    
   Also as root, run the command "ulimit -n 65535". 
	Logout and Login. Run the command ulimit -n, it should return 65535


####  Obtain required version of Elasticsearch

1. Download Elasticsearch

	```
    cd /<source_root>/
    wget https://github.com/elastic/elasticsearch/archive/v2.3.2.zip
    unzip v2.3.2.zip
    cd elasticsearch-2.3.2
    ```
	
#### Build the package

1. Run following commands to build the package 

     a. without the tests
	
	```
	mvn clean package -DskipTests
	```	
   b. with local tests
  
       ```
	mvn clean package -Des.node.mode=local
	```	

   c. with network tests
  
       ```
	mvn clean package -Des.node.mode=network
	```	

	_**Note:**_ Elasticsearch uses randomized testing and hence many tests might fail unpredictably. If the -DskipTests succeeds then build is successful.


2.   Extract Elasticsearch tar file
	
	```
	cd /<source_root>/elasticsearch-2.3.2/distribution/tar/target/releases
	tar -xvf elasticsearch-2.3.2-SNAPSHOT.tar.gz
	cd elasticsearch-2.3.2-SNAPSHOT
	```

_**Note:**_  Click [here](https://www.elastic.co/downloads/elasticsearch) to know more about starting the Elasticsearch service.

#### References:
https://www.elastic.co/downloads/elasticsearch