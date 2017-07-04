Welcome to the spark wiki!
### Customized Offset
use a map to represent offsets  
Map[StreamShards -> shardIterator(String)]  
StreamShards: identifies one shard info(shardId, parentId, etc.) and its corresponding streamId.
shardIterator: a string represents the last iterator string(end of shard) at this time.
### Source Design   
`trait Source  {`  
    `def schema: StructType`  
    `def getOffset: Option[Offset]`  
    `def getBatch(start: Option[Offset], end: Offset): DataFrame`  
    `def commit(end: Offset) : Unit = {}`  
    `def stop(): Unit`  
`}`

* `def schema: StructType`  
return schema that users specify

* `def getOffset: Option[Offset]`  
scan all shards of the stream and get the last iterator(string) of each shard, returned as a map.

* `def getBatch(start: Option[Offset], end: Offset): DataFrame`  
get records between (start, end] and returned as a dataFrame.  
In order to process data parallelized, we customized our own RDD[StreamRecord] to read records from different shards.
Using schema that user provided to package this rdd to DataFrame.  
Because the schema(column name and value type) of StreamRecord columns are self-descriptive, so we can use the value type and user specified schema to do some type check.

* `def stop(): Unit`  
shutdown the client to release resource.
### StreamSourceProvider Design
`trait StreamSourceProvider {`  
  `def sourceSchema(`  
      `sqlContext: SQLContext,`  
      `schema: Option[StructType],`  
      `providerName: String,`  
      `parameters: Map[String, String]): (String, StructType)`  

  `def createSource(`  
      `sqlContext: SQLContext,`  
      `metadataPath: String,`  
      `schema: Option[StructType],`  
      `providerName: String,`  
      `parameters: Map[String, String]): Source`  
`}`  
* `def sourceSchema`  
return source name and user specified schema
* `def createSource`  
construct a new streaming source using user provided schema and some configuration parameters(endpoint, accessKey, instanceId, etc.)