# Running Apache Ignite 
 
### Start single server

  * ```sh
    bin/ignite.sh 
    ```

  * ```sh
    bin/ignite.sh examples/config/example-ignite.xml
    ```

### Auto discovery of new nodes

### Running Hello World

  * Create a Hello World application:
    ```sh
    //program starting#################################################################################################################################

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
    javac -cp "/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-core-2.7.0.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/cache-api-1.0.0.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-shmem-1.0.0.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-indexing/commons-codec-1.11.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-indexing/h2-1.4.197.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-indexing/ignite-indexing-2.7.0.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-indexing/lucene-core-7.4.0.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-indexing/lucene-analyzers-common-7.4.0.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-indexing/lucene-queryparser-7.4.0.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-spring/commons-logging-1.1.1.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-spring/spring-aop-4.3.18.RELEASE.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-spring/spring-beans-4.3.18.RELEASE.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-spring/spring-expression-4.3.18.RELEASE.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-spring/ignite-spring-2.7.0.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-spring/spring-context-4.3.18.RELEASE.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-spring/spring-jdbc-4.3.18.RELEASE.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-spring/spring-core-4.3.18.RELEASE.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-spring/spring-tx-4.3.18.RELEASE.jar" HelloWorld.java
    ```

  * Create class
  ```sh
  jar -cf HelloWorld.jar HelloWorld.class
  ```


  * Run it
  ```sh
  java -cp "/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-core-2.7.0.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/cache-api-1.0.0.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-shmem-1.0.0.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-indexing/commons-codec-1.11.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-indexing/h2-1.4.197.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-indexing/ignite-indexing-2.7.0.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-indexing/lucene-core-7.4.0.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-indexing/lucene-analyzers-common-7.4.0.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-indexing/lucene-queryparser-7.4.0.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-spring/commons-logging-1.1.1.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-spring/spring-aop-4.3.18.RELEASE.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-spring/spring-beans-4.3.18.RELEASE.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-spring/spring-expression-4.3.18.RELEASE.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-spring/ignite-spring-2.7.0.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-spring/spring-context-4.3.18.RELEASE.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-spring/spring-jdbc-4.3.18.RELEASE.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-spring/spring-core-4.3.18.RELEASE.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/ignite-spring/spring-tx-4.3.18.RELEASE.jar:/mnt/data/namrata/ignite_270/apache-ignite-2.7.0-src/libs/HelloWorld.jar" HelloWorld
  ```
