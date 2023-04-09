JSON- JavaScript Object Notation
A text format for storing and transporting data
A lightweight data exchange format
language independent

The JSON format is syntactically similar to the code for creating JavaScript objects.

eg- 
{
  "Influencers": [
    {
      "name": "Jaxon",
      "age": "42",
      "Works At": "Tech News"
    },
    {
      "name": "Miller",
      "age": "35",
      "Works At": "IT Day"
    }
  ]
}

What is Jolt?
An open-source JSON to JSON transformation library written in Java developed by Bazaarvoice. 

* Provides a set of transforms, that can be "chained" together to form the overall JSON to JSON transform.
* Changes the structure of JSON data, not specific values 
* Consumes and produces "hydrated" (an object loaded with data) JSON: in-memory tree of Maps, Lists, Strings, etc. 
* A declarative rather than imperative transform.

Data transformation from one format to another- without Jolt.
1. JSON -> XML -> XSLT or STX -> XML -> JSON
2. There is another approach where you work backward from the output format to the input, which is complex for any non-trivial transform. Eg, the structure of your template will be dictated by the output JSON format, and you will end up coding a parallel tree walk of the input data and the output format in your template. Jolt works forward from the input data to the output format, which is simpler and does the parallel tree walk for you.

Alternatives to Jolt-
1. jq- command-line JSON processor
jq is written in portable C, and it has zero runtime dependencies. You can download a single binary, scp it to a faraway machine of the same type, and expect it to work.

Disadvantages of using Jolt-
Jolt is not "stream" based, so if you have a very large JSON document to transform, you need enough memory to hold it.
The transform process will create and discard a lot of objects, so the garbage collector will have work to do.
The working of Jolt involves many Java dependencies. In case, if there is any flaw in those dependencies, it would reflect in Jolt as well.
Error messages can be displayed more clearly on Jolt Demp app.



1. Shift

If no input field matches

{
  "a": "b"
}

[
  {
    "operation": "shift",
    "spec": {
      "a": "aa",
      "x": "xx"
    }
  }
]

{
  "aa" : "b"
}



2. Default

create a new object

{
  "a": "b"
}

[
  {
    "operation": "default",
    "spec": {
      "p": {
        "x": "xx"
      }
    }
  }
]


{
  "a" : "b",
  "p" : {
    "x" : "xx"
  }
}









