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


