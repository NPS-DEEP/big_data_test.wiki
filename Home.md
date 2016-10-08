Welcome to the big_data_test wiki!

Goal: Produce histogram of bytes in an HDFS-distributed file.

Setup: Pseudo-Distributed Operation, https://hadoop.apache.org/docs/r2.7.2/hadoop-project-dist/hadoop-common/SingleCluster.html

Current trouble: memory error.  Tune heap space, process blocks incrementally rather than whole blocks at once.
