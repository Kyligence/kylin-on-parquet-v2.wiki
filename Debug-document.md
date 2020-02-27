# Kylin on parquet开发文档
## Maven配置 
下载配置文件[settings.xml.aliyun](https://olapio.atlassian.net/wiki/download/attachments/2883590/settings.xml.aliyun?version=2&modificationDate=1567406479923&cacheVersion=1&api=v2)到本地，放置在~/.m2路径（或其他maven路径）; 如果jenkins是用的jenkins账户，home目录是/var/lib/jenkins/
建立软连接启用该配置文件：
```shell
cd ~/.m2
wget https://olapio.atlassian.net/wiki/download/attachments/2883590/settings.xml.aliyun?version=2&modificationDate=1567406479923&cacheVersion=1&api=v2
ln -s settings.xml.aliyun settings.xml
```
## 获取源码
```shell
git clone https://github.com/Kyligence/kylin-on-parquet-v2.git -b build-engine_v2
# 编译安装(因为KE代码并没有遵守CheckStyle规范，目前还在做)
 mvn clean install -Dcheckstyle.skip=true -DskipTests
```

## 核心module介绍
* kylin-spark-project  所有包含parquet相关的代码
  * kylin-spark-engine  parquet构建相关代码
  * kylin-spark-common  通用的组件(目前还没什么东西)
  * kylin-spark-metadata  parquet相关metadata以及与kylin metadata的convert接口相关代码
* parquet-assemly  用于打包parquet构建需要的jar包

## 环境配置
* 下载安装spark
  spark-newten-2.4.1-r17
* 如果提交Spark job到集群上有经过公司VPN的话，需要修改${SPARK_HOME}/spark-env.sh, 加入
  ```bash
  #或者直接添加为系统环境变量
  SPARK_LOCAL_IP=${VPN_LOCAL_IP}
  ```
  
  ![vpn](http://chuantu.xyz/t6/721/1582815735x1031866013.png)
  
## IDEA配置
1. 在IDEA中打开/Users/rupeng.wang/Kyligence/Developments/kylin/kylin-parquet/kylin-spark-project/kylin-spark-engine/src/test/java/org/apache/kylin/engine/spark/job/SparkCubingJobTest.java
2. 运行testBuildJob() 现在是无法直接运行的，还需后续步骤的配置
3. working directory  
   配置为$KYLIN_SOURCE_HOME/kylin-spark-project  
   ![config](http://chuantu.xyz/t6/721/1582815782x1031866013.png)
4. 添加VM option
   ```shell
   -Dkylin.hadoop.conf.dir=/etc/hadoop/conf
   ```
5. kylin.properties
   * Local UT模式(修改${KYLIN_SOURCE_HOME}/examples/test_case_data/localmeta_n/kylin.properties)
     * kylin.env=UT
     * kylin.metadata.url=${KYLIN_SOURCE_HOME}/examples/test_case_data/localmeta_n (绝对路径）
     * kylin.env.hdfs-working-dir=file://${KYLIN_SOURCE_HOME}/examples/test_case_data/localmeta_n(绝对路径）
   * Debug tomcat模式(修改${KYLIN_SOURCE_HOME}/examples/test_case_data/sandbox/kylin.properties)
     * kylin.env=DEV
     * kylin.metadata.url=kylin_metadata@hbase
     * kylin.env.hdfs-working-dir=/kylin
     * kylin.engine.parquet.job-jar=${KYLIN_SOURCE_HOME}/parquet-assembly/target/parquet-assembly-3.0.0-SNAPSHOT-job.jar

## UT介绍
目前build, merge都在SparkCubingJobTest里面
* testBuildJob()  
  build cube and check parquet file

* testBuildTwoSegmentsAndMerge()
  merge two segments and check parquet file