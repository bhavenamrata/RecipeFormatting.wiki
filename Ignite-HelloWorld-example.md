# Running Apache Ignite 
 
### Start single server

  * Start node with default configuration from Ignite HOME.  
    ```sh
    bin/ignite.sh 
    ```

  * Start node with custom configuration 
    ```sh
    bin/ignite.sh examples/config/example-ignite.xml
    ```

### Auto discovery of new nodes

### Running Hello World

  * Create a Hello World application:
    ```sh
    import org.apache.ignite.Ignite;
    import org.apache.ignite.IgniteException;
    import org.apache.ignite.Ignition;
    import org.apache.ignite.IgniteCache;
    //import org.apache.ignite.internal.util.spring;
    public class HelloWorld {
    public static void main(String[] args) throws IgniteException {
    try (Ignite ignite = Ignition.start("/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/examples/config/example-ignite.xml")) {
      // Put values in cache.
      IgniteCache<Integer, String> cache = ignite.getOrCreateCache("myCache");
      cache.put(1, "Hello");
      cache.put(2, "World");
      // Get values from cache
      // Broadcast 'Hello World' on all the nodes in the cluster.
      ignite.compute().broadcast(()->System.out.println(cache.get(1) + " " + cache.get(2) + " " +cache.get(3)));
        }
     }
    }

    ```

  * Compile it
  ```sh
    javac -cp ./modules/core/target/ignite-core-2.7.0.jar:./modules/core/target/libs/cache-api-1.0.0.jar:./modules/core/target/libs/ignite-shmem-1.0.0.jar:./modules/indexing/target/libs/commons-codec-1.11.jar:./modules/indexing/target/libs/h2-1.4.197.jar:./modules/indexing/target/ignite-indexing-2.7.0.jar:./modules/indexing/target/libs/lucene-analyzers-common-7.4.0.jar:./modules/indexing/target/libs/lucene-queryparser-7.4.0.jar:./modules/jcl/target/libs/commons-logging-1.1.1.jar:./modules/spring/target/libs/spring-aop-4.3.18.RELEASE.jar:./modules/spring/target/libs/spring-beans-4.3.18.RELEASE.jar:./modules/spring/target/libs/spring-expression-4.3.18.RELEASE.jar:./modules/spring/target/ignite-spring-2.7.0.jar:./modules/spring/target/libs/spring-context-4.3.18.RELEASE.jar:./modules/spring/target/libs/spring-jdbc-4.3.18.RELEASE.jar:./modules/spring/target/libs/spring-core-4.3.18.RELEASE.jar:./modules/spring/target/libs/spring-tx-4.3.18.RELEASE.jar HelloWorld.java
  ```

  * Create jar
  ```sh
  jar -cf HelloWorld.jar HelloWorld.class
  ```


  * Run it
  ```sh
  java -cp ./modules/core/target/ignite-core-2.7.0.jar:./modules/core/target/libs/cache-api-1.0.0.jar:./modules/core/target/libs/ignite-shmem-1.0.0.jar:./modules/indexing/target/libs/commons-codec-1.11.jar:./modules/indexing/target/libs/h2-1.4.197.jar:./modules/indexing/target/ignite-indexing-2.7.0.jar:./modules/indexing/target/libs/lucene-analyzers-common-7.4.0.jar:./modules/indexing/target/libs/lucene-queryparser-7.4.0.jar:./modules/jcl/target/libs/commons-logging-1.1.1.jar:./modules/spring/target/libs/spring-aop-4.3.18.RELEASE.jar:./modules/spring/target/libs/spring-beans-4.3.18.RELEASE.jar:./modules/spring/target/libs/spring-expression-4.3.18.RELEASE.jar:./modules/spring/target/ignite-spring-2.7.0.jar:./modules/spring/target/libs/spring-context-4.3.18.RELEASE.jar:./modules/spring/target/libs/spring-jdbc-4.3.18.RELEASE.jar:./modules/spring/target/libs/spring-core-4.3.18.RELEASE.jar:./modules/spring/target/libs/spring-tx-4.3.18.RELEASE.jar:HelloWorld.jar HelloWorld
  ```
