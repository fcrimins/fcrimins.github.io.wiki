* 3 types of systems at LinkedIn (LI)
  * *online* serving systems (servers)
  * *nearline* streaming systems (real-time)
  * *offline* batch analytics systems (Hadoop in '09)
* Fewer larger Hadoop clusters are better than more smaller clusters
* 1 large prod cluster, 1 large dev cluster (2013)
* Can't have data scientists learning the intricacies of Hadoop
* Worse is Better (WIB)
  * MIT School - everything has to be perfect, acceptable to push complexity to implementation to maintain a perfect API (C/C++)
  * NJ School (Bell Labs) - willing to push responsibilities to user for sake of keeping impl simple (LISP)
* Hadoop is an example of WIB - easy interface, i.e. Map-Reduce (MR), like REST (limited method set)
* Original Hadoop required writing Map-Reduce which was tricky though (especially for data scientists)
* Solution: PIG - higher level interface to Hadoop at Yahoo
* Solution: Hive - same at Facebook
* Lineage of query languages - PIG -> HIVE -> Presto?
* Presto is an MPP (massively parallel processor) database running on top of HDFS
  * Presto ~ Vertica or Greenplum
  * Runs everything as `prestouser` (unlike Spark/Hive/PIG which run as individual userId) but then superimposes authentication/authorization roles on top
  * This implies that UDFs (user defined SQL functions) can't be added w/out vetting in Presto
  * So if you're comfortable with SQL (and its standard built-in UDFs) then there's no reason not to use Presto
* Spark is more efficient caching data to memory as opposed to caching to disk as MR does
  * MR designers knew that this "forced materialization" to disk was a performance problem but they erred on the side of recoverability (persistence) if jobs failed