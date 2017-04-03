# JSON

### What data types JSON supports, e.g., objects and arrays
- Arrays(list of things) - represented as ArrayName:[.,.,.,. ... list of items]
- Dictionaries(associative maps). {key:value,key1:value1... pairs}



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