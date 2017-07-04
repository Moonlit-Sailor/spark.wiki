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

