*be_hbase* provides an email scanner.

# Setup:

* set SPARK_CLASSPATH = \`hbase classpath\` to find hbase-spark classes.
* Remove HADOOP_HOME and all its derivatives.
* Create the relevant table and family name referenced by the demo:

        hbase shell
        create 'rdc_feature_table', 'f'

* Run on cluster:

        gradle run3

* View output:

        hbase shell
        scan 'rdc_feature_table'

* Get table statistics, in particular, look for number of rows:

        hbase org.apache.hadoop.hbase.mapreduce.RowCounter rdc_feature_table

* List available tables

        hbase shell
        list

* Delete a table

        hbase shell
        disable 'test'
        drop 'test'
