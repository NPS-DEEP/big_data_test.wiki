# Image to Avro

Many approaches are available but are not efficient.  To be efficient:

* Read HDFS blocks on data-local nodes and store compressed Avro in data-local records in a distributed DB.

But we will not use a DB, we will create one Avro container file per media image.  To do this, we must direct all Avro output to one HDFS Client which will store the Avro container file in the HDFS Data Nodes.  To have one Avro container file per media image, we process media images individually.  There are two ways to do this:

1. Using multiple executors, read HDFS blocks on data-local nodes, convert data into compressed Avro records, put the records into an RDD, then channel the RDD to the HDFS Client for storage.
1. Using one executor, iteratively read HDFS blocks and for each block, iteratively create and store data blocks into an Avro container file in HDFS.

I chose (2) because it is easier to keep executors busy, is easier to store Avro metadata such as the media file hash, and requires less network flow transactions.

The Spark Image to Avro code is under the `image_to_avro` directory.
