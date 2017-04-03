# JSON
JSON is built on two structures:

A collection of name/value pairs. In various languages, this is realized as an object, record, struct, dictionary, hash table, keyed list, or associative array.

An ordered list of values. In most languages, this is realized as an array, vector, list, or sequence.

### What data types JSON supports, e.g., objects and arrays
- Arrays(list of things) - represented as ArrayName:[.,.,.,. ... list of items]
- Dictionaries(associative maps). {key:value,key1:value1... pairs}
- A value can be a string in double quotes, or a number, or true or false or null, or an object or an array. 
- An array is an ordered collection of values. An array begins with [ (left bracket) and ends with ] (right bracket). Values are separated by , (comma).
- An object is an unordered set of name/value pairs. An object begins with { (left brace) and ends with } (right brace). Each name is followed by : (colon) and the name/value pairs are separated by , (comma).






### The structure of JSON objects and arrays
- The top level has to be a dictionary.


### How to nest data in JSON objects and arrays


### How to read JSON

### Examples 1
{
	"Country": "India",
	"City": "Lucknow",
	"Interest": {
		"Kids": [
			"Circket",
			"Kho Kho",
			"Football"
		],
		"Women": [
			"Shopping",
			"Cooking",
			"Gossiping"
		],
		"Men": [
			"BC",
			"Driving",
			"Some more BC"
		]
	}
}

### Note1
JSON can only represent a subset of the types supported by BSON. To preserve type information, MongoDB adds the following extensions to the JSON format:

Strict mode. Strict mode representations of BSON types conform to the JSON RFC. Any JSON parser can parse these strict mode representations as key/value pairs; however, only the MongoDB internal JSON parser recognizes the type information conveyed by the format.
mongo Shell mode. The MongoDB internal JSON parser and the mongo shell can parse this mode.
The representation used for the various data types depends on the context in which the JSON is parsed.

### BSON
BSON , short for Bin­ary JSON, is a bin­ary-en­coded seri­al­iz­a­tion of JSON-like doc­u­ments. Like JSON, BSON sup­ports the em­bed­ding of doc­u­ments and ar­rays with­in oth­er doc­u­ments and ar­rays. BSON also con­tains ex­ten­sions that al­low rep­res­ent­a­tion of data types that are not part of the JSON spec. For ex­ample, BSON has a Date type and a BinData type.BSON is designed to be fast to transport and fast to decode. 
BSON was de­signed to have the fol­low­ing three char­ac­ter­ist­ics:

**Lightweight**: Keep­ing spa­tial over­head to a min­im­um is im­port­ant for any data rep­res­ent­a­tion format, es­pe­cially when used over the net­work.

**Traversable**: BSON is de­signed to be tra­versed eas­ily. This is a vi­tal prop­erty in its role as the primary data rep­res­ent­a­tion for Mon­goDB.

**Efficient**: En­cod­ing data to BSON and de­cod­ing from BSON can be per­formed very quickly in most lan­guages due to the use of C data types.