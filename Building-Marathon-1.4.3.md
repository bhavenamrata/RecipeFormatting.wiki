<!---PACKAGE:Marathon--->
<!---DISTRO:SLES 12:1.1--->
<!---DISTRO:RHEL 7.1:1.1--->
<!---DISTRO:Ubuntu 16.x:1.1--->

# Building Marathon
The instructions provided below specify the steps to build  [Marathon](https://github.com/mesosphere/marathon)version 1.4.3  on the IBM z Systems for following distributions:  
*	RHEL (7.1, 7.2, 7.3)  
*	SLES (12, 12 SP1, 12 SP2)  
*	Ubuntu (16.04, 16.10)  


_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

## Step 1: Install dependencies

#### 1.1) Install package:
* RHEL (7.1, 7.2, 7.3)
 
    With IBM JDK:
    
    	sudo yum install -y git tar wget java-1.8.0-ibm-devel.s390x patch which
    

    With Open JDK:
    
		sudo yum install -y git tar wget java-1.8.0-openjdk-devel patch which
    

* SLES 12

    With IBM JDK:
    
		sudo zypper install -y git wget tar patch which

    Download IBM Java 8 sdk binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.


* SLES (12 SP1, 12 SP2)

    With IBM JDK:
    
		sudo zypper install -y git wget tar java-1_8_0-ibm java-1_8_0-ibm-devel  patch which
    

    With Open JDK:
    
		sudo zypper install -y git wget tar java-1_8_0-openjdk-devel patch which
   

* Ubuntu (16.04, 16.10)

    With IBM JDK:
 
    	sudo apt-get install -y git tar wget patch
  

    Download IBM Java 8 sdk binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.

    With Open JDK:


		sudo apt-get install -y git tar wget openjdk-8-jdk patch
   
#### 1.2) Set environment variables:
    
	export JAVA_HOME=<path to java>
	export PATH=$JAVA_HOME/bin:$PATH
    

#### 1.3) Install sbt using the following steps

    
	cd /<source_root>/
	wget https://dl.bintray.com/sbt/native-packages/sbt/0.13.11/sbt-0.13.11.tgz
	tar -zxvf sbt-0.13.11.tgz
	export PATH=/<source_root>/sbt/bin:$PATH
    
Note: [Reference for sbt installation](http://www.scala-sbt.org/0.13/tutorial/Setup.html)

#### 1.4) Install Apache Mesos

   Apache Mesos v1.2.0 installation instructions can be found from [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Apache-Mesos).

## Step 2: Build Marathon

#### 2.1)  Download source code and build
```
cd /<source_root>/
git clone https://github.com/mesosphere/marathon.git
cd marathon
git checkout v1.4.3
sbt assembly
```
_**NOTE:** If build fails with error `Cannot allocate memory` or `Failed to allocate default memory space` set the below sbt parameter and build again._

    export SBT_OPTS="-Xmx2g"

_**NOTE:** If there are any failed test cases, build with following command to skip unit test:_

    sbt "set test in assembly := {}" clean assembly

#### 2.2)  Pack an executable JAR (optional)

* Change `./bin/build-distribution` as below on RHEL (7.1, 7.2, 7.3) only 

```diff
@@ -27,7 +27,7 @@ function runnable_jar {
        printf ' %s\n' "${jars[@]}" >&2
        exit 2 ;;
   esac
-  local jarID=$(shasum ${jars[0]} | cut -f1 -d' ' || echo 1)
+  local jarID=$(sha1sum ${jars[0]} | cut -f1 -d' ' || echo 1)
   cat bin/marathon-framework | sed -e 's/^jarID=.*$/jarID='"$jarID"'/' > "$target"
   cat "${jars[0]}" >> "$target"
 }
``` 

* Run following command to package Marathon as an executable JAR:

      ./bin/build-distribution 

## Step 3: Start Marathon
#### 3.1) Start Zookeeper service using following commands
```
cd /<source_root>/mesos/build/3rdparty/zookeeper-3.4.8
cp conf/zoo_sample.cfg conf/zoo.cfg
sudo ./bin/zkServer.sh start
```

#### 3.2) Start Marathon master

```
cd /<source_root>/marathon
./bin/start --master local --zk zk://<ip_address>:2181/marathon
```

#### 3.3) Open ```http://<ip_address>:8080``` in your browser to access Web UI.

### References
For more information on how to run Marathon in production and configuration options, see the [Marathon docs](https://mesosphere.github.io/marathon/docs/).