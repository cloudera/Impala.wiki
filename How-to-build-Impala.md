**These instructions are out of date. See [Building Impala on the Apache Wiki](https://cwiki.apache.org/confluence/display/IMPALA/Building+Impala)**




First make sure you have all the [[prerequisites|Build prerequisites]] for Impala installed and ready.

If compilation fails, check if the issue is listed on the [[Problems During Compilation|Problems-During-Compilation]] page.

## Checkout Impala locally

    git clone  https://github.com/cloudera/Impala.git

## Building Impala

Make sure you have set up the Impala environment by running from the root of your Impala directory:

    source bin/impala-config.sh

##### Building Impala for the first time


The first time only, do:

    ${IMPALA_HOME}/buildall.sh -noclean -skiptests -build_shared_libs -format

The `-format` parameter tells the script to create the Hive metastore and format the HDFS namenode, as well as produce the configuration for the rest of the cluster. Internally, Impala uses CMake as a build configuration tool, so you can invoke the `cmake` command manually to pass a custom set of parameters to cmake. The typical command line would look like this from the Impala root directory:

    cmake . -DCMAKE_BUILD_TYPE=Debug -DBUILD_SHARED_LIBS=ON -DCMAKE_TOOLCHAIN_FILE=./cmake_modules/toolchain.cmake

To use a different build generator, like for example Ninja pass the `-G` flag like this:

    cmake . -GNinja -DCMAKE_BUILD_TYPE=Debug -DBUILD_SHARED_LIBS=ON -DCMAKE_TOOLCHAIN_FILE=./cmake_modules/toolchain.cmake

##### Building Impala subsequently

After this, you can use 

    ${IMPALA_HOME}/buildall.sh -skiptests -build_shared_libs

##### Building the backend only

If you've only changed the backend (i.e. C++) code, you don't have to do a full `buildall.sh`. Instead, you can simply invoke `make` by default. If you need to change your backend build configuration you can call either

    ${IMPALA_HOME}/bin/make_debug.sh [-notests]

or 

    ${IMPALA_HOME}/bin/make_release.sh [-notests]

These two commands will reconfigure Impala with the appropriate parameters.

##### Building the frontend only

To fully rebuild the Java-side frontend, run:

    cd ${IMPALA_HOME}/fe && mvn clean package dependency:copy-dependencies -DskipTests=true

--- 

### Starting supporting services

    ${IMPALA_HOME}/testdata/bin/run-all.sh

This script starts a full set of local services including HDFS, HBase, Hive and ZooKeeper, amongst other things. If you have trouble starting this script, check the log files in `${IMPALA_HOME}/cluster_logs/` for clues.

### Starting the Impala cluster

The following command will start an Impala cluster with 3 Impala demons, one Statestore and one Catalog demon.

    ${IMPALA_HOME}/bin/start-impala-cluster.py

### Check that everything's working

    (15:21:20@desktop) ~/src/cloudera/impala (cdh5-2.2.0_5.4.x) $ impala-shell.sh -q"SELECT version()"
    Starting Impala Shell without Kerberos authentication
    Connected to localhost:21000
    Server version: impalad version 2.2.0-INTERNAL DEBUG (build 47c90e004aecb928a37b926080098d30b96b4330)
    Query: select version()
    +---------------------------------------------------------------------------------------+
    | version()                                                                             |
    +---------------------------------------------------------------------------------------+
    | impalad version 2.2.0-INTERNAL DEBUG (build 47c90e004aecb928a37b926080098d30b96b4330) |
    | Built on Sun, Mar 22 15:22:57 PDT 2015                                                |
    +---------------------------------------------------------------------------------------+
    Fetched 1 row(s) in 0.05s