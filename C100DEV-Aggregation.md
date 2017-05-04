- The analogy between the aggregation pipeline and UNIX pipes
- Each aggregation stage operator and its semantics
- How documents enter the pipeline, are pass from one stage to another, and returned when the pipeline completes

- The aggregation framework in MongoDB is based on the idea of UNIX pipelining. Each stage done job. A stage accepts a list of documents as input, manipulates the data in some way, and emits output documents, passing them to the next stage.

### Aggregation Stages
- All aggregation stage operators
- The semantics of each stage operator
- The output of each stage of operator
- How to assemble aggregation pipelines to perform specific tasks. Note: the best way to prepare for these types of questions is practice.


- Stages of an aggregation pipeline:
$project: Reshaping of the document : 1-1
$match: Filter document : N-1
$group: aggregate ($sum, $count.. etc) : N-1
$sort : sorting 1-1
$skip: skips the specified number of documents: N-1
$limit: limits the number of documents: N-1
$unwind: normalize: 1-N
$out: output: 1-1
- These stages can appear more than one time the pipeline. It can also apprear in differnt order.


- **$project** 
