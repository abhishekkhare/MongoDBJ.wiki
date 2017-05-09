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

2 **db.collection.distinct()** - Finds the distinct values for a specified field across a single collection and returns the results in an array.

- If the value of the specified field is an array, db.collection.distinct() considers each element of the array as a separate value.
- When possible, db.collection.distinct() operations can use indexes.

<pre>
db.collection.distinct(field, query, options)
<i>Basic</i>
db.movieDetails.distinct("rated")
[
	"PG-13",
	"R",
	"UNRATED",
	"G",
	"APPROVED",
	"PG",
	null,
	"NOT RATED",
	"PASSED",
	"NC-17",
	"X",
	"M",
	"TV-MA",
	"TV-14",
	"Not Rated",
	"S",
	"TV-G",
	"TV-PG"
]

db.movieDetails.distinct("rated",{year:2000})
[ "PG-13", "R", "PG", null, "TV-14", "X", "NOT RATED" ]

<i>Array Basic Distinct</i>
db.movieDetails.distinct("genres")
[
	"Western",
	"Comedy",
	"Action",
	"Crime",
	"Drama",
	"Musical",
	"Thriller",
	"Adventure",
	"Animation",
	"Family",
	"Fantasy",
	"Documentary",
	"Sci-Fi",
	"Romance",
	"Biography",
	"Mystery",
	"Horror",
	"Music",
	"History",
	"War",
	"Short",
	"Film-Noir",
	"Sport",
	"Talk-Show",
	"News",
	"Reality-TV",
	"Adult"
]

db.movieDetails.distinct("genres.0")
[
	"Western",
	"Comedy",
	"Action",
	"Crime",
	"Animation",
	"Adventure",
	"Documentary",
	"Drama",
	"Biography",
	"Mystery",
	"Horror",
	"War",
	"History",
	"Short",
	"Sci-Fi",
	"Fantasy",
	"Music",
	"Talk-Show",
	"Musical",
	"Reality-TV",
	"Adult",
	"Sport",
	"Thriller",
	"Family",
	"Romance"
]

<i>Distinct with query</i>
db.movieDetails.distinct("genres",{ genres: { $nin: ["Comedy", "Crime"] } })
[
	"Western",
	"Action",
	"Thriller",
	"Adventure",
	"Animation",
	"Family",
	"Documentary",
	"Fantasy",
	"Sci-Fi",
	"Drama",
	"Romance",
	"Mystery",
	"Horror",
	"Musical",
	"History",
	"Biography",
	"War",
	"Music",
	"Short",
	"Talk-Show",
	"News",
	"Reality-TV",
	"Adult",
	"Sport"
]

<i>Distinct Values for an Embedded Field</i>
db.movieDetails.distinct("tomato.image")
[ "certified", "rotten", "fresh" ]
</pre>

### Cursor
1. **cursor.count()**
When performing a count, MongoDB can return the count using only the index if:
- the query can use an index,
- the query only contains conditions on the keys of the index, and
- the query predicates access a single contiguous range of index keys.

<pre>
db.movieDetails.count() <i>Count All Documents</i>
1000
db.movieDetails.count({year:2000}) <i>Count Documents That Match a Query</i>
27
db.movieDetails.count({year:{$ne:2000}}) <i>Count Documents That Match a Query</i>
973
</pre>

2. **cursor.sort()** - Specifies the order in which the query returns matching documents. You must apply sort() to the cursor before retrieving any documents from the database. Works on a cursor, however it should be added before the cursor is executed by the DB.
<pre>
db.movieDetails.find({},{_id:0,title:1,year:1}).sort({year:-1})
{ "title" : "Ég Man Þig", "year" : 2016 }
{ "title" : "The Duke: Based on the Memoir 'I'm the Duke' by J.P. Duke", "year" : 2016 }
{ "title" : "Untitled J.J. Abrams/Chris Alender Sci-Fi Project", "year" : 2016 }
{ "title" : "Elf ll", "year" : 2016 }
{ "title" : "MF", "year" : 2016 }
{ "title" : "Que Pena Tu Vida Mx", "year" : 2016 }
{ "title" : "Slow West", "year" : 2015 }
{ "title" : "Bound to Vengeance", "year" : 2015 }
{ "title" : "Bound", "year" : 2015 }
{ "title" : "Woman in Gold", "year" : 2015 }
{ "title" : "Jurassic World", "year" : 2015 }
{ "title" : "Run All Night", "year" : 2015 }
{ "title" : "Being AP", "year" : 2015 }
{ "title" : "BG's Dirty 30: Cruise to Ensenada", "year" : 2015 }
{ "title" : "Ab Tak Chhappan 2", "year" : 2015 }
{ "title" : "BK 2 LA", "year" : 2015 }
{ "title" : "S.O.S.: Mulheres ao Mar 2", "year" : 2015 }
{ "title" : "BM.F", "year" : 2015 }
{ "title" : "Reverse Plantation, an E.C. Skit", "year" : 2015 }
{ "title" : "EA in Silicon Valley", "year" : 2015 }

db.movieDetails.find({},{_id:0,title:1,"tomato.meter":1,"tomato.reviews":1}).sort({"tomato.meter":-1,"tomato.reviews":-1})
{ "title" : "Toy Story 2", "tomato" : { "meter" : 100, "reviews" : 163 } }
{ "title" : "Toy Story", "tomato" : { "meter" : 100, "reviews" : 78 } }
{ "title" : "The Adventures of Robin Hood", "tomato" : { "meter" : 100, "reviews" : 44 } }
{ "title" : "Mr. Death: The Rise and Fall of Fred A. Leuchter, Jr.", "tomato" : { "meter" : 100, "reviews" : 40 } }
{ "title" : "Drugstore Cowboy", "tomato" : { "meter" : 100, "reviews" : 27 } }
{ "title" : "Toy Story 3", "tomato" : { "meter" : 99, "reviews" : 287 } }
{ "title" : "The Wizard of Oz", "tomato" : { "meter" : 99, "reviews" : 108 } }
{ "title" : "Dr. Strangelove or: How I Learned to Stop Worrying and Love the Bomb", "tomato" : { "meter" : 99, "reviews" : 68 } }
{ "title" : "The Night of the Hunter", "tomato" : { "meter" : 98, "reviews" : 62 } }
{ "title" : "Once Upon a Time in the West", "tomato" : { "meter" : 98, "reviews" : 54 } }
{ "title" : "Evil Dead II", "tomato" : { "meter" : 98, "reviews" : 52 } }
{ "title" : "Alien", "tomato" : { "meter" : 97, "reviews" : 100 } }
{ "title" : "Big", "tomato" : { "meter" : 97, "reviews" : 71 } }
{ "title" : "The Kid with a Bike", "tomato" : { "meter" : 96, "reviews" : 119 } }
{ "title" : "The Straight Story", "tomato" : { "meter" : 96, "reviews" : 89 } }
{ "title" : "Groundhog Day", "tomato" : { "meter" : 96, "reviews" : 71 } }
{ "title" : "2001: A Space Odyssey", "tomato" : { "meter" : 96, "reviews" : 70 } }
{ "title" : "Raiders of the Lost Ark", "tomato" : { "meter" : 96, "reviews" : 67 } }
{ "title" : "Life of Brian", "tomato" : { "meter" : 96, "reviews" : 57 } }
{ "title" : "Quiz Show", "tomato" : { "meter" : 96, "reviews" : 53 } }

db.movieDetails.find({},{_id:0,title:1,actors:1}).sort({actors:-1})
{ "title" : "Western", "actors" : [ "Sergi López", "Sacha Bourdo", "Élisabeth Vitali", "Marie Matheron" ] }
{ "title" : "JP Rawson", "actors" : [ "Tomás Bastida", "Bidú Burgueño", "Bicha Di Filippo", "Ángel González" ] }
{ "title" : "7 mf", "actors" : [ "Eduardo Gómez", "Paco Maldonado", "Álvaro Benet", "Rocio Gama" ] }
{ "title" : "Lo contrario al amor", "actors" : [ "Hugo Silva", "Adriana Ugarte", "Álex Barahona", "Rubén Sanz" ] }
{ "title" : "Live by Request: K.D. Lang", "actors" : [ "k.d. lang", "Mark McEwen", "Greg Arreguin", "Teddy Borowiecki" ] }
{ "title" : "K.D. Lang Talks with Percy Adlon About 'Percy Adlon's Salmonberries': 11 Years Later", "actors" : [ "k.d. lang", "Percy Adlon" ] }
{ "title" : "K.D. Lang: Miss Chatelaine", "actors" : [ "k.d. lang" ] }
{ "title" : "Egy éj Velencében", "actors" : [ "Gyula Csortos", "Zsuzsa Simon", "Lici Balla", "György Tarján" ] }
{ "title" : "Pahiram ng isang umaga", "actors" : [ "Vilma Santos", "Gabby Concepcion", "Eric Quizon", "Zsa Zsa Padilla" ] }
{ "title" : "The Duke: Based on the Memoir 'I'm the Duke' by J.P. Duke", "actors" : [ "LaMonica Garrett", "Zoë Worth", "Leslie Thurston", "Jeff Marlow" ] }
{ "title" : "After Earth", "actors" : [ "Jaden Smith", "Will Smith", "Sophie Okonedo", "Zoë Kravitz" ] }
{ "title" : "Hei mao zhi ci sha Ye Li Qin", "actors" : [ "Jade Leung", "Robin Shou", "Zoltan Buday", "Craig Bruhnanski" ] }
{ "title" : "EJ's Awesome Recovery", "actors" : [ "Ambrya Holifield", "Isaias Holifield", "Trung Holifield", "Zoezita Holifield" ] }
{ "title" : "Star Trek Into Darkness", "actors" : [ "Chris Pine", "Zachary Quinto", "Zoe Saldana", "Karl Urban" ] }
{ "title" : "Ju Dou", "actors" : [ "Ma Chong", "Zhijun Cong", "Wu Fa", "Li Gong" ] }
{ "title" : "Journey to the West", "actors" : [ "Qi Shu", "Zhang Wen", "Bo Huang", "Show Luo" ] }
{ "title" : "B.J.: Black Jocks", "actors" : [ "Zaire Masters", "Big Boss", "Little Blundt", "Raydon" ] }
{ "title" : "Star Trek", "actors" : [ "Chris Pine", "Zachary Quinto", "Leonard Nimoy", "Eric Bana" ] }
{ "title" : "Diary of a Wimpy Kid", "actors" : [ "Zachary Gordon", "Robert Capron", "Rachael Harris", "Steve Zahn" ] }
{ "title" : "Chicken Little", "actors" : [ "Zach Braff", "Garry Marshall", "Don Knotts", "Patrick Stewart" ] }

db.movieDetails.find({},{_id:0,title:1,actors:1}).sort({"actors.0":-1})
{ "title" : "Live by Request: K.D. Lang", "actors" : [ "k.d. lang", "Mark McEwen", "Greg Arreguin", "Teddy Borowiecki" ] }
{ "title" : "K.D. Lang Talks with Percy Adlon About 'Percy Adlon's Salmonberries': 11 Years Later", "actors" : [ "k.d. lang", "Percy Adlon" ] }
{ "title" : "K.D. Lang: Miss Chatelaine", "actors" : [ "k.d. lang" ] }
{ "title" : "B.J.: Black Jocks", "actors" : [ "Zaire Masters", "Big Boss", "Little Blundt", "Raydon" ] }
{ "title" : "Diary of a Wimpy Kid", "actors" : [ "Zachary Gordon", "Robert Capron", "Rachael Harris", "Steve Zahn" ] }
{ "title" : "Chicken Little", "actors" : [ "Zach Braff", "Garry Marshall", "Don Knotts", "Patrick Stewart" ] }
{ "title" : "Yokohama BJ Blues", "actors" : [ "Yûsaku Matsuda", "Mari Henmi", "Toby Kadoguchi", "Keizô Kanie" ] }
{ "title" : "Ju-on: The Curse 2", "actors" : [ "Yûrei Yanagi", "Takako Fuji", "Takashi Matsuyama", "Ryôta Koyama" ] }
{ "title" : "Ju-on: The Curse", "actors" : [ "Yûrei Yanagi", "Yue", "Ryôta Koyama", "Hitomi Miwa" ] }
{ "title" : "Jean de Florette", "actors" : [ "Yves Montand", "Gérard Depardieu", "Daniel Auteuil", "Elisabeth Depardieu" ] }
{ "title" : "B.G. monogatari: nijusai no nikki", "actors" : [ "Yuriko Hoshi", "Akemi Kita", "Kumi Mizuno", "Mie Hama" ] }
{ "title" : "Whisper of the Heart", "actors" : [ "Youko Honna", "Issei Takahashi", "Takashi Tachibana", "Shigeru Muroi" ] }
{ "title" : "D.W. Griffith et le loup", "actors" : [ "Yannick Delhaye" ] }
{ "title" : "The Cowboy Way", "actors" : [ "Woody Harrelson", "Kiefer Sutherland", "Dylan McDermott", "Ernie Hudson" ] }
{ "title" : "Han Gong-ju", "actors" : [ "Woo-hee Chun", "In-seon Jeong", "So-Young Kim", "Yeong-ran Lee" ] }
{ "title" : "Little Women", "actors" : [ "Winona Ryder", "Gabriel Byrne", "Trini Alvarado", "Samantha Mathis" ] }
{ "title" : "Girl, Interrupted", "actors" : [ "Winona Ryder", "Angelina Jolie", "Clea DuVall", "Brittany Murphy" ] }
{ "title" : "Golden Ox Inn", "actors" : [ "Willy Ackermann", "Else Ackerschott", "Michael Arco", "Joe Bohrer" ] }
{ "title" : "Bj", "actors" : [ "William Vlieland" ] }
{ "title" : "Star Trek II: The Wrath of Khan", "actors" : [ "William Shatner", "Leonard Nimoy", "DeForest Kelley", "James Doohan" ] }

db.movieDetails.find().sort( { $natural: 1 } ).pretty()
<i><b>Typically, the natural order reflects insertion order, but this ordering is an internal implementation feature, and you should not rely on any particular structure within it.</i></b>
</pre>

3. **cursor.skip()** - Call the cursor.skip() method on a cursor to control where MongoDB begins returning results. This approach may be useful in implementing “paged” results.

<pre>
db.movieDetails.find({year:2016},{_id:0,title:1,year:1})
{ "title" : "Ég Man Þig", "year" : 2016 }
{ "title" : "The Duke: Based on the Memoir 'I'm the Duke' by J.P. Duke", "year" : 2016 }
{ "title" : "Untitled J.J. Abrams/Chris Alender Sci-Fi Project", "year" : 2016 }
{ "title" : "Elf ll", "year" : 2016 }
{ "title" : "MF", "year" : 2016 }
{ "title" : "Que Pena Tu Vida Mx", "year" : 2016 }

db.movieDetails.find({year:2016},{_id:0,title:1,year:1}).skip(2)
{ "title" : "Untitled J.J. Abrams/Chris Alender Sci-Fi Project", "year" : 2016 }
{ "title" : "Elf ll", "year" : 2016 }
{ "title" : "MF", "year" : 2016 }
{ "title" : "Que Pena Tu Vida Mx", "year" : 2016 }
</pre>
4. **cursor.limit()**  -Use the limit() method on a cursor to specify the maximum number of documents the cursor will return.
<pre>
db.movieDetails.find({year:2016},{_id:0,title:1,year:1}).limit(3)
{ "title" : "Ég Man Þig", "year" : 2016 }
{ "title" : "The Duke: Based on the Memoir 'I'm the Duke' by J.P. Duke", "year" : 2016 }
{ "title" : "Untitled J.J. Abrams/Chris Alender Sci-Fi Project", "year" : 2016 }
</pre>

<pre>
db.movieDetails.find({$and:[{"tomato.meter":{$exists:true}},{year:{$in:[2015,2016,2014]}}]},{_id:0,title:1,year:1,"tomato.meter":1})
{ "title" : "A Million Ways to Die in the West", "year" : 2014, "tomato" : { "meter" : 33 } }
{ "title" : "Slow West", "year" : 2015, "tomato" : { "meter" : 92 } }
{ "title" : "Dawn of the Planet of the Apes", "year" : 2014, "tomato" : { "meter" : 90 } }
{ "title" : "Alien Abduction", "year" : 2014, "tomato" : { "meter" : 25 } }
{ "title" : "Alien Outpost", "year" : 2014, "tomato" : { "meter" : 15 } }
{ "title" : "Son of a Gun", "year" : 2014, "tomato" : { "meter" : 63 } }
{ "title" : "Wild", "year" : 2014, "tomato" : { "meter" : 90 } }
{ "title" : "Wild Tales", "year" : 2014, "tomato" : { "meter" : 95 } }
{ "title" : "The Other Woman", "year" : 2014, "tomato" : { "meter" : 23 } }
{ "title" : "Woman in Gold", "year" : 2015, "tomato" : { "meter" : 54 } }
{ "title" : "The Woman in Black 2: Angel of Death", "year" : 2014, "tomato" : { "meter" : 21 } }
{ "title" : "Big Hero 6", "year" : 2014, "tomato" : { "meter" : 89 } }
{ "title" : "Big Eyes", "year" : 2014, "tomato" : { "meter" : 72 } }
{ "title" : "Gone Girl", "year" : 2014, "tomato" : { "meter" : 88 } }
{ "title" : "Jurassic World", "year" : 2015, "tomato" : { "meter" : 71 } }
{ "title" : "Run All Night", "year" : 2015, "tomato" : { "meter" : 61 } }
{ "title" : "Night at the Museum: Secret of the Tomb", "year" : 2014, "tomato" : { "meter" : 49 } }
{ "title" : "The Amazing Spider-Man 2", "year" : 2014, "tomato" : { "meter" : 53 } }
{ "title" : "As Above, So Below", "year" : 2014, "tomato" : { "meter" : 26 } }

db.movieDetails.find({$and:[{"tomato.meter":{$exists:true}},{year:{$in:[2015,2016,2014]}}]},{_id:0,title:1,year:1,"tomato.meter":1}).sort({"tomato.meter":-1})
{ "title" : "Wild Tales", "year" : 2014, "tomato" : { "meter" : 95 } }
{ "title" : "Slow West", "year" : 2015, "tomato" : { "meter" : 92 } }
{ "title" : "Dawn of the Planet of the Apes", "year" : 2014, "tomato" : { "meter" : 90 } }
{ "title" : "Wild", "year" : 2014, "tomato" : { "meter" : 90 } }
{ "title" : "Big Hero 6", "year" : 2014, "tomato" : { "meter" : 89 } }
{ "title" : "Gone Girl", "year" : 2014, "tomato" : { "meter" : 88 } }
{ "title" : "Big Eyes", "year" : 2014, "tomato" : { "meter" : 72 } }
{ "title" : "Jurassic World", "year" : 2015, "tomato" : { "meter" : 71 } }
{ "title" : "Son of a Gun", "year" : 2014, "tomato" : { "meter" : 63 } }
{ "title" : "Run All Night", "year" : 2015, "tomato" : { "meter" : 61 } }
{ "title" : "Woman in Gold", "year" : 2015, "tomato" : { "meter" : 54 } }
{ "title" : "The Amazing Spider-Man 2", "year" : 2014, "tomato" : { "meter" : 53 } }
{ "title" : "Night at the Museum: Secret of the Tomb", "year" : 2014, "tomato" : { "meter" : 49 } }
{ "title" : "A Million Ways to Die in the West", "year" : 2014, "tomato" : { "meter" : 33 } }
{ "title" : "As Above, So Below", "year" : 2014, "tomato" : { "meter" : 26 } }
{ "title" : "Alien Abduction", "year" : 2014, "tomato" : { "meter" : 25 } }
{ "title" : "The Other Woman", "year" : 2014, "tomato" : { "meter" : 23 } }
{ "title" : "The Woman in Black 2: Angel of Death", "year" : 2014, "tomato" : { "meter" : 21 } }
{ "title" : "Alien Outpost", "year" : 2014, "tomato" : { "meter" : 15 } }

<i><b>SKIP-SORT-LIMIT - The order of placement doesn't matter. It is always SORT followed by SKIP, which is followed by LIMIT</i></b>
db.movieDetails.find({$and:[{"tomato.meter":{$exists:true}},{year:{$in:[2015,2016,2014]}}]},{_id:0,title:1,year:1,"tomato.meter":1}).sort({"tomato.meter":-1}).limit(5)
{ "title" : "Wild Tales", "year" : 2014, "tomato" : { "meter" : 95 } }
{ "title" : "Slow West", "year" : 2015, "tomato" : { "meter" : 92 } }
{ "title" : "Dawn of the Planet of the Apes", "year" : 2014, "tomato" : { "meter" : 90 } }
{ "title" : "Wild", "year" : 2014, "tomato" : { "meter" : 90 } }
{ "title" : "Big Hero 6", "year" : 2014, "tomato" : { "meter" : 89 } }

db.movieDetails.find({$and:[{"tomato.meter":{$exists:true}},{year:{$in:[2015,2016,2014]}}]},{_id:0,title:1,year:1,"tomato.meter":1}).sort({"tomato.meter":-1}).limit(5).skip(2)
{ "title" : "Dawn of the Planet of the Apes", "year" : 2014, "tomato" : { "meter" : 90 } }
{ "title" : "Wild", "year" : 2014, "tomato" : { "meter" : 90 } }
{ "title" : "Big Hero 6", "year" : 2014, "tomato" : { "meter" : 89 } }
{ "title" : "Gone Girl", "year" : 2014, "tomato" : { "meter" : 88 } }
{ "title" : "Big Eyes", "year" : 2014, "tomato" : { "meter" : 72 } }

db.movieDetails.find({$and:[{"tomato.meter":{$exists:true}},{year:{$in:[2015,2016,2014]}}]},{_id:0,title:1,year:1,"tomato.meter":1}).skip(2).limit(5).sort({"tomato.meter":-1})
{ "title" : "Dawn of the Planet of the Apes", "year" : 2014, "tomato" : { "meter" : 90 } }
{ "title" : "Wild", "year" : 2014, "tomato" : { "meter" : 90 } }
{ "title" : "Big Hero 6", "year" : 2014, "tomato" : { "meter" : 89 } }
{ "title" : "Gone Girl", "year" : 2014, "tomato" : { "meter" : 88 } }
{ "title" : "Big Eyes", "year" : 2014, "tomato" : { "meter" : 72 } }

db.movieDetails.find({$and:[{"tomato.meter":{$exists:true}},{year:{$in:[2015,2016,2014]}}]},{_id:0,title:1,year:1,"tomato.meter":1}).limit(5).skip(2).sort({"tomato.meter":-1})
{ "title" : "Dawn of the Planet of the Apes", "year" : 2014, "tomato" : { "meter" : 90 } }
{ "title" : "Wild", "year" : 2014, "tomato" : { "meter" : 90 } }
{ "title" : "Big Hero 6", "year" : 2014, "tomato" : { "meter" : 89 } }
{ "title" : "Gone Girl", "year" : 2014, "tomato" : { "meter" : 88 } }
{ "title" : "Big Eyes", "year" : 2014, "tomato" : { "meter" : 72 } }


</pre>
