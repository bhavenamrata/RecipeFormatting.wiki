# Building TensorFlow

The instructions provided below specify the steps to build TensorFlow version 1.4.1 on Linux on IBM Z for the following distributions:  

* Ubuntu (16.04, 17.10)


### _**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


## Step 1: Building and Installing TensorFlow v1.4.1
 
#### 1.1) Install the dependencies

  * Ubuntu 16.04
 ```shell
  sudo apt-get update  
  sudo apt-get install -y pkg-config zip g++ zlib1g-dev unzip git vim tar wget automake autoconf libtool make curl maven openjdk-8-jdk python-pip python-virtualenv python-numpy swig python-dev libcurl3-dev python-mock python-scipy bzip2 glibc* python-sklearn   
  sudo easy_install pip  
  sudo pip install wheel backports.weakref portpicker futures grpc enum34  
 ```

 * Ubuntu 17.10
 ```shell
  sudo apt-get update  
  sudo apt-get install -y pkg-config zip g++ zlib1g-dev unzip git vim tar wget automake autoconf libtool make curl maven openjdk-8-jdk python-pip python-virtualenv python-numpy swig python-dev libcurl3-dev python-mock python-scipy bzip2 glibc*  
  sudo easy_install pip  
  sudo pip install wheel backports.weakref portpicker futures grpc scikit-learn enum34   
 ```

#### 1.2)  Build Bazel

* Download Bazel 
  ```shell
   cd /<source_root>/
   mkdir bazel && cd bazel
   wget https://github.com/bazelbuild/bazel/releases/download/0.10.0/bazel-0.10.0-dist.zip
   unzip bazel-0.10.0-dist.zip 
   chmod -R +w .
  ```

* Build Bazel

  ```shell
  bash ./compile.sh
  export PATH=$PATH:/<source_root>/bazel/output/
  ```  

  _**Note:** While building Bazel, if build fails with an error `java.lang.OutOfMemoryError: Java heap space `, add below java options in `scripts/bootstrap/compile.sh`:_  

  ```diff
  - run "${JAVAC}" -classpath "${classpath}" -sourcepath "${sourcepath}" \
  + run "${JAVAC}" -J-Xms1g -J-Xmx1g -classpath "${classpath}" -sourcepath "${sourcepath}" \
  ```  

#### 1.3)  Build TensorFlow

* Download source code
  ```shell
  cd /<source_root>/
  git clone https://github.com/linux-on-ibm-z/tensorflow
  cd tensorflow
  git checkout v1.4.1-s390x
  ```  

* Configure (without GPU support)  

  ```shell
  ./configure  
  You have bazel 0.10.0- (@non-git) installed.  
  Please specify the location of python. [Default is /usr/bin/python]:  
  Found possible Python library paths:  
    /usr/lib/python2.7/dist-packages  
    /usr/local/lib/python2.7/dist-packages  
  Please input the desired Python library path to use.  Default is [/usr/lib/python2.7/dist-packages]  
  /usr/local/lib/python2.7/dist-packages  
  Do you wish to build TensorFlow with jemalloc as malloc support? [Y/n]: Y  
  jemalloc as malloc support will be enabled for TensorFlow.  

  Do you wish to build TensorFlow with Google Cloud Platform support? [Y/n]: N  
  No Google Cloud Platform support will be enabled for TensorFlow.  

  Do you wish to build TensorFlow with Hadoop File System support? [Y/n]: N  
  No Hadoop File System support will be enabled for TensorFlow.  

  Do you wish to build TensorFlow with Amazon S3 File System support? [Y/n]: N  
  No Amazon S3 File System support will be enabled for TensorFlow.  

  Do you wish to build TensorFlow with XLA JIT support? [y/N]: N  
  No XLA JIT support will be enabled for TensorFlow.  

  Do you wish to build TensorFlow with GDR support? [y/N]: N  
  No GDR support will be enabled for TensorFlow.  

  Do you wish to build TensorFlow with VERBS support? [y/N]: N  
  No VERBS support will be enabled for TensorFlow.  

  Do you wish to build TensorFlow with OpenCL support? [y/N]: N  
  No OpenCL support will be enabled for TensorFlow.  

  Do you wish to build TensorFlow with CUDA support? [y/N]: N  
  No CUDA support will be enabled for TensorFlow.  

  Do you wish to build TensorFlow with MPI support? [y/N]: N  
  No MPI support will be enabled for TensorFlow.  

  Please specify optimization flags to use during compilation when bazel option "--config=opt" is specified [Default is -march=native]:  
  Add "--config=mkl" to your bazel command to build with MKL support.  
  Please note that MKL on MacOS or windows is still not supported.  
  If you would like to use a local MKL instead of downloading, please set the environment variable "TF_MKL_ROOT" every time before build.  
  Configuration finished  
  ```  

##### 1.3.1)  Build without vectorization   
    
     bazel build -c opt  --incompatible_load_argument_is_label=false --incompatible_disallow_uncalled_set_constructor=false  //tensorflow/tools/pip_package:build_pip_package
    
  TensorFlow build will fail with below error when compiling 'closure' which gets downloaded as an external dependency during build:   
  `Closure Rules requires Bazel >=0.4.5 but was 0.10.0- (@non-git)`  
  
  Apply below patch in file `<user_home_dir>/.cache/bazel/_bazel_test/24685d064c07f7346b48c2d13ec3ad69/external/io_bazel_rules_closure/closure/repositories.bzl`:      
  ```diff  
  diff --git a/closure/repositories.bzl b/closure/repositories.bzl
  index a02bb94..4584f6c 100644
  --- a/closure/repositories.bzl
  +++ b/closure/repositories.bzl
  @@ -181,7 +181,7 @@ def _parse_bazel_version(bazel_version):
     # Turn "release" into a tuple of strings
     version_tuple = ()
     for number in parts[0].split("."):
  -    version_tuple += (str(number),)
  +    version_tuple += (int(number),)
     return version_tuple
    
     # MAINTAINERS
  ```  

  Restart the build:   
     
     bazel build -c opt  --incompatible_load_argument_is_label=false --incompatible_disallow_uncalled_set_constructor=false  //tensorflow/tools/pip_package:build_pip_package   
        

##### 1.3.2)  Build with vectorization on z13 and higher (Optional)   

* Build and install gcc 6.3.0
  * Get gcc source code  
    ```shell
    cd /<source_root>/
    wget ftp://gcc.gnu.org/pub/gcc/releases/gcc-6.3.0/gcc-6.3.0.tar.gz  
    tar -xvzf gcc-6.3.0.tar.gz  
    cd gcc-6.3.0/  
    ./contrib/download_prerequisites  

    cd /<source_root>/  
    mkdir gcc_build  
    cd gcc_build/  
    ../gcc-6.3.0/configure --prefix="/opt/gcc" --enable-shared --with-system-zlib --enable-threads=posix --enable-__cxa_atexit --enable-checking --enable-gnu-indirect-function --enable-languages="c,c++" --disable-bootstrap --disable-multilib  

    ```
    _**Note:** By changing the prefix, you can specify a different installation directory. Make sure to use the same directory in below commands_  
    _**Note:** Modify `/<source_root>/gcc-6.3.0/gcc/ubsan.c` file as per below patch `only on Ubuntu 17.10` before building:_   
    ```diff
    --- a/gcc/ubsan.c
    +++ b/gcc/ubsan.c
    @@ -1471,7 +1471,7 @@ ubsan_use_new_style_p (location_t loc)
  
       expanded_location xloc = expand_location (loc);
       if (xloc.file == NULL || strncmp (xloc.file, "\1", 2) == 0
    -      || xloc.file == '\0' || xloc.file[0] == '\xff'
    +      || xloc.file[0] == '\0' || xloc.file[0] == '\xff'
           || xloc.file[1] == '\xff')
         return false;
    ```   

  * Build and Install 
    ```
    make  
    sudo make install  
    export PATH=/opt/gcc/bin:$PATH  
  
    sudo ln -sf /opt/gcc/bin/gcc /usr/bin/gcc
    export C_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-ibm-linux-gnu/6.3.0/include  
    export CPLUS_INCLUDE_PATH=/opt/gcc/lib/gcc/s390x-ibm-linux-gnu/6.3.0/include  
    sudo ln -sf /opt/gcc/lib64/libstdc++.so.6 /usr/lib/s390x-linux-gnu/libstdc++.so.6  
    ```  

* Build TensorFlow  

  ```shell  
  cd /<source_root>/tensorflow  
  bazel build -c opt  --incompatible_load_argument_is_label=false --incompatible_disallow_uncalled_set_constructor=false  --config=opt  --copt="-mzvector" //tensorflow/tools/pip_package:build_pip_package
   ```    
   
  TensorFlow build will fail with below error when compiling 'closure' which gets downloaded as an external dependency during build:   
  `Closure Rules requires Bazel >=0.4.5 but was 0.10.0- (@non-git)`  
  
  Apply below patch in file `<user_home_dir>/.cache/bazel/_bazel_test/24685d064c07f7346b48c2d13ec3ad69/external/io_bazel_rules_closure/closure/repositories.bzl`:      
  ```diff  
  diff --git a/closure/repositories.bzl b/closure/repositories.bzl
  index a02bb94..4584f6c 100644
  --- a/closure/repositories.bzl
  +++ b/closure/repositories.bzl
  @@ -181,7 +181,7 @@ def _parse_bazel_version(bazel_version):
     # Turn "release" into a tuple of strings
     version_tuple = ()
     for number in parts[0].split("."):
  -    version_tuple += (str(number),)
  +    version_tuple += (int(number),)
     return version_tuple
    
     # MAINTAINERS
  ```  

  Restart the build:   
      
  ```shell  
  bazel build -c opt  --incompatible_load_argument_is_label=false --incompatible_disallow_uncalled_set_constructor=false  --config=opt  --copt="-mzvector" //tensorflow/tools/pip_package:build_pip_package
   ```    

#### 1.4)  Build TensorFlow wheel and install TensorFlow  

  ```shell
   cd /<source_root>/tensorflow
   bazel-bin/tensorflow/tools/pip_package/build_pip_package /tmp/tensorflow_wheel
   sudo pip install /tmp/tensorflow_wheel/tensorflow-1.4.1-cp27-cp27mu-linux_s390x.whl
  ```  

## Step 2: Verify TensorFlow (Optional)  
* Run TensorFlow from command Line   

  ```shell
   $ cd /<source_root>/
   $ python
    >>> import tensorflow as tf
    >>> hello = tf.constant('Hello, TensorFlow!')
    >>> sess = tf.Session()
    >>> print(sess.run(hello))
        Hello, TensorFlow!
    >>> a = tf.constant(10)
    >>> b = tf.constant(32)
    >>> print(sess.run(a + b))
       42
    >>>  
  ```  

## Step 3: Execute Test Suite (Optional)  

* Run complete testsuite  

  ```shell
  bazel --host_jvm_args="-Xms512m" --host_jvm_args="-Xmx1024m" test --test_timeout 300,450,1200,3600  --incompatible_load_argument_is_label=false --incompatible_disallow_uncalled_set_constructor=false  --build_tests_only -- //tensorflow/... -//tensorflow/compiler/...   

  ```
* Run individual test 
  ```shell
  bazel test  -c opt  --incompatible_load_argument_is_label=false --incompatible_disallow_uncalled_set_constructor=false  //tensorflow/<module_name>:<testcase_name>
  ```  
    For example,   
    ```shell
    bazel test  -c opt  --incompatible_load_argument_is_label=false --incompatible_disallow_uncalled_set_constructor=false  //tensorflow/python/kernel_tests:topk_op_test
    ```  
 
  _**Note:**_  
  _1. Below tests are failing in v1.4.1 however they are passing on master:_  
     `//tensorflow/contrib/boosted_trees:gbdt_batch_test`  
     `//tensorflow/python:item_test`   
     
  _2. Below tests fail on s390x as they import saved data which was generated for Little Endian. Hence these failures can be ignored:_   
     `//tensorflow/c:c_api_test`  
     `//tensorflow/cc/saved_model:loader_test`   
     `//tensorflow/contrib/predictor:saved_model_predictor_test`  
     `//tensorflow/contrib/session_bundle:bundle_shim_py_test`  
     `//tensorflow/contrib/session_bundle:bundle_shim_test`  
     `//tensorflow/contrib/session_bundle:session_bundle_py_test`  
     `//tensorflow/contrib/session_bundle:session_bundle_test`  
     `//tensorflow/python/feature_column:feature_column_test`  
     `//tensorflow/core/profiler/internal:tfprof_show_test`  
     `//tensorflow/core/profiler/internal:tfprof_stats_test`  
     `//tensorflow/core/profiler/internal:tfprof_tensor_test`    
     `//tensorflow/go:test`  
     `//tensorflow/java:SavedModelBundleTest`    
     `//tensorflow/python/feature_column:feature_column_test`  
     `//tensorflow/python/kernel_tests:reader_ops_test`   

  _3. Below tests are failing on x86 as well:_     
     `//tensorflow/python/debug:dist_session_debug_grpc_test`  
     `//tensorflow/python/debug:session_debug_grpc_test`  

  _4. Below tests are failing on Ubuntu 17.10 on s390x and x86 as well:_   
     `//tensorflow/core:util_tensor_slice_set_test`  
     `//tensorflow/contrib/lookup:lookup_ops_test`  

  _5. Below tests are failing on s390x and investigation is in progress:_   
     `//tensorflow/contrib/image:image_ops_test`  
     `//tensorflow/core/util/tensor_bundle:tensor_bundle_test`  
     `//tensorflow/python/kernel_tests:decode_raw_op_test`  
     `//tensorflow/python/kernel_tests:fft_ops_test`  
     `//tensorflow/python:nn_test`   
     `//tensorflow/contrib/layers:normalization_test`   


## References:
   https://www.tensorflow.org/  
   http://bazel.io/  
   https://github.com/tensorflow/tensorflow   