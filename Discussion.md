# Spark Byte Count 2

Please refer to files `SparkByteCount2.java` and `build.gradle`.

## Workflow in `main`
* Get the list of files in Hadoop to process, and put it into the Hadoop job configuration.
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
        * Iterate reading the split in smallish buffers and calculate the split's `ByteHistogram`.  Use smallish buffers because reading the whole split at once will blow up the heap.


  My `SplitFileRecordReader`


## SplitFileRecordReader