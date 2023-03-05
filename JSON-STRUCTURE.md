                                    **What is JSON?**
JSON stands for JavaScript Object Notation
JSON is a lightweight data-interchange format
JSON is plain text written in JavaScript object notation
JSON is used to send data between computers
JSON is language independent 

                                      **Why Use JSON?**
The JSON format is syntactically similar to the code for creating JavaScript objects. Because of this, a JavaScript program can easily convert JSON data into JavaScript objects.

Since the format is text only, JSON data can easily be sent between computers, and used by any programming language.

JavaScript has a built in function for converting JSON strings into JavaScript objects:

JSON.parse()

JavaScript also has a built in function for converting an object into a JSON string:

JSON.stringify()

JSON (JavaScript Object Notation, pronounced ;  is an [open standard] and [data interchange] format that uses [human-readable] text to store and transmit data objects consisting of [attribute–value pairs] and [arrays] (or other [serializable] values). It is a common data format with diverse uses in [electronic data interchange], including that of [web applications] with [servers].

JSON is a [language-independent] data format. It was derived from [JavaScript], but many modern [programming languages] include code to generate and [parse] JSON-format data. JSON filenames use the extension .json

The following example shows a possible JSON representation describing a person.

{
  "firstName": "John",
  "lastName": "Smith",
  "isAlive": true,
  "age": 27,
  "address": {
    "streetAddress": "21 2nd Street",
    "city": "New York",
    "state": "NY",
    "postalCode": "10021-3100"
  },
  "phoneNumbers": [
    {
      "type": "home",
      "number": "212 555-1234"
    },
    {
      "type": "office",
      "number": "646 555-4567"
    }
  ],
  "children": [
      "Catherine",
      "Thomas",
      "Trevor"
  ],
  "spouse": null
}

https://en.wikipedia.org/wiki/JSON
