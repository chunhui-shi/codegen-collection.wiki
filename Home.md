# codegen-collection

To collect, compare, and explain codegen infrastructure with examples in open source SQL engines. Currently focus on Drill. But hope to cover other engines as well to understand the state of arts of codegen, vectorized execution engine.

While we assume readers has the basic idea about the logic of each operator, we will look into how the operators actually are built, especially we focus on how the execution code is constructed, and compiled, and embedded into the execution framework with static code. And particularly, I will try to look at how vectorization adds complication into data structure and code logics. And how the engine is trying to obtain performance out of this complexity. I will try to compare the operator implementations in different engines and dig into them to find the tricks/designs that are not exposed/analyzed in literature but could be helpful for future references.

I will try to cover those aspects of vectorization and codegen execution engines:
 
## Drill

In Drill, codegen starts at runtime, when the operator is first time called and newly incoming batch has a new schema(the first batch always has a new schema).

### Filter
- The codegen is called when there is new schema in  [FilterRecordBatch.java](https://github.com/apache/drill/blob/1.14.0/exec/java-exec/src/main/java/org/apache/drill/exec/physical/impl/filter/FilterRecordBatch.java#L99)
- The generated code is derived from template class [FilterTemplate2|4.java](https://github.com/apache/drill/blob/1.14.0/exec/java-exec/src/main/java/org/apache/drill/exec/physical/impl/filter/FilterTemplate2.java) that implements interface [Filterer](https://github.com/apache/drill/blob/1.14.0/exec/java-exec/src/main/java/org/apache/drill/exec/physical/impl/filter/Filterer.java)
- When generate code, also define the transfer pairs. The transfer pairs are to 'pair' the vectors of current operator and vectors of incoming batch. So the vectors of incoming batch will be passed to ouput without extra memory copy. [FilterRecordBatch.generateSV2Filterer](https://github.com/apache/drill/blob/1.14.0/exec/java-exec/src/main/java/org/apache/drill/exec/physical/impl/filter/FilterRecordBatch.java#L145)
- The generated code basically is to evaluate one row each time, [doEval](https://github.com/chunhui-shi/codegen-collection/blob/master/drill/FiltererGen0.java#L29) (generated code) is called in [FilterTemplate2.filterBatchSV2()](https://github.com/apache/drill/blob/1.14.0/exec/java-exec/src/main/java/org/apache/drill/exec/physical/impl/filter/FilterTemplate2.java#L88) function 

### Project

### HashJoin

The logic of typical HashJoin is same: we use the records from build side(right side of join) to build a hash table, then the probe side (left side) kick in, if there is a match found in hash table for a probe record, a joined record is generated to output to downstream operators.

In Drill, the codegen of HashJoin operator starts when the first build side batch come. 
