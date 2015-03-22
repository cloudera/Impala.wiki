First make sure you have all the [[prerequisites|Build prerequisites]] for Impala installed and ready.

## Checkout Impala locally

    git clone  https://github.com/cloudera/Impala.git

## Building Impala

Make sure you have set up the Impala environment by running:

    . ${IMPALA_HOME}/bin/impala-config.sh

##### Building Impala for the first time

The first time only, do:

    ${IMPALA_HOME}/buildall.sh -skiptests -build_shared_libs -format

The `-format` parameter tells the script to create the Hive metastore and format the HDFS namenode, as well as produce the configuration for the rest of the cluster.

##### Building Impala subsequently

After this, you can use 

    ${IMPALA_HOME}/buildall.sh -skiptests -build_shared_libs

##### Building the backend only

If you've only changed the backend (i.e. C++) code, you don't have to do a full `buildall.sh`. Instead, you can use:

    ${IMPALA_HOME}/bin/make_debug.sh [-notests] -build_shared_libs

##### Building the frontend only

To fully rebuild the Java-side frontend, run:

    cd ${IMPALA_HOME}/fe && mvn clean package dependency:copy-dependencies -DskipTests=true

--- 

### Starting supporting services

    ${IMPALA_HOME}/bin/testdata/run-all.sh

### Starting the Impala cluster

The following command will start an Impala cluster with 3 Impala demons, one Statestore and one Catalog demon.

    ${IMPALA_HOME}/bin/start-impala-cluster.sh