### Building WildFly 10

_**General Notes:**_ 	 
_When following the steps below please use a standard permission user unless otherwise specified._

The following build instructions have been tested with WildFly 10 on RHEL7 and Ubuntu for Linux on z Systems.

### Version
10.0

### Section 1: Install the following dependencies
*	jdk 1.8
*	maven 3.3.3
	
RHEL7:
```
yum install -y git  
yum install -y wget  
yum install -y tar  
yum install -y java-1.8.0-openjdk-devel

```

Ubuntu:
```
sudo apt-get install -y git wget tar maven 

```


### Section 2: Build and install WildFly 10
1. Clone the source from Git 

        git clone https://github.com/wildfly/wildfly.git
		cd wildfly
		git checkout 10.0.0.CR4
        
2. Download apache-maven 3.3.3 (for RHEL7 only)

        wget http://www.eu.apache.org/dist/maven/maven-3/3.3.3/binaries/apache-maven-3.3.3-bin.tar.gz
        tar -xvzf apache-maven-3.3.3-bin.tar.gz
		
3. Set the environment variables 

        export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk (for RHEL7)
		export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-s390x/jre (for Ubuntu)
        export PATH=$PATH:$JAVA_HOME/bin
        export PATH=$PATH:/wildfly/apache-maven-3.3.3/bin
        export PATH=$PATH:/wildfly/build/target/wildfly-10.0.0.CR1-SNAPSHOT/bin
        export MAVEN_OPTS="-Xmx512m -XX:MaxPermSize=1024m"
        export JBOSS_HOME=/wildfly/build/target/wildfly-10.0.0.CR1-SNAPSHOT
	
4. Build the WildFly 10 source

        mvn install

5. Change local host binding (for RHEL7)

	Since WildFly server cannot be directly accessed with the default configuration
	In order to get it accessible the local host binding needs to be changed from
	127.0.0.1 to 0.0.0.0 in the following files
	wildfly-10.0.0.CR1-SNAPSHOT/standalone/configuration/standalone.xml and 
	wildfly-10.0.0.CR1-SNAPSHOT/standalone/configuration/domain.xml
	
6. Run the server 

	For RHEL7
	```
			Standalone Mode
			sh <wildfly>/build/src/main/resources/bin/standalone.sh
			
			Domain Mode
			sh <wildfly>/build/src/main/resources/bin/domain.sh
	```	
	For Ubuntu
	
	Since WildFly server cannot be directly accessed with the default configuration,the local host binding needs to be changed from
	127.0.0.1 to 0.0.0.0 using the commands below
	
	``` 
			Standalone Mode
			sudo sh ./dist/target/wildfly-10.0.0.CR4/bin/standalone.sh -b 0.0.0.0 -bmanagement 0.0.0.0
			
			Domain Mode
			sudo sh ./dist/target/wildfly-10.0.0.CR4/bin/domain.sh -b 0.0.0.0 -bmanagement 0.0.0.0
	```		
### References:
https://wildfly.org