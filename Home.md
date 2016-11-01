Welcome to the big_data_test wiki!

**big_data_test** contains one or more prototype tests for processing big data on a Hadoop cluster.



# Download
Clone from GitHub:

    git clone https://github.com/NPS-DEEP/big_data_test.git

# Setup
* For Pseudo-Distributed Operation see https://hadoop.apache.org/docs/r2.7.2/hadoop-project-dist/hadoop-common/SingleCluster.html.

# Prototypes
## Byte Count
The `bytecount/` directory contains code for producing a histogram of bytes for files under a directory.  It may be ported to use Spark instead of MapReduce.

## Spark Byte Count
The `spark_bytecount/` directory contains the Spark port of Byte Count.

## Spark Byte Count 2
The `spark_bytecount2/` directory contains the second generation of Spark Byte Count.

# Discussion
Please see [[Discussion]].
