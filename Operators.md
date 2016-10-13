### 1. Comparison Operator:
   * **$eq** - `{<field>:{$eq:<value>}}` 
         * `db.inventory.find({qty:{$eq:20}}) same as db.inventory.find({qty:20})` - select all documents where the value of the qty field equals 20
         * `db.inventory.find({"item.name":{$eq:"ab"}}) same as db.inventory.find({"item.name":"ab"})` - select all documents where the value of the name field in the item document equals "ab".
         * `db.inventory.find({tags:{$eq:"B"}}) same as db.inventory.find({tags:"B"})` - select all documents where the tags array contains an element with the value "B". **Note:** The query will also match documents where the value of the tags field is the string "B".
         * `db.inventory.find({tags:{$eq:["A","B"]}}) same as db.inventory.find({tags:["A","B"]} ` - select all documents where the tags array equals exactly the specified array or the tags array contains an element that equals the array ["A","B"]. **Note** - The tags array can have more items, but it should have the array ["A","B"]. So the output will be
             * Selected: { "_id" : 3, "item" : { "name" : "ij", "code" : "456" }, "qty" : 25, "tags" : [ "A", "B" ] },{ "_id" : 5, "item" : { "name" : "mn", "code" : "000" }, "qty" : 20, "tags" : [ [ "A", "B" ], "C" ] }
             * Not Selected:{ "_id" : 1, "item" : { "name" : "ab", "code" : "123" }, "qty" : 15, "tags" : [ "A", "B", "C" ] },{ "_id" : 2, "item" : { "name" : "cd", "code" : "123" }, "qty" : 20, "tags" : [ "B" ] },{ "_id" : 4, "item" : { "name" : "xy", "code" : "456" }, "qty" : 30, "tags" : [ "B", "A" ] }

   * **$gt** - `{<field>:{$gt:<value>}}` - selects those documents where the value of the field is greater than (i.e. >) the specified value.
          * `db.inventory.update({"carrier.fee":{$gt:2}},{$set:{price:9.99}},{multi:true})` - This update() operation will set the value of the price field in all the document found containing the embedded document carrier whose fee field value is greater than 2.

  * **$gte** - `{<field>:{$gte:<value>}}` - selects the documents where the value of the field is greater than or equal to (i.e. >=) a specified value (e.g. value.)
  * **$lt** - `{<field>:{$lt:<value>}}` - selects those documents where the value of the field is lesser than (i.e. <) the specified value.
  * **$lte** - `{<field>:{$lte:<value>}}` - selects the documents where the value of the field is lesser than or equal to (i.e. <=) a specified value (e.g. value.)
  * **$ne** - `{<field>:{$ne:<value>}}` - selects the documents where the value of the field is not equal (i.e. !=) to the specified value. **This includes documents that do not contain the field. NE is exactly opposite of EQ**
  * **$in** - `{field:{$in:[<value1>,<value2>,...<valueN>]}}` - selects the documents where the value of a field equals any value in the specified array.If the field holds an array, then the $in operator selects the documents whose field holds an array that contains at least one element that matches a value in the specified array.
    * `db.inventory.find({qty:{$in:[5,15]}})` - selects all documents in the inventory collection where the qty field value is either 5 or 15.
    * `db.inventory.find({tags:{$in:["B","C"]}})` - selects all documents where the tags field holds an array with at least one element matching either "B" or "C"
    * `db.inventory.find({tags:{$in:[/^be/,/^sc/]}})` - This query selects all documents in the inventory collection where the tags field holds an array that contains at least one element that starts with either be or sc. **Note** The $in operator can specify matching values using regular expressions of the form /pattern/. You cannot use $regex operator expressions inside an $in.

  * **$nin** - `{field:{$nin:[<value1>,<value2>,...<valueN>]}}` - selects the documents where the field value is not in the specified array or the field does not exist.

### 2. Logical Operator:
  * **$or** - `{$or:[{<expression1> },{<expression2>},...,{<expressionN>}]}`- operator performs a logical OR operation on an array of two or more <expressions> and selects the documents that satisfy at least one of the <expressions>. 
    * `db.inventory.find({$or:[{qty:{$lt:20}},{sale:false}]})` - select all documents in the inventory collection where either the qty field value is less than 20 or the sale field value equals false.
    * **Note** When evaluating the clauses in the $or expression, MongoDB either performs a collection scan or, if all the clauses are supported by indexes, MongoDB performs index scans. That is, for MongoDB to use indexes to evaluate an $or expression, all the clauses in the $or expression must be supported by indexes. Otherwise, MongoDB will perform a collection scan.
    * **Note** If $or includes a $text query, all clauses in the $or array must be supported by an index. This is because a $text query must use an index, and $or can only use indexes if all its clauses are supported by indexes. If the $text query cannot use an index, the query will return an error.
  * **$and** - `{$and:[{<expression1> },{<expression2>},...,{<expressionN>}]}`- performs a logical AND operation on an array of two or more expressions (e.g. <expression1>, <expression2>, etc.) and selects the documents that satisfy all the expressions in the array. The $and operator uses short-circuit evaluation. If the first expression (e.g. <expression1>) evaluates to false, MongoDB will not evaluate the remaining expressions.
    * **NOTE** MongoDB provides an implicit AND operation when specifying a comma separated list of expressions. Using an explicit AND with the $and operator is necessary when the same field or operator has to be specified in multiple expressions.
    * `db.inventory.find({$and:[{price:{$ne:1.99}},{price:{$exists:true}}]}) same as db.inventory.find({price:{$ne:1.99,$exists:true}})`
    * `db.inventory.find({$and :[{$or:[{price:0.99},{price:1.99}]},{$or:[{sale:true},{qty:{$lt:20}}]}]})`
  * **$not** - `{field:{$not:{<operator-expression>}}}`- $not performs a logical NOT operation on the specified <operator-expression> and selects the documents that do not match the <operator-expression>. This includes documents that do not contain the field.
    * `db.inventory.find({price:{$not:{$gt:1.99}}})`
    * **Note** { $not:{$gt:1.99}} is different from the $lte operator. {$lte:1.99} returns only the documents where price field exists and its value is less than or equal to 1.99.
    * **Note** Remember that the $not operator only affects other operators and cannot check fields and documents independently. So, use the $not operator for logical disjunctions and the $ne operator to test the contents of fields directly.
  * **$nor** - `{$nor:[{<expression1>},{<expression2>},... {<expressionN>}]}`- $nor performs a logical NOR operation on an array of one or more query expression and selects the documents that fail all the query expressions in the array.

### 3. Element Operators
  * **$exists** - `{field:{$exists:<boolean>}}`- When <boolean> is true, $exists matches the documents that contain the field, including documents where the field value is null. If <boolean> is false, the query returns only the documents that do not contain the field.
  * **$type** - ?????

### 4. Evaluation Operators
  * **$mod** - `{field:{$mod:[divisor,remainder]}}`- Select documents where the value of a field divided by a divisor has the specified remainder.
    * `db.inventory.find({qty:{$mod:[4,0]}})`
  * **$regex** - ????
  * **$text** - ????
  * **$where** - ????

### 4. Array Operators
  * **$all** - `{<field>:{$all:[<value1>,<value2>...]}}`- The $all operator selects the documents where the value of a field is an array that contains all the specified elements. The $all is equivalent to an $and operation of the specified values.
    * `db.inventory.find({tags:{$all:["book","school"]}}).pretty()` - If we look at the result, you will see that $all is similar to $and. The resultant array should have both "book" and "school", it can  have other values, but all the values in $all clause should be present. For $and similar query would be `db.inventory.find({$and:[{tags:"school"},{tags:"book"}]}).pretty()`.
    * Queries that use the $all operator must scan all the documents that match the first element in the $all expression. As a result, even with an index to support the query, the operation may be long running, particularly when the first element in the $all expression is not very selective.
  * **$elemMatch** - `{<field>:{$elemMatch:{<query1>,<query2>,...}}}`- The $elemMatch operator matches documents that contain an array field with at least one element that matches all the specified query criteria. If you specify only a single <query> condition in the $elemMatch expression, you do not need to use $elemMatch.
    * `db.scores.find({results:{$elemMatch:{$gte:80,$lt:85}}}).pretty()` or `db.scores.find({results:{$elemMatch:{$gte:86,$lt:89}}}).pretty()` - at least one element in the array that matches the criteria.
    * `db.scores.find({$and:[{results:{$elemMatch:{$gte:80,$lt:85}}},{results:{$elemMatch:{$gte:86,$lt:89}}}]}).pretty()` -  one element of the array should match criteria 1st and another element of the array should match the 2nd criteria.
    * `db.scores.find({$and:[{results:{$elemMatch:{$gte:80,$lt:85}}},{results:{$elemMatch:{$gte:86,$lt:89}}},{results:{$elemMatch:{$gte:70,$lt:80}}}]}).pretty()` - one element of the array should match criteria 1st, another element of the array should match the 2nd criteria and another element of the array should match the 3rd criteria.
    * `db.survey.find({results:{$elemMatch:{product:"xyz",score:{$lte:5}}}}).pretty()`
  * **$size** - `db.collection.find({<field>:{$size:2}})`- The $size operator matches any array with the number of elements specified by the argument.
    * `db.scores.find({results:{$size:3}}).pretty()` or `db.scores.find({results:{$size:4}}).pretty()`- check results.

### 5. Projection Operators
  * **$** - `db.collection.find({<array>:<value> ...},{"<array>.$":1})` or `db.collection.find({<array.field>:<value>...},{"<array>.$":1})`- The positional $ operator limits the contents of an <array> from the query results to contain only the first element matching the query document. The <array> field being limited must appear in the query document, and the <value> can be documents that contain query operator expressions.
    * ` db.inventory.find({tags:"school"},{"tags.$":1}).pretty()`- the query result has the tags array and the _id field.
    * `db.inventory.find({tags:"school"},{"tags.$":1,"_id":0}).pretty()`- the query result has the tags array field only.
    * examples `db.students.find({grades:{$elemMatch:{mean:{$gt:70},grade:{$gt:90}}}},{"grades.$":1})`, `db.students.find({semester:1,grades:{$gte:85}},{"grades.$":1})`, `db.students.find({grades:{$elemMatch:{mean:{$gte:1},grade:{$gte:1}}}},{"grades.$":1})` - Check Results of queries.
    * MongoDB requires the following when dealing with projection over arrays:
         * Only one positional $ operator may appear in the projection document.
         * Only one array field may appear in the query document.
         * The query document should only contain a single condition on the array field being projected. Multiple conditions may override each other internally and lead to undefined behavior.
* **$elemMatch** - The $elemMatch operator limits the contents of an <array> field from the query results to contain only the first element matching the $elemMatch condition. The $ operator projects the array elements based on some condition from the query statement.The $elemMatch projection operator takes an explicit condition argument. This allows you to project based on a condition not in the query, or if you need to project based on multiple fields in the array’s embedded documents.
    * Examples: 
           * `db.inventory.find({},{"tags":{$elemMatch:{$eq:"school"}}}).pretty()` 
           * `db.scores.find({},{results:{$elemMatch:{$gte:80,$lt:85}}}).pretty()`
           * `db.scores.find({},{results:{$elemMatch:{$gte:80,$lt:85}},_id:0}).pretty()`
* **$meta** - ????
* **$slice** - `db.collection.find({field:value},{array:{$slice:count}});` - The $slice operator controls the number of items of an array that a query returns. $slice accepts arguments in a number of formats, including negative values and arrays. 
    * Examples: 
          * `db.posts.find( {}, { comments: { $slice: 5 } } )` - selects the first five items in an array in the comments field. 
          * `db.posts.find( {}, { comments: { $slice: -5 } } )` - returns the last five items in array. 
          * `db.posts.find( {}, { comments: { $slice: [ 20, 10 ] } } )` - the query will only return 10 items, after skipping the first 20 items of that array. 
          * `db.posts.find( {}, { comments: { $slice: [ -20, 10 ] } } )` - This operation returns 10 items as well, beginning with the item that is 20th from the last item of the array. 

