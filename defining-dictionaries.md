Defining Dictionaries
=====================
The human-computer dicitonary is a collection of dictionary entries devloped by the community and managed by the human-computer dictionary server. Dictionary entries are defined in a JSON documents. Each JSON document is a package containing a group of entries. Each entry is a mapping between a human concept and a javascript function. The dictionary files are uploaded to the server using the hucomdic utility.

This document describes the format of dictionary package JSON document.

## Packages
Packages are a grouping of dictionary entries for management purposes. Each package is defined using a JSON file using the format {package-name}.dic. Package names can use alphanumeric characters including spaces, underscore and dashes. Packages can be refered to using the format ownername/packagename.

The top level properties of the JSON object are:

### description
A text description of the package. This description is displayed when the package appears in the web site search results

### access
Define who can view and use the package. Currently the possible options are: 
* public - anybody can view and use the package.
* unlisted - anybody can use the package but it is not retrieved in search results in the human-computer dictionary website.
If access is not specified, unlisted is assumed.

### entries
An array of objects, each one of them defining a dictionary entry. Entries are basically a combination of 
* pattern - the pattern to match
* type - hte type of the concept - what is it
* binding - a binding to a javascript function:
```
{"pattern":"next week","type":"date",bind":"nextWeek@dodido/datetime"}
```
The pattern "next week" can be matched when expecting a type "date" and when matched it is bound to the function nextWeek in module datetime.js located in the dodido contributor working directory.

Patterns can contain references to types:
```
{"pattern":"create a meeting [date]","type":"action",bind":"createMeeting@dodido/meetings"}
```
This pattern will require matching a pattern of type `date` after the text `create a meeting`. When the parser receives the text "create a meeting next week", it will call the function `nextWeek` and pass its returned value to the function `createMeeting`. Each pattern type represents an argument passed to the pattern bound function in order of appeareance.

The generated program for the request `create a meeting next week` will look something like this:
<a name="bind-arguments"></a>
```js
require('dodido/meetings').createMeeting(require('dodido/datetime').nextWeek());
```
The actual code will not look like this. Functions are wrapped with wrapper functions, but conceptually, this is what the generated code will look like.

## Pattern Entries
Pattern entries are JSON objects defining mapping natural language textual expression to javascript functions. They contain the following fields:

### pattern
Patterns are the mechanism for matching a text sequence with a function or class. The basic pattern form is similar to BNF type of rules. The basic pattern contains a sequence of characters and possibly, a typed pattern, enclosed in square brackets:

```json
{"pattern":"hi there","type":"action"}
{"pattern":"New York","type":"location"}
{"pattern":"show directions to [location]","type":"action"}
```
These pattern will match user requests:

```
> hi there
> show directions to New York
```

Pattern types are enclosed in brackets. The '[' character can be escaped with backslash:
```json
{"pattern":"\\[not a type]"}
```
Note that backslashes always come in doubles as they need to be escaped.

### type
The type property defines the type of the pattern, or the type of slot it can fill. In the pattern `show directions to [location]`, any pattern with type location can fill in the location slot. It is important to note that types relate to parsing of the request, they do not affect the generated javascript program. 

types must start with a lower-case character followed by any lower-case character,digits,space or dash.

As a rule, all user requests are parsed as type **action**. 

#### Built-in Types
There are several built-in types that can be used by any defined patterns.
* text - a text sequence, interpreted as a javascript string. Text can either be enclosed using double quote or unquoted.
* number - any number
* integer
* float - a floating point number

```
{"pattern":"my name is [text]}
```

#### Collection Types
Collection types are types that represent a collection of entities of the type. They are denoted by appending a start to the singular type like this: `location*`.

### context
Each pattern definition can specify context relating conditions that determine if the pattern is relevant in a certain context. Context conditions are defined in the property `context` as an array of context condition strings or a string with semicolon delimited context conditions. These are the possible context conditions:

#### active object type is {type}
The active object is the object that can be referenced using the pronouns it,he,she, they, or using the possesive its, her, his. It can be used like this:
```
{"pattern":"his address","type":"location","context":"active object is customer"}
```
This pattern will only match when the active object is of type customer like here:

```
> Which customer is closest to my location
> What is his address
```

#### {type} in context
A specific type is in context. this is the entity that can be refered to as the {type} (like *the customer*).

### bind
Each pattern must be bound to a javascript function. Otherwise it will be impossible to generate the code from the parse. The bind property specifies the function binding. The bind format is:

```
{"bind":"functionName@module-name}
```

The module-name should be the name of the javascript file in the working directory or in child directories like this:

```
{"bind":"functionName@path/to/folder/module-name}
```

The module-name can also refer to node modules installed in the node_modules folder under the dictionary file directory.

When a pattern includes types, the types are passed as arguments to the bound function. See an example [here](#bind-arguments)

### Complex Binding
Sometimes, the text pattern does not match directly to a function, or the order of arguments should be different. It is possible to specify the arguments passed to the function like this:

```
{"pattern":"tomorrow","bind":"parseDate@dodido/datetime 'tomorrow'}
{"pattern":"show directions to [location]","bind":"directions@google-maps/owner 'my location', $0}
```
The binding function is followed by a space and then a comma separated list of arguments. The first type can be referenced as $0, the second as $1 etc.

### regex
Regular expressions can be used instead of the regular `pattern` properties. They use the regular expression syntax to define the pattern. The output or regular expressions is always a string so the `bind` property is ignored in case of regular expressions. The regular expression body is defined as a string so it is important to remember to duplicate backslashes are patterns that are defined using regular expressions:

```
{"regex":"\\d*","type":"number"}
```
When both properties, `pattern` and `regex` are defined, `pattern` takes precedence.

The regular expression support is very limited. In includes the following features:
* TODO specify

## Concept Entries
Just like expressions can be bound to functions, concepts can be bound to classes. Concepts are entities that have properties. Concepts are mapped to classes and their properties to class properties. Here is an example:

```
{
	"bindClass":"Customer@dodido/crm",
	"type":"customer",
	"properties":[
		"name":"address","type":"location",
		"name":"phone number","type":"phone number",
		"name":"nice","type":"boolean"
	]
}
```

The parser can now understand the following phrases {and the corresponding pseudocode}:

```
> what is the address of John Doe {show(get('John Doe').address)}
> change his phone number to 765-987-9876 {getActiveObject()['phone number']='765-987-9876'}
> Is he nice? {show(getActiveObject().nice === true)}
```
The following properties can be used to define concept definitions:

### bindClass
The javascript class to bind to, pointing to the constructor function of the object, similar to `bind` property in expression entries. Creating a new object of this type will call the bindClass function with new.

### type
The type of the concept. This is used to match the concept to patterns and context conditions.

### properties
An array of property object describing the properties of the concept. Each property object may have the following properties:
* **name** - name of the property - e.g.`home address`. Property names may contain any alphanumeric character, space, underscore or dash.
* **type** - type of the property - e.g.`location`
* **bind** - an optional javascript property name to use. By default, the bind value is the same as the property name.

### Unique Property Classes
The system identifies certain property formats as unique and gives them some "special treatment". They are expanded using [meta patterns] in a manner unique to the property class to support other ways of using them.

TODO complete
* **Collections** - any property with a plural type like `row*` are marked `collection`. Users can then use syntax like `add a new row to the table` without specifying this form explicitly.
* **Traits** - any property with type `boolean` is interpreted as a trait. For a property name `nice`, users can then use phrases like `is he nice` and `show a list of all people that are not nice`.

## Pattern Expansion
TODO
## The Parsing Engine
TODO
All dictionary entries are used by the parsing engine to process incomming user request and generate javascript code. It is not a typical programming language parser. It is non-deterministic, trying to produce the best, most reasonable parse.

### Case sensitivity
TODO
