<!---PACKAGE:Apache Mesos--->
<!---DISTRO:SLES 12.x:1.0.1--->
<!---DISTRO:RHEL 7.x:1.0.1--->
<!---DISTRO:Ubuntu 16.x:1.0.1--->

# Building Apache Mesos
The instructions provided below specify the steps to build Apache Mesos version 1.2.0 on IBM z Systems for following distributions:
* RHEL (7.1, 7.2, 7.3) 
* SLES (12, 12 SP1, 12 SP2)
* Ubuntu (16.04, 16.10) 


_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified_

* _A directory /\<source_root\>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_


## Step 1: Building and Installing Apache Mesos
##### 1.1) Install dependencies
* RHEL (7.1, 7.2, 7.3) 

    With IBM SDK:
    
      sudo yum install -y make git tar wget java-1.8.0-ibm-devel.s390x gcc gcc-c++ patch libzip-devel zlib-devel libcurl-devel apr apr-util apr-devel subversion subversion-devel cyrus-sasl-md5 cyrus-sasl-devel python-devel which autoconf automake libtool bzip2   

    ##### Set environment variables
    ```
    export JAVA_HOME=/usr/lib/jvm/java-1.8.0-ibm
    export PATH=/usr/lib/jvm/java-1.8.0-ibm/bin:$PATH
    ```

    With Open JDK:
   
      sudo yum install -y make git tar wget java-1.8.0-openjdk-devel gcc gcc-c++ patch libzip-devel zlib-devel libcurl-devel apr apr-util apr-devel subversion subversion-devel cyrus-sasl-md5 cyrus-sasl-devel python-devel which autoconf automake libtool bzip2
    
  
    ##### Set environment variables
    ```
    export JAVA_HOME=/usr/lib/jvm/java-1.8.0
    export PATH=/usr/lib/jvm/java-1.8.0/bin:$PATH
    ```

* SLES 12

    With IBM SDK:

        sudo zypper install -y wget tar gcc gcc-c++ git patch libzypp-devel libapr1 libapr1-devel subversion subversion-devel cyrus-sasl-devel cyrus-sasl-crammd5 python-devel libclang autoconf automake libtool bzip2   

    Download IBM Java 8 sdk binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/) and follow the instructions as per given in the link. Update JAVA_HOME and PATH accordingly.

* SLES (12 SP1, 12 SP2)

    With IBM SDK:

        sudo zypper install -y wget tar gcc gcc-c++ git patch java-1_8_0-ibm java-1_8_0-ibm-devel libzypp-devel libapr1 libapr1-devel subversion subversion-devel cyrus-sasl-devel cyrus-sasl-crammd5 python-devel libclang autoconf automake libtool bzip2

    ##### Set environment variables
    ```
    export JAVA_HOME=/usr/lib64/jvm/java-1.8.0-ibm
    export PATH=/usr/lib64/jvm/java-1.8.0-ibm/bin:$PATH
    ```

    With Open JDK:
    
        sudo zypper install -y wget tar gcc gcc-c++ git patch java-1_8_0-openjdk-devel libzypp-devel libapr1 libapr1-devel subversion subversion-devel cyrus-sasl-devel cyrus-sasl-crammd5 python-devel libclang autoconf automake libtool bzip2
    
    ##### Set environment variables
    ```
    export JAVA_HOME=/usr/lib64/jvm/java-1.8.0
    export PATH=/usr/lib64/jvm/java-1.8.0/bin:$PATH
    ```
* Ubuntu (16.04, 16.10)

    With IBM SDK:

        sudo apt-get update
        sudo apt-get install -y tar wget git build-essential python-dev  libcurl4-nss-dev libsasl2-dev libsasl2-modules maven libapr1-dev libsvn-dev zlib1g-dev libssl-dev autoconf automake libtool bzip2

    Download IBM Java 8 sdk binary from [IBM Java 8](https://developer.ibm.com/javasdk/downloads/) and follow the instructions as per given in the link. Update JAVA_HOME and PATH accordingly.

    With Open JDK:

        sudo apt-get update
        sudo apt-get install -y tar wget git build-essential python-dev openjdk-8-jdk libcurl4-nss-dev libsasl2-dev libsasl2-modules maven libapr1-dev libsvn-dev zlib1g-dev libssl-dev autoconf automake libtool bzip2
    

    ##### Set environment variables
    ```
    export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-s390x/
    export PATH=/usr/lib/jvm/java-1.8.0-openjdk-s390x/bin:$PATH
    ```

*  Install Maven using the following steps (on RHEL and SLES only)

    ```
    cd /<source_root>/
    wget http://www-us.apache.org/dist/maven/maven-3/3.3.9/binaries/apache-maven-3.3.9-bin.tar.gz
    tar zxvf apache-maven-3.3.9-bin.tar.gz
    export PATH=/<source_root>/apache-maven-3.3.9/bin:$PATH
    ```
*  Docker is a prerequisite for Apache Mesos test cases. Instructions for installing Docker can be found [here](https://www.ibm.com/developerworks/linux/linux390/docker.html). 
   
*   Set environment variables only for IBM SDK:
    ```
    export JVM_DIR=$JAVA_HOME/jre/lib/s390x/default
    export JAVA_TEST_LDFLAGS="-L$JVM_DIR -R$JVM_DIR -Wl,-ljvm -ldl"
    export JAVA_JVM_LIBRARY=$JAVA_HOME/jre/lib/s390x/default/libjvm.so
    ```  

##### 1.2) Download source code and apply patch as given below
```
    cd /<source_root>/
    git clone https://github.com/apache/mesos
    cd mesos/
    git checkout 1.2.0
    wget https://reviews.apache.org/r/51053/diff/raw/ -O patch
    git apply patch
```      

##### 1.3) Build and Install Apache Mesos
```
    cd /<source_root>/mesos
    ./bootstrap
    mkdir build
    cd build
    ../configure
    make
    # Install (Optional).
    sudo make install
```

_**NOTE:** In case of Java out of Memory issue while building, do the following modification to file `/<source_root>/mesos/src/java/mesos.pom.in` and run make command again._
```diff
@@ -131,6 +131,7 @@
       <plugin>
         <artifactId>maven-javadoc-plugin</artifactId>
         <configuration>
+          <maxmemory>512m</maxmemory>
           <sourcepath>@abs_top_srcdir@/src/java/src:@abs_top_builddir@/src/java/generated</sourcepath>
           <subpackages>org.apache.mesos</subpackages>
```

## Step 2: Testing (Optional)
_**NOTE:**_
_Test cases need to be executed as root user._

##### 2.1)  Steps to prepare images required for Apache Mesos test cases

Test cases of Apache Mesos uses the following images: alpine, mesosphere/alpine-expect, mesosphere/inky, mesosphere/test-executor, tnachen/test-executor and haosdent/https-server, zhq527725/whiteout. Dockerfiles for each of these images is given below 

* Dockerfile for image **alpine**
    ```
    FROM s390x/busybox

    RUN mkdir /sbin
    RUN ln -s /bin/ifconfig /sbin/ifconfig
    RUN cp /proc/sys/kernel/osrelease /etc/alpine-release
    ```
* Dockerfile for image **mesosphere/alpine-expect**
    ```
    FROM s390x/debian

    RUN apt-get update
    RUN apt-get install -y expect
    ```
* Dockerfile for image **mesosphere/inky**
    ```
    FROM s390x/busybox

    CMD ["inky"]
    ENTRYPOINT ["echo"]
    ```
* Dockerfile for both the images **mesosphere/test-executor** and **tnachen/test-executor** 

    ```
    FROM s390x/debian
    RUN apt-get update
    RUN apt-get install -y wget tar git make libnss-myhostname
    WORKDIR /root
    RUN wget https://storage.googleapis.com/golang/go1.7.1.linux-s390x.tar.gz
    RUN tar -xzf go1.7.1.linux-s390x.tar.gz
    ENV PATH $PATH:/root/go/bin
    ENV GOROOT /root/go
    ENV GOPATH /root
    ENV CC gcc
    RUN mkdir -p src/github.com/mesos/mesos-go
    WORKDIR /root/src
    RUN git clone https://github.com/tnachen/go-mesos.git github.com/mesos/mesos-go
    WORKDIR /root/src/github.com/mesos/mesos-go/examples/
    RUN go get github.com/tools/godep
    ENV PATH $PATH:/root/bin
    RUN godep restore && go install ./...
    RUN sed -i 's/RACE := -race//g' Makefile
    RUN sed -i 's/$(RACE)//g' Makefile
    RUN make
    RUN cp /root/src/github.com/mesos/mesos-go/examples/_output/executor /bin/test-executor
    ```

* Dockerfile for image **zhq527725/whiteout**
    ```
    from s390x/busybox
    RUN mkdir -p /dir1/dir2 && touch /dir1/file1 && touch /dir1/dir2/file2
    RUN rm -rf /dir1/file1 && rm -rf /dir1/dir2 && mkdir /dir1/dir2 && touch /dir1/dir2/file3
    ```
* Steps for building **haosdent/https-server** image

  Before building the Dockerfile, do the following in same folder where Dockerfile exists:

  Create a file https_server.py with following content
    ```
    import BaseHTTPServer
    import SimpleHTTPServer
    import ssl
    import sys


    if __name__ == "__main__":
      httpd = BaseHTTPServer.HTTPServer(
        ('127.0.0.1', int(sys.argv[1])),
        SimpleHTTPServer.SimpleHTTPRequestHandler)

      httpd.socket = ssl.wrap_socket(
        httpd.socket,
        certfile='server.pem',
        server_side=True)

      httpd.serve_forever()
    ```

  Create server.pem with following content:

    ```
    -----BEGIN RSA PRIVATE KEY-----
    MIICXQIBAAKBgQCgGTlWo83TAEdd+1ZzlFJ0cBWgc9jEiHh6RML/jBCt4dgMZz4a
    sAhaqH1ixQ0AYTB3+d7ZDld44SeEyQFu4qgRcj8a/tTcPfttIVCqUGj1KdYWpD4N
    MQbUt3cj9H2kVoaq1F5ApyNk/Borfku3v9YWh+c1dfUPdVqT+sIFPIX2SwIDAQAB
    AoGAIG07edrvo18ZFWYE2qAeG0tgdgFA1H23uTwYKt5Zun5V3h1DLPCeoI4j5092
    FK+au5I2mswW13rzICf+TFFILP5R2HL/PfxfpBMJMDZDy9Ja6tszlamLGIvxlmWn
    Xij+r/0L690bzebPW6Grd2s1TrUq6aGlWyBEnE26LlRTT1ECQQDVR5IqYKLVzWXA
    erYxktTPfuqZj2fsHFERr6eOTcWczW3BOTJqxXPPANScYaGc9WVAd5qnZOTkNu3I
    hcHbACeXAkEAwCqqaNhWV9Umr3WAG4TkkF15c+WrsFyvQIat0var/yy93uHE5Cj2
    t/ifQvphm6GrBXJ7b/doXbCUNx/pde8dbQJAd1Eq/HpDnsjh++SquOEkHVErfe00
    fmr5D6PtYTcxLp/enxKYmhMMzunwB+y2tVCz7HT9GFjhlKsGLABoi1Ry0QJBAKdE
    /CxjE1VE7nWQG8DYfnPDSbK+WiIbq1jJYojdun1VnrhhYRcRKSCeQ1Lzyv7DTLBj
    JFsjyi6zQ3BwULEdQEkCQQC3BUoKbUDi4CUH0V+p6FFAJVoAEuIV/GX1a03pGiib
    hP9eoKD08gRlSj772sQKyrfNK4J/prLtX30aeRn1ILtt
    -----END RSA PRIVATE KEY-----
    -----BEGIN CERTIFICATE-----
    MIICsDCCAhmgAwIBAgIJAIcG8BB4N957MA0GCSqGSIb3DQEBBQUAMEUxCzAJBgNV
    BAYTAkFVMRMwEQYDVQQIEwpTb21lLVN0YXRlMSEwHwYDVQQKExhJbnRlcm5ldCBX
    aWRnaXRzIFB0eSBMdGQwHhcNMTYxMDI3MTQ1NzM2WhcNMTcxMDI3MTQ1NzM2WjBF
    MQswCQYDVQQGEwJBVTETMBEGA1UECBMKU29tZS1TdGF0ZTEhMB8GA1UEChMYSW50
    ZXJuZXQgV2lkZ2l0cyBQdHkgTHRkMIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKB
    gQCgGTlWo83TAEdd+1ZzlFJ0cBWgc9jEiHh6RML/jBCt4dgMZz4asAhaqH1ixQ0A
    YTB3+d7ZDld44SeEyQFu4qgRcj8a/tTcPfttIVCqUGj1KdYWpD4NMQbUt3cj9H2k
    Voaq1F5ApyNk/Borfku3v9YWh+c1dfUPdVqT+sIFPIX2SwIDAQABo4GnMIGkMB0G
    A1UdDgQWBBSfMj4YNnSRjO2M6tEkcbzDYdo0NTB1BgNVHSMEbjBsgBSfMj4YNnSR
    jO2M6tEkcbzDYdo0NaFJpEcwRTELMAkGA1UEBhMCQVUxEzARBgNVBAgTClNvbWUt
    U3RhdGUxITAfBgNVBAoTGEludGVybmV0IFdpZGdpdHMgUHR5IEx0ZIIJAIcG8BB4
    N957MAwGA1UdEwQFMAMBAf8wDQYJKoZIhvcNAQEFBQADgYEAbp6zbaSSuns+7yfa
    EP5zxWnNZ94MUenBbX+xvDDBo+x9eQP1rxzP+G0QY0jTuljUdA4ySwCsNczUlDNw
    lzP9uBHGiSfBGPKDumRgX003YoGT4W1DTutcF9bPZdQuL04ZdcpsOEsq/Cr0aavB
    XtU/09NhY7tYwT/nNgxzVM+CNVo=
    -----END CERTIFICATE-----
    ```

    Assign proper permission to above created files
    ```
    chmod +x https_server.py
    chmod 600 server.pem
    ```

    Dockerfile for image **haosdent/https-server**

    ```
    FROM s390x/debian
    RUN apt-get update
    RUN apt-get install -y wget tar xz-utils gcc make patch tcl-tls libssl-dev
    RUN wget https://www.python.org/ftp/python/2.7.13/Python-2.7.13.tar.xz
    RUN tar -xvf Python-2.7.13.tar.xz
    WORKDIR /Python-2.7.13
    RUN ./configure --prefix=/usr/ --exec-prefix=/usr/
    RUN make
    RUN make install
    WORKDIR /tmp
    ADD https_server.py ./
    ADD server.pem ./
    ```

* Command to create image from Dockerfile is
    ```
    docker build -t <name_of_image> .
    ```

* Steps to save images to `/opt/docker/images`
    ``` 
    mkdir -p /opt/docker/images
    docker pull s390x/debian
    mkdir -p /opt/docker/images/s390x
    docker save s390x/debian >> /opt/docker/images/s390x/debian.tar
    # Save alpine image created in previous step
    docker save alpine >> /opt/docker/images/alpine.tar
    # Save the mesosphere/inky image created in previous step
    mkdir -p /opt/docker/images/mesosphere
    docker save mesosphere/inky >> /opt/docker/images/mesosphere/inky.tar
    mkdir -p /opt/docker/images/haosdent/
    docker save haosdent/https-server >> /opt/docker/images/haosdent/https-server.tar
    mkdir -p /opt/docker/images/zhq527725/
    docker save zhq527725/whiteout  >> /opt/docker/images/zhq527725/whiteout.tar
    docker pull s390x/hello-world
    docker tag s390x/hello-world hello-world
    docker save hello-world >> /opt/docker/images/hello-world.tar 
    ```

##### 2.2) Modify the following files as given below

* Modify `/<source_root>/mesos/src/linux/ldcache.cpp`

    ```diff
    @@ -117,7 +117,7 @@ struct HeaderNew

     struct EntryNew
     {
    -  int16_t flags;        // Flags bits determine arch and library type.
    +  int32_t flags;        // Flags bits determine arch and library type.
       uint32_t key;         // String table index.
    ```

* Modify `/<source_root>/mesos/src/slave/cmake/FindCurl.cmake`
    ```diff
    @@ -51,7 +51,10 @@ find_path(CURL_INCLUDE_DIR curl.h ${POSSIBLE_CURL_INCLUDE_DIRS})
     set(POSSIBLE_CURL_LIB_DIRS
       ${POSSIBLE_CURL_LIB_DIRS}
       /usr/lib
    -  /usr/lib/x86_64-linux-gnu
    +  /usr/lib64,
    +  /lib,
    +  /lib64/,
       /usr/local/lib
       )
    ```
* Modify `/<source_root>/mesos/src/slave/flags.cpp`
    ```diff
    @@ -154,7 +154,7 @@ mesos::internal::slave::Flags::Flags()
           "registry server url (i.e: `https://registry.docker.io`), or a local\n"
           "path (i.e: `/tmp/docker/images`) in which Docker image archives\n"
           "(result of `docker save`) are stored.",
    -      "https://registry-1.docker.io");
    +      "/opt/docker/images");

       add(&Flags::docker_store_dir,
           "docker_store_dir",
    ```
* Modify `/<source_root>/mesos/src/tests/containerizer/docker_volume_isolator_tests.cpp`
    ```diff
    @@ -881,7 +881,7 @@ TEST_F(DockerVolumeIsolatorTest,

       Image image;
       image.set_type(Image::DOCKER);
    -  image.mutable_docker()->set_name("alpine");
    +  image.mutable_docker()->set_name("s390x/debian");

       ContainerInfo containerInfo;
       containerInfo.set_type(ContainerInfo::MESOS);
    @@ -1021,7 +1021,7 @@ TEST_F(DockerVolumeIsolatorTest,

       Image image;
       image.set_type(Image::DOCKER);
    -  image.mutable_docker()->set_name("alpine");
    +  image.mutable_docker()->set_name("s390x/debian");

       ContainerInfo containerInfo;
       containerInfo.set_type(ContainerInfo::MESOS);

    ```
* Modify `/<source_root>/mesos/src/tests/containerizer/provisioner_docker_tests.cpp`
    ```diff
    @@ -496,7 +496,7 @@ TEST_F(ProvisionerDockerPullerTest, ROOT_INTERNET_CURL_SimpleCommand)

       Image image;
       image.set_type(Image::DOCKER);
    -  image.mutable_docker()->set_name("library/alpine");
    +  image.mutable_docker()->set_name("s390x/debian");

       ContainerInfo* container = task.mutable_container();
       container->set_type(ContainerInfo::MESOS);
    @@ -839,7 +839,7 @@ TEST_F(ProvisionerDockerPullerTest, ROOT_INTERNET_CURL_ImageDigest)

       Image image;
       image.set_type(Image::DOCKER);
    -  image.mutable_docker()->set_name("library/alpine@" + digest);
    +  image.mutable_docker()->set_name("s390x/debian");

       ContainerInfo* container = task.mutable_container();
       container->set_type(ContainerInfo::MESOS);

    ```
* Modify `/<source_root>/mesos/src/tests/containerizer/runtime_isolator_tests.cpp`
    ```diff
    @@ -399,7 +399,7 @@ TEST_F(DockerRuntimeIsolatorTest, ROOT_INTERNET_CURL_NestedSimpleCommand)
           v1::createCommandInfo("/bin/ls", {"ls", "-al", "/"}));

       taskInfo.mutable_container()->CopyFrom(
    -      v1::createContainerInfo("library/alpine"));
    +      v1::createContainerInfo("s390x/debian"));

       Future<Event::Update> updateRunning;
       EXPECT_CALL(*scheduler, update(_, _))

    ```
* Modify `/<source_root>/mesos/src/tests/health_check_tests.cpp`
    ```diff
    @@ -1497,7 +1497,7 @@ TEST_F(HealthCheckTest, ROOT_INTERNET_CURL_HealthyTaskViaHTTPWithContainerImage)

       // Use Netcat to launch a HTTP server.
       const string command = strings::format(
    -      "nc -lk -p %u -e echo -e \"HTTP/1.1 200 OK\r\nContent-Length: 0\r\n\"",
    +      "nc -ll -p %u -e echo -e \"HTTP/1.1 200 OK\r\nContent-Length: 0\r\n\"",
           testPort).get();

       TaskInfo task = createTask(offers.get()[0], command);
    @@ -1674,7 +1674,7 @@ TEST_F(HealthCheckTest, ROOT_INTERNET_CURL_HealthyTaskViaTCPWithContainerImage)

       // Use Netcat to launch a HTTP server.
       const string command = strings::format(
    -      "nc -lk -p %u -e echo -e \"HTTP/1.1 200 OK\r\nContent-Length: 0\r\n\"",
    +      "nc -ll -p %u -e echo -e \"HTTP/1.1 200 OK\r\nContent-Length: 0\r\n\"",
           testPort).get();

       TaskInfo task = createTask(offers.get()[0], command);
    @@ -1770,7 +1770,7 @@ TEST_F(HealthCheckTest, ROOT_DOCKER_DockerHealthyTaskViaHTTP)

       // Use Netcat to launch a HTTP server.
       const string command = strings::format(
    -      "nc -lk -p %u -e echo -e \"HTTP/1.1 200 OK\r\nContent-Length: 0\r\n\"",
    +      "nc -ll -p %u -e echo -e \"HTTP/1.1 200 OK\r\nContent-Length: 0\r\n\"",
           testPort).get();

       TaskInfo task = createTask(offers.get()[0], command);
    @@ -2029,7 +2029,7 @@ TEST_F(HealthCheckTest, ROOT_DOCKER_DockerHealthyTaskViaTCP)

       // Use Netcat to launch a HTTP server.
       const string command = strings::format(
    -      "nc -lk -p %u -e echo -e \"HTTP/1.1 200 OK\r\nContent-Length: 0\r\n\"",
    +      "nc -ll -p %u -e echo -e \"HTTP/1.1 200 OK\r\nContent-Length: 0\r\n\"",
           testPort).get();

       TaskInfo task = createTask(offers.get()[0], command);

    ```
* Modify `/<source_root>/mesos/src/tests/containerizer/docker_containerizer_tests.cpp`
    ```diff
    @@ -3977,7 +3977,7 @@ TEST_F(DockerContainerizerTest, ROOT_DOCKER_NoTransitionFromKillingToRunning)
       // Launch a HTTP server until SIGTERM is received, then sleep for
       // 15 seconds to let the health check fail.
       const string command = strings::format(
    -      "trap \"sleep 15\" SIGTERM && nc -lk -p %u -e echo",
    +      "trap \"sleep 15\" SIGTERM && nc -ll -p %u -e echo",
           testPort).get();

       TaskInfo task = createTask(offers->front(), command);

    ```

##### 2.3) Run test cases
```
cd /<source_root>/mesos/build
make check -k
```

_**NOTE:**_ 
 
_1. In case of any test case failures, execute the failed test case individually as given below_

```
cd /<source_root>/mesos/build
./bin/mesos-tests.sh --gtest_filter=<test_case>
```

_2. If the docker containers on your machine takes longer time to release the resources after exiting, then are chances of following 2 test case failures: ```DockerContainerizerTest.ROOT_DOCKER_NC_PortMapping, DockerTest.ROOT_DOCKER_CheckPortResource```_

_3. In case of the following test case failures: ```CgroupsAnyHierarchyWithCpuMemoryTest.ROOT_CGROUPS_Listen, CgroupsAnyHierarchyMemoryPressureTest.ROOT_IncreaseRSS``` execute ```swapoff -a``` command on your machine._

_4. If many test case failures related to ```LinuxFilesystemIsolatorTest``` occurs, there will be folders with patterns like ```dRmDeG```, ```p2Bc9U```, ```mesos-ALxExf``` accumulated in ```/tmp``` folder. Please delete such folders and execute the failed test cases individually._

_5. If you find test case failure related to slave showing following error message, this could be because of slow response of docker, try to restart docker service and try executing these test case individually._
```
    Value of: (response).get().status
    Actual: "503 Service Unavailable"
    Expected: OK().status
    Which is: "200 OK"
    Agent has not finished recovery
```

_6. Make sure ```/etc/hosts``` file have entry with following details: 
```<ipaddress> <Fully Qualified Domain Name> <hostname>```_

_7.```ContainerizerTest.ROOT_CGROUPS_BalloonFramework``` test case fails if 5432 port is already in use. Port can be changed in file ```/<source_root>/mesos/src/tests/balloon_framework_test.sh```_

_8. There are chances that ```CgroupsAnyHierarchyMemoryPressureTest.ROOT_IncreaseRSS``` test case might fail.
https://issues.apache.org/jira/browse/MESOS-3160_

_9. There are chances that ```FaultToleranceTest.FrameworkReregister``` test case might fail. Use patch from
https://issues.apache.org/jira/browse/MESOS-7029_

## Step 3: Run Apache Mesos
##### 3.1) Start master
```
cd /<source_root>/mesos/build
sudo ./bin/mesos-master.sh --ip=<ip_address> --work_dir=/var/lib/mesos
```
_**NOTE:**  Ensure work directory exists and has required permissions_

##### 3.2) Start slave
```
cd /<source_root>/mesos/build
sudo ./bin/mesos-agent.sh --master=<ip_address>:5050 --work_dir=/var/lib/mesos
```

##### 3.3) Web UI

Open "http://\<ip_address\>:5050" in your browser.

## Reference:

[http://mesos.apache.org/](http://mesos.apache.org/)