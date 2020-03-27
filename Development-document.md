# Kylin on Parquet Development Document
## Source code
```shell
git clone https://github.com/Kyligence/kylin-on-parquet-v2.git
# Compile 
mvn clean install -DskipTests
```

## Modules
* kylin-spark-project  
  All parquet related code
  * kylin-spark-engine  
  cube build engine
  * kylin-spark-common  
  commont utils
  * kylin-spark-metadata  
  parquet metadata
  * kylin-spark-query 
  query engine
  * kylin-spark-test    
    integration test cases
* parquet-assemly  
  package the job jar 

## Environment
* Download spark(Not support community version)
  ```bash
  # spark version is spark-2.4.1-os-kylin-r3
  ${SOURCE_CODE_HOME}/build/script/download-spark.sh
  ```
  
* If you submit Spark job through VPN service，you may need to change the following property which in ${SPARK_HOME}/spark-env.sh 
  ```bash
  #or add as system envirionment property
  SPARK_LOCAL_IP=${VPN_LOCAL_IP}
  ```

  
## Debug
There are two ways to debug locally without connecting with sandbox
* UT
   All test cases support debug with local metadata. Such as cube build UT SparkCubingJobTest whose path is ${KYLIN_SOURCE_ROOT}/kylin-spark-project/kylin-spark-engine/src/test/java/org/apache/kylin/engine/spark/job/SparkCubingJobTest.java
   * testBuildJob()  
   build cube and check parquet file

   * testBuildTwoSegmentsAndMerge()  
   merge two segments and check parquet file
* Debug with tomcat

