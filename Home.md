# codegen-collection

To collect, compare, and explain codegen infrastructure with examples in open source SQL engines. Currently focus on Drill. But hope to cover other engines as well to understand the state of arts of codegen.

## Drill

### Filter
- The codegen is called when there is new schema in  [FilterRecordBatch.java](https://github.com/apache/drill/blob/1.14.0/exec/java-exec/src/main/java/org/apache/drill/exec/physical/impl/filter/FilterRecordBatch.java#L99)
- The generated code is derived from template class [FilterTemplate2|4.java](https://github.com/apache/drill/blob/1.14.0/exec/java-exec/src/main/java/org/apache/drill/exec/physical/impl/filter/FilterTemplate2.java) that implements interface [Filterer](https://github.com/apache/drill/blob/1.14.0/exec/java-exec/src/main/java/org/apache/drill/exec/physical/impl/filter/Filterer.java)
- When generate code, also define the transfer pairs. The transfer pairs are to 'pair' the vectors of current operator and vectors of incoming batch. So the vectors of incoming batch will be passed to ouput without extra memory copy. [FilterRecordBatch.generateSV2Filterer](https://github.com/apache/drill/blob/1.14.0/exec/java-exec/src/main/java/org/apache/drill/exec/physical/impl/filter/FilterRecordBatch.java#L145)
- The generated code basically is to evaluate one row each time, [doEval](https://github.com/chunhui-shi/codegen-collection/blob/master/drill/FiltererGen0.java#L29) (generated code) is called in [FilterTemplate2.filterBatchSV2()](https://github.com/apache/drill/blob/1.14.0/exec/java-exec/src/main/java/org/apache/drill/exec/physical/impl/filter/FilterTemplate2.java#L88) function 

