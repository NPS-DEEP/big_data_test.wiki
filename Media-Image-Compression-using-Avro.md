# Avro Compression
Avro compression happens in the Avro `DataFileWriter`, below the Avro record layer.  Here is the workflow for writing to Avro:

1. Create a `DataFileWriter` instance.
1. Configure it with your desired Codec.
1. Configure it with your Sync interval.
1. Loop: Create and append records to it.
1. Close it.

Note that compression and Sync markers are controlled by the writer.  They are not applied directly to structures within the records.

### Example Compression
The following shows uncompressed and compressed file sizes for two files:

File | Raw size | Avro size (Snappy)
--- | --- | ---
AE10-001.E01_1470068190 | 40,020,664,320 | 40,037,072,188
AE10–1001.E01_1470087352 | 160,041,885,696 | 89,106,626,856

### Example Performance
The following shows size and timing using test file AE1001-1004.E01_1470083869:

Raw size | Size, Snappy, 64KiB data pieces | Size, Snappy, 128MiB data pieces | Time to read, raw | Time to read, 64KiB data pieces | Time to read, 128MiB data pieces
--- | --- | --- | --- | --- | ---
3,227,148,288 | 1,324,579,467 | 1,322,952,599 | 25s | 30s | 57s

### Conclusion
Based on performance of test file AE1001-1004.E01_1470083869:

* Compression does not yield orders of magnitude smaller data.
* Compression slightly reduces performance because of overhead from using Avro.
* Badly managed Sync points (128MiB data pieces) result in notably slower performance.

# Copy Image to Avro

Many approaches are available but are not efficient.  To be efficient:

* Read HDFS blocks on data-local nodes and store compressed Avro in data-local records in a distributed DB.

But we will not use a DB, we will create one Avro container file per media image.  To do this, we must direct all Avro output to one HDFS Client which will store the Avro container file in the HDFS Data Nodes.  To have one Avro container file per media image, we process media images individually.  There are two ways to do this:

1. Using multiple executors, read HDFS blocks on data-local nodes, convert data into compressed Avro records, put the records into an RDD, then channel the RDD to the HDFS Client for storage.
1. Using one executor, iteratively read HDFS blocks and for each block, iteratively create and store data blocks into an Avro container file in HDFS.

We implement (2) because it is easier to keep executors busy, is easier to store Avro metadata such as the media file hash, and requires less network flow transactions.

The code for this Spark Image to Avro implementation is under the `image_to_avro` directory.

# Scan Avro-encoded Media Image
We run `be_scan` on media images encoded in Avro container files using multiple executors, one per Split.  Recall that splits map to HDFS blocks that are data-local on executors.  Here is the flow for processing a given split on an executor.

1. Open the Avro container file that is to be scanned.
1. Seek to the start of the split that is to be scanned.
1. Seek to the Sync marker in order to position the reader at the start of a record.
1. Loop: Read and scan records until we reach the first Sync marker that is outside this split.

Notes:

* The records do not align exactly on HDFS blocks.
* We read into the next split until we find its first Sync marker.
* We accept a small amount of non-data-local reading into the next split.
* We minimize non-data-loal reading by shortening the data size and by shortening the distance between Sync markers.

The code for this be_scan implementation is under the `be_scan_spark_avro2` directory.
