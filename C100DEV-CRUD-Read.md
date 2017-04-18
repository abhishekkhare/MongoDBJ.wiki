### Correctly use the query, projection, and options parameters
### Sort query results
### Demonstrate an understanding of all match and projection operators
### Read and interpret regular expressions as used in MongoDB queries
### Demonstrate an understanding of how find() queries work with arrays

1 **db.collection.find()** - Selects documents in a collection and returns a cursor to the selected documents.

- **query** - document - Optional. Specifies selection filter using query operators. To return all documents in a collection, omit this parameter or pass an empty document ({}).
- **projection** - document - Optional. Specifies the fields to return in the documents that match the query filter. To return all fields in the matching documents, omit this parameter. For details, see Projection.
- **Returns:**	A cursor to the documents that match the query criteria. When the find() method “returns documents,” the method is actually returning a cursor to the documents.

- db.bios.find() - Find All Documents in a Collection
- db.products.find( { qty: { $gt: 25 } } ) - Returns a cursor for all documents that have qty greater than 25.
- db.bios.find( { _id: 5 } ) - Returns cursor to the document that _id value as 5.
- <pre>db.bios.find(
   {
      _id: { $in: [ 5,  ObjectId("507c35dd8fada716c89d0013") ] }
   })
</pre> - Returns a cursor to documents that have _id as 5 or 507c35dd8fada716c89d0013.
- db.students.find( { score: { $gt: 0, $lt: 2 } } ) - Returns a cursor for students who have score greater than 0 but less than 2.
- **Some Examples**
<i>Examples of Scalar queries with one or multiple query arguments. Notice that the multiple arguments are implicitly AND</i>
<pre>
db.movieDetails.find().count()
2295
db.movieDetails.find({"rated" : "PG"}).count()
108
db.movieDetails.find({"rated" : "PG",year:2009}).count()
5
</pre>

<i>Examples of  queries on embedded documents . Here we use the dot notation to identify a field inside an embedded document. Note the key "tomato.meter" for dot notation must be enclosed in quotes</i>
<pre>
db.movieDetails.find({"tomato.meter":100}).count()
8
</pre>

<i>Examples of  queries with Array inside a document. The Array queries can be of following types:
- On the entire Array, In this kind of query the order of Array elements matters. It also matters that all elements of the Array are listed in the query.</i>
<pre> db.movieDetails.find({writers:["James Fogle","Gus Van Sant","Daniel Yost"]}).count()
1
db.movieDetails.find({writers:["James Fogle","Daniel Yost","Gus Van Sant"]}).count()
0
db.movieDetails.find({writers:["James Fogle","Gus Van Sant"]}).count()
0
</pre>
- <i>Based on Any element. Here we try to find all documents with one of the Array(Actors) value that matches the query criteria(Jeff Bridges). Note that an Array filed can be searched with scalar value, not necessary to give an array document as query unless we want to match the entire document.</i>
<pre>
db.movieDetails.find({actors:"Jeff Bridges"}).count()
4
</pre>

- <i>Based on a Specific element. If we want to identify documents, where an element occurs at a particular location with the Array. Notice since we are using the dot operator the key should be within quotes. The example below shows that "Jeff Bridges" exists as actor in 4 documents. But as the 1st element of the Array only in 2 documents</i>
<pre>
db.movieDetails.find({"actors":"Jeff Bridges"}).count()
4
db.movieDetails.find({"actors.0":"Jeff Bridges"}).count()
2
</pre>
### Comparison Operators
<pre>
1. db.movieDetails.find({runtime:{$gt:90}}).pretty()
2. db.movieDetails.find({runtime:{$gt:90,$lt:120}}).pretty()
3. db.movieDetails.find({runtime:{$gte:90}}).pretty() [greater than or equal to]
4. db.movieDetails.find({runtime:{$gte:90,$lte:120}}).pretty() [greater than or equal to "AND" less than and equal to]
5. db.movieDetails.find({"tomato.meter":{$gte:95},runtime:{$gt:90}}).pretty()
6. db.movieDetails.find({rated:{$ne:"UNRATED"}}).pretty() [not equal to]
7. db.movieDetails.find({rated:{$ne:"UNRATED"}}).count()
2263
db.movieDetails.find({rated:{$eq:"UNRATED"}}).count()
32
db.movieDetails.find().count()
2295
8. db.movieDetails.find({rated:{$in:["G","PG"]}},{title:1,rated:1}).pretty()
9. db.movieDetails.find({rated:{$nin:["G","PG"]}},{title:1,rated:1}).pretty()

</pre>
<i>Query 1 results in movies which have runtime greater than 90. Query 2 results in movies that have runtime greater than 90 but less than 120. Notice that an "AND" is implicit here.

In Query 5 we are using two different fields each having its own comparison operator. Notice again a , means an implicit "AND. 

Query 6, notice that the $ne results in query that have rated value that is not equal to "UNRATED", but the result will also have documents that do not have the rated field.

Query 8, the , with $in makes the list as "OR". However in Query 9  the , with $nin means "AND".
</i>
### Element Operators - deals with the  shape of the document.

- $exists - Matches documents that have the specified field.
<pre>
1. db.movieDetails.find({"tomato.meter":{$exists:true}},{title:1,"tomato.meter":1}).pretty()
2. db.movieDetails.find().count()
2295
db.movieDetails.find({"tomato.meter":{$exists:true}}).count()
362
db.movieDetails.find({"tomato.meter":{$exists:false}}).count()
1933
3. db.movieDetails.find({"tomato.meter":{$exists:false}}).pretty()
</pre>

- $type - Selects documents if a field is of the specified type.
<pre>
1.  db.moviesScratch.find({ _id: { $type: "string" } })
</pre>

### Logical Operators
<pre>
1. db.movieDetails.find({ $or : [{"tomato.meter":{$gt:99} }, {"metacritic":{$gt:95}}]},{title:1,"tomato.meter":1,metacritic:1}).pretty() [$or -  results should have either the tomato meter value greater than 99 or the metacritic value greater than 95]
2. db.movieDetails.find({ $and : [{"tomato.meter":{$gt:99} }, {"metacritic":{$gt:95}}]},{title:1,"tomato.meter":1,metacritic:1}).pretty()
3. db.movieDetails.find({"tomato.meter":{$gt:99},"metacritic": { $gt: 95 }},{title:1,"tomato.meter":1,metacritic:1}).pretty()
4. db.movieDetails.find({$and:[{"metacritic":{$ne:100}}, {"metacritic":{$exists:true}}]},{title:1,metacritic:1}).pretty()
5. db.movieDetails.find({"tomato.meter":{$not:{$gte:90}}},{title:1,"tomato.meter":1}).pretty() [notice that the syntax for $not is different from $or and $and]
6. db.movieDetails.find({ $nor : [{"tomato.meter":{$gt:99} }, {"metacritic":{$gt:95}}]},{title:1,"tomato.meter":1,metacritic:1}).pretty() [opposite of $or]
</pre>
<i>Query 2 and 3 give the same result since the "AND" operator is implicit. However in some cases it is needed because in a JSON document the key needs to be unique, so incase you are putting multiple querying criteria on the same key of the document, you need to use $and explicitly. see Query 4</i>

### Regex Operator - ???
### Array Operator
- $all	Matches arrays that contain all elements specified in the query.
<pre>
1. db.movieDetails.find({ genres: { $all: ["Comedy", "Crime", "Drama"] } },{title:1,genres:1}).pretty()
2. db.movieDetails.find({ genres: { $all: ["Crime", "Comedy",  "Drama"] } },{title:1,genres:1}).pretty()
3. db.movieDetails.find({ genres: { $all: ["Crime", "Comedy",  "Drama","Action"] } },{title:1,genres:1}).pretty()
5. db.movieDetails.find({ genres: { $all: ["Comedy", "Crime"] } },{title:1,genres:1}).pretty()

</pre>
<i>Query 1 and 2 will give the same result, meaning the order with the $all operator does not matter. Query 3 however expect that the documents should have all 4 including "Action" as value, so the result will be different. Also Query 1 and 5 will have different results. The document array can have more values than listed in $all, however all the elements mentioned in $all should pe present.</i>

- <b>$elemMatch</b>	Selects documents if element in the array field matches all the specified $elemMatch conditions.
<pre>
boxOffice: [ { "country": "USA", "revenue": 41.3 },
             { "country": "Australia", "revenue": 2.9 },
             { "country": "UK", "revenue": 10.1 },
             { "country": "Germany", "revenue": 4.3 },
             { "country": "France", "revenue": 3.5 } ]

db.movieDetails.find({ boxOffice: { country: "UK", revenue: { $gt: 15 } } })

db.movieDetails.find({ boxOffice: {$elemMatch: { country: "UK", revenue: { $gt: 15 } } } })
</pre>
- $size	Selects documents if the array field is a specified size.
<pre>
1. db.movieDetails.find({ countries: { $size: 1 } },{title:1,countries:1}).pretty()
</pre>

