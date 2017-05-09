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
db.movieDetails.find({runtime:{$gt:90}},{_id:0,name:1,runtime:1}).pretty()
</pre>
<i><b>In the last query, even if the name key is not present in any of the documents, the query will not report any error.
 It will simply return with runtime values</i></b>

<i>Examples of  queries on embedded documents . Here we use the dot notation to identify a field inside an embedded document. Note the key "tomato.meter" for dot notation must be enclosed in quotes</i>
<pre>
db.movieDetails.find({"tomato.meter":100}).count()
8
</pre>

<i>Examples of  queries with Array inside a document. The Array queries can be of following types:
- <b>On the entire Array, In this kind of query the order of Array elements matters. It also matters that all elements of the Array are listed in the query.</i><b>
<pre> db.movieDetails.find({writers:["James Fogle","Gus Van Sant","Daniel Yost"]}).count()
1
db.movieDetails.find({writers:["James Fogle","Gus Van Sant","Daniel Yost"]},{writers:1,_id:0})
{ "writers" : [ "James Fogle", "Gus Van Sant", "Daniel Yost" ] }

db.movieDetails.find({writers:["James Fogle","Daniel Yost","Gus Van Sant"]}).count()
0
db.movieDetails.find({writers:["James Fogle","Gus Van Sant"]}).count()
0
</pre>
- <b><i>Based on Any element. Here we try to find all documents with one of the Array(Actors) value that matches the query criteria(Jeff Bridges). Note that an Array filed can be searched with scalar value, not necessary to give an array document as query unless we want to match the entire document.</i></b>
<pre>
db.movieDetails.find({actors:"Jeff Bridges"}).count()
4

db.movieDetails.find({actors:"Jeff Bridges"},{actors:1,_id:0})
{ "actors" : [ "Timothy Bottoms", "Jeff Bridges", "Cybill Shepherd", "Ben Johnson" ] }
{ "actors" : [ "Jeff Bridges", "James Keane", "Anna Felix", "Paul Herman" ] }
{ "actors" : [ "Jeff Bridges", "John Goodman", "Julianne Moore", "Steve Buscemi" ] }
{ "actors" : [ "Robert Downey Jr.", "Terrence Howard", "Jeff Bridges", "Gwyneth Paltrow" ] }

db.movieDetails.find({"actors.0":"Jeff Bridges"},{actors:1,_id:0})
{ "actors" : [ "Jeff Bridges", "James Keane", "Anna Felix", "Paul Herman" ] }
{ "actors" : [ "Jeff Bridges", "John Goodman", "Julianne Moore", "Steve Buscemi" ] }

</pre>

- <b><i>Based on a Specific element. If we want to identify documents, where an element occurs at a particular location with the Array. Notice since we are using the dot operator the key should be within quotes. The example below shows that "Jeff Bridges" exists as actor in 4 documents. But as the 1st element of the Array only in 2 documents</i></b>
<pre>
db.movieDetails.find({"actors":"Jeff Bridges"}).count()
4
db.movieDetails.find({"actors.0":"Jeff Bridges"}).count()
2
</pre>

### Comparison Operators
<pre>
1. db.movieDetails.find({runtime:{$gt:90}}).pretty() [grater than]
2. db.movieDetails.find({runtime:{$gt:90,$lt:120}}).pretty() [greater than "AND" less than]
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
<i>Query 1 results in movies which have runtime greater than 90. Query 2 results in movies that have runtime greater than 90 but less than 120. <b>Notice that an "AND" is implicit here.</b>

<b>In Query 5 we are using two different fields each having its own comparison operator. Notice again a , means an implicit "AND. </b>

<b>Query 6, notice that the $ne results in query that have rated value that is not equal to "UNRATED", but the result will also have documents that do not have the rated field.</b>

<b>Query 8, the , with $in makes the list as "OR". However in Query 9  the , with $nin means "AND".</b>
</i>

### Element Operators - deals with the  shape of the document.

- **$exists - Matches documents that have the specified field.**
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

- **$type - Selects documents if a field is of the specified type.**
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
<b><i>Query 2 and 3 give the same result since the "AND" operator is implicit. However in some cases it is needed because in a JSON document the key needs to be unique, so incase you are putting multiple querying criteria on the same key of the document, you need to use $and explicitly. see Query 4. Further the input to logical operators are given as an array</i><b>


### Regex Operator - ???

### Array Operator

- **$all - Matches arrays that contain all elements specified in the query.**
<pre>
1. db.movieDetails.find({ genres: { $all: ["Comedy", "Crime", "Drama"] } },{title:1,genres:1,_id:0})
{ "title" : "Down by Law", "genres" : [ "Comedy", "Crime", "Drama" ] }
{ "title" : "Tod den Hippies!! Es lebe der Punk!", "genres" : [ "Comedy", "Crime", "Drama" ] }

2. db.movieDetails.find({ genres: { $all: ["Crime", "Comedy",  "Drama"] } },{title:1,genres:1,_id:0})
{ "title" : "Down by Law", "genres" : [ "Comedy", "Crime", "Drama" ] }
{ "title" : "Tod den Hippies!! Es lebe der Punk!", "genres" : [ "Comedy", "Crime", "Drama" ] }

3. db.movieDetails.find({ genres: { $all: ["Crime", "Comedy",  "Drama","Action"] } },{title:1,genres:1}).pretty()

5. db.movieDetails.find({ genres: { $all: ["Comedy", "Crime"] } },{title:1,genres:1,_id:0})
{ "title" : "I Love You Phillip Morris", "genres" : [ "Biography", "Comedy", "Crime" ] }
{ "title" : "Trail of the Pink Panther", "genres" : [ "Comedy", "Crime", "Mystery" ] }
{ "title" : "The Naked Gun: From the Files of Police Squad!", "genres" : [ "Comedy", "Crime" ] }
{ "title" : "The Naked Gun 2½: The Smell of Fear", "genres" : [ "Comedy", "Crime" ] }
{ "title" : "Naked Gun 33 1/3: The Final Insult", "genres" : [ "Comedy", "Crime" ] }
{ "title" : "Happy, Texas", "genres" : [ "Comedy", "Crime", "Romance" ] }
{ "title" : "Down by Law", "genres" : [ "Comedy", "Crime", "Drama" ] }
{ "title" : "Herod's Law", "genres" : [ "Comedy", "Crime", "Mystery" ] }
{ "title" : "Wild at Heart", "genres" : [ "Comedy", "Crime", "Thriller" ] }
{ "title" : "The Big Lebowski", "genres" : [ "Comedy", "Crime" ] }
{ "title" : "Big Momma's House", "genres" : [ "Action", "Comedy", "Crime" ] }
{ "title" : "Date Night", "genres" : [ "Comedy", "Crime", "Romance" ] }
{ "title" : "B.D. in the mountains and on the seaside", "genres" : [ "Comedy", "Action", "Crime" ] }
{ "title" : "B.D. în alerta - Vaduve cu termen redus", "genres" : [ "Action", "Comedy", "Crime" ] }
{ "title" : "B.D. în alerta - Profesorul de mimica", "genres" : [ "Action", "Comedy", "Crime" ] }
{ "title" : "Torrente, el brazo tonto de la ley", "genres" : [ "Comedy", "Crime" ] }
{ "title" : "Ek Chalis Ki Last Local", "genres" : [ "Adventure", "Comedy", "Crime" ] }
{ "title" : "Er kanns nicht lassen", "genres" : [ "Comedy", "Crime" ] }
{ "title" : "Skulle det dukke opp flere lik, er det bare å ringe...", "genres" : [ "Comedy", "Crime", "Mystery" ] }
{ "title" : "Shoot 'Em Up", "genres" : [ "Action", "Comedy", "Crime" ] }

</pre>
<b><i>Query 1 and 2 will give the same result, meaning the order with the $all operator does not matter. Query 3 however expect that the documents should have all 4 including "Action" as value, so the result will be different. Also Query 1 and 4 will have different results. The document array can have more values than listed in $all, however all the elements mentioned in $all should pe present.</i><b>

- <b>$elemMatch - Selects documents if element in the array field matches all the specified $elemMatch conditions. The $elemMatch operator matches documents that contain an array field with at least one element that matches all the specified query criteria.</b>
<pre>

{ <field>: { $elemMatch: { <query1>, <query2>, ... } } }


boxOffice: [ { "country": "USA", "revenue": 41.3 },
             { "country": "Australia", "revenue": 2.9 },
             { "country": "UK", "revenue": 10.1 },
             { "country": "Germany", "revenue": 4.3 },
             { "country": "France", "revenue": 3.5 } ]

db.movieDetails.find({ boxOffice: { country: "UK", revenue: { $gt: 15 } } })

db.movieDetails.find({ boxOffice: {$elemMatch: { country: "UK", revenue: { $gt: 15 } } } })

db.scores.find()
{ "_id" : 1, "results" : [ 82, 85, 88 ] }
{ "_id" : 2, "results" : [ 75, 88, 89 ] }
{ "_id" : 3, "results" : [ 82, 88, 97 ] }
<i><b>Queries with and without $elematch</i></b>
db.scores.find({results: {$elemMatch: { $gte: 80, $lt: 85 } } })
{ "_id" : 1, "results" : [ 82, 85, 88 ] }
{ "_id" : 3, "results" : [ 82, 88, 97 ] }
db.scores.find({results: {$gte: 80, $lt: 85 } } )
{ "_id" : 1, "results" : [ 82, 85, 88 ] }
{ "_id" : 2, "results" : [ 75, 88, 89 ] }
{ "_id" : 3, "results" : [ 82, 88, 97 ] }

db.scores.find({results: {$elemMatch: { $gte: 70, $lt: 83 } } })
{ "_id" : 1, "results" : [ 82, 85, 88 ] }
{ "_id" : 2, "results" : [ 75, 88, 89 ] }
{ "_id" : 3, "results" : [ 82, 88, 97 ] }
db.scores.find({results: {$gte: 70, $lt: 83 } } )
{ "_id" : 1, "results" : [ 82, 85, 88 ] }
{ "_id" : 2, "results" : [ 75, 88, 89 ] }
{ "_id" : 3, "results" : [ 82, 88, 97 ] }


db.scores.find({results: {$elemMatch: { $gte: 70, $lt: 80 } } })
{ "_id" : 2, "results" : [ 75, 88, 89 ] }
db.scores.find({results: {$gte: 70, $lt: 80 } } )
{ "_id" : 2, "results" : [ 75, 88, 89 ] }
</pre>

- **$size - Selects documents if the array field is a specified size.**
<pre>
1. db.movieDetails.find({ countries: { $size: 1 } },{title:1,countries:1,_id:0})
{ "title" : "A Million Ways to Die in the West", "countries" : [ "USA" ] }
{ "title" : "Wild Wild West", "countries" : [ "USA" ] }
{ "title" : "West Side Story", "countries" : [ "USA" ] }
{ "title" : "An American Tail: Fievel Goes West", "countries" : [ "USA" ] }
{ "title" : "Red Rock West", "countries" : [ "USA" ] }
{ "title" : "How the West Was Won", "countries" : [ "USA" ] }
{ "title" : "Journey to the West", "countries" : [ "China" ] }
{ "title" : "Star Wars: Episode IV - A New Hope", "countries" : [ "USA" ] }
{ "title" : "Star Wars: Episode V - The Empire Strikes Back", "countries" : [ "USA" ] }
{ "title" : "Star Wars: Episode VI - Return of the Jedi", "countries" : [ "USA" ] }
{ "title" : "Star Wars: Episode I - The Phantom Menace", "countries" : [ "USA" ] }
{ "title" : "Star Wars: Episode III - Revenge of the Sith", "countries" : [ "USA" ] }
{ "title" : "Star Wars: Episode II - Attack of the Clones", "countries" : [ "USA" ] }
{ "title" : "Star Trek Into Darkness", "countries" : [ "USA" ] }
{ "title" : "Star Trek: First Contact", "countries" : [ "USA" ] }
{ "title" : "Star Trek II: The Wrath of Khan", "countries" : [ "USA" ] }
{ "title" : "Shakespeare in Love", "countries" : [ "USA" ] }
{ "title" : "I Love You, Man", "countries" : [ "USA" ] }
{ "title" : "P.S. I Love You", "countries" : [ "USA" ] }
{ "title" : "Love & Other Drugs", "countries" : [ "USA" ] }
</pre>

- **$in - The $in operator selects the documents where the value of a field equals any value in the specified array.**
<pre>
db.movieDetails.find({ genres: { $in: ["Comedy", "Crime"] } },{title:1,genres:1,_id:0})
{ "title" : "A Million Ways to Die in the West", "genres" : [ "Comedy", "Western" ] }
{ "title" : "Wild Wild West", "genres" : [ "Action", "Western", "Comedy" ] }
{ "title" : "West Side Story", "genres" : [ "Crime", "Drama", "Musical" ] }
{ "title" : "Red Rock West", "genres" : [ "Crime", "Drama", "Thriller" ] }
{ "title" : "Journey to the West", "genres" : [ "Adventure", "Comedy", "Fantasy" ] }
{ "title" : "Dr. Strangelove or: How I Learned to Stop Worrying and Love the Bomb", "genres" : [ "Comedy" ] }
{ "title" : "Love Actually", "genres" : [ "Comedy", "Drama", "Romance" ] }
{ "title" : "Shakespeare in Love", "genres" : [ "Comedy", "Drama", "Romance" ] }
{ "title" : "I Love You, Man", "genres" : [ "Comedy", "Romance" ] }
{ "title" : "Love & Other Drugs", "genres" : [ "Comedy", "Drama", "Romance" ] }
{ "title" : "Punch-Drunk Love", "genres" : [ "Comedy", "Drama", "Romance" ] }
{ "title" : "I Love You Phillip Morris", "genres" : [ "Biography", "Comedy", "Crime" ] }
{ "title" : "Office Space", "genres" : [ "Comedy" ] }
{ "title" : "Zathura: A Space Adventure", "genres" : [ "Action", "Adventure", "Comedy" ] }
{ "title" : "Muppets from Space", "genres" : [ "Adventure", "Comedy", "Family" ] }
{ "title" : "Turks in Space", "genres" : [ "Action", "Comedy", "Sci-Fi" ] }
{ "title" : "2001: A Space Travesty", "genres" : [ "Comedy", "Sci-Fi" ] }
{ "title" : "Space Chimps", "genres" : [ "Animation", "Adventure", "Comedy" ] }
{ "title" : "The Adventures of Baron Munchausen", "genres" : [ "Adventure", "Comedy", "Fantasy" ] }
{ "title" : "The Adventures of Priscilla, Queen of the Desert", "genres" : [ "Comedy", "Music" ] }
</pre>

- 