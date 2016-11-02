# Spark Byte Count 2

Please refer to files `SparkByteCount2.java` and `build.gradle`.

## Workflow in `main`
* Get the list of files in Hadoop to process and put it into the Hadoop job configuration.
* Define the first stage RDD, `rdd` to consist of keys of type `Long` and values of my type `ByteHistogram`.  Input will be the thousands of splits from the list of files in Hadoop.  Output will be about 2.5GiB `rdd` of this:
    * Key: `Long`.
    * Value: my `ByteHistogram` class containing the private array of histograms and the interfaces to make working with `ByteHistogram` easier.

    One `ByteHistogram` object will be created for each split.  It will be generated using `SplitFileRecordReader`, discussed below.
* Define the second stage RDD, `rdd2` to reduce by key.
* Call `rdd2.reduce` to get everything going, resulting in a tuple containing the final total.
* Print the total.
* Save the total to a local file.

## Workflow in `SplitFileRecordReader`
A `SplitFileRecordReader` object is created on a worker for every split to be processed.
The typical work flow for a mapreduce RecordReader is to initialize the environment for processing the split, then to call `boolean nextKeyValue` once for each output the split has to offer.

In our case, we call `nextKeyValue` only once for the split to get our histogram for the byes in the split, then we are done with it.  `SplitFileRecordReader` makes subsequent calls to `nextKeyValue` return `false` because it is done.

We provide getters `getCurrentKey` and `getCurrentValue` so processing can get the single `(long, ByteHistogram` tuple for the split.

Processing for `SplitFileRecordReader` follows:
* Initialization: `initialize`: Record Split metadata and task context data.
* Runtime: `nextKeyValue`:
    * Key is simply `++splitNumber` so the user can control how many nodes keys will fan out to.
    * Value is `ByteHistogram` calculated as follows:
        * Hadoop FileSystem open the path available in the Split metadata.
        * Seek to the start of the split.
        * Iterate reading the split in smallish buffers and calculate the split's `ByteHistogram`.  We use smallish buffers because reading the whole split at once will blow up the heap.

## Configuration
Configurations are applied under `main` as follows:
* `sparkConfiguration.set("log4j.logger.org.apache.spark.scheduler.DAGScheduler", "TRACE");` allows runtime to see completion status for every RDD element, in particular, every split processed.
* `sparkConfiguration.set("fs.hdfs.impl.disable.cache", "true");` https://hadoop.apache.org/docs/r1.0.4/core-default.html, already true?.
* `sparkConfiguration.set("spark.executor.extrajavaoptions", "-XX:+UseConcMarkSweepGC");` Sets this less efficient garbage collector.  Prevents longer delays which can cause disruptive timeouts.
* `sparkConfiguration.set("spark.dynamicAllocation.maxExecutors", "10000");` Limit the number of executors to create.  Unless controlled, Spark iteratively allocates new executors for each split, doubling the number of executors since more splits are available, until it crashes with a stack overflow.
* `sparkConfiguration.set("spark.default.parallelism", "64");` Distribute `rdd` across 64 nodes.  The `rdd` grows to about 2.5G.  Distributing the RDD across multiple nodes causes two things:
    * No one node is burdened by a 2.5G RDD.
    * No one node is burdened by receiving every RDD entry.

    Note that Spark creates overhead for each node we map to.
* `sparkConfiguration.set("spark.driver.maxResultSize", "8g"); // default 1g, may use 2.5g`  Spark must complete building the whole 2.5G RDD before it moves to the next stage which will reduce `rdd`.

## Building and Running Spark Byte Count 2
Type `gradle run3` to build and run the `run3` task.  This spawns a `spark-submit` job with the following configuration:
* `"--master", "yarn"` engages Hadoop YARN.`
* `"--driver-memory", "7g"` gives the driver executor enough memory.
* `"--files", "/home/bdallen/log4j.properties"` supplies the logger property file (does it work?).
* `.jar` is the JAR file all executors will receive.
* The last parameter is for `main`.  It provides the directory containing the files to process.

Gradle is a build automation system somewhat equivalent to GNU `make`.  Unless already performed, `gradle run3` will download resources and will compile code.

