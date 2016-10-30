Working with Dictionary Files
=======================================

## Purpose
The human computer dictionary project's goal is to be able to tranlate human languages such as English into computer code, specifically javascript. An overview can be found here {TODO fillin}. The purpose of this document is to describe the format used to define dictionary entries using the .dic file format.

## Packages
Packages are a grouping of dictionary entries for management purposes. Each package is defined using a JSON file using the format {package-name}.dic. Package names can use alphanumeric characters including spaces, underscore and dashes. The top level properties of the JSON object are:

### description
A string description of the package. This description is displayed when the package appears in the web site search results

### include
An array of strings with names of packages to include in this package. Each package name is in the format username/packagename like this:
```
"include":["dodido/address","dodido/phonenumber"]
```
### access
Define who can view and use the package. Currently the possible options are: 
* public - anybody can view and use the package
* unlisted - anybody can use the package but it is not retrieved in search results
If access is not specified, public is assumed.


### entries
An array of objects, each one of them defining a dictionary entry. Entries are basically a combination of a pattern, a type and a binding to a javascript:
```
{"pattern":"next week","type":"date",bind":"nextWeek@dodido/datetime"}
```
The pattern "next week" can be matched when expecting a type "date" and when matched it is bound to the function nextWeek in module datetime.js located in the contributor working directory.

Patterns can be hierarchical like this:
```
{"pattern":"create a meeting [date]","type":"action",bind":"createMeeting@dodido/meetings"}
```
When the parser receives the text "create a meeting next week", it will call the function `nextWeek` and pass it to the function `createMeeting`. Each contained pattern represents an argument passed to the container pattern in order of appeareance.

## Binding
The actual binding of patterns to functions is a bit more complex. Each function is wrapped with a wrapping function. The wrapping function does several things:
* Wait for promises - if some of the arguments are unresolved promises, for example in case of functions waiting for http requests, the wrapper waits for the arguments to resolve before passing them to the bound function. This can be very useful when the arguments are functions calling HTTP REST APIs
* Pass a context argument - The context argument is a Dodido class, always passed as the last argument to the function. This argument can be used for any of the Dodido services TODO fill reference

## Patterns
Patterns are the mechanism for matching a text sequence with a function or class. The basic pattern form is similar to BNF type of rules, but beyond that they can depend on context (TODO reference) and expanded using meta-patterns which are like pattern templates(TODO reference).

The basic pattern contains a sequence of characters and possibly, a contained pattern, enclosed in square brackets:
```
{"pattern":"hi there"}
{"pattern":"show directions to [location]}
```
* pattern: a pattern text. Contained patterns are denoted with square brackets. The character "[" can be escaped using backslash like this "\\[".

### Built-in Patterns
There are several built-in patterns that can be used by any defined patterns. They are:
* text - a text sequence, interpreted as a javascript string. Text can either be enclosed using double quote or unquoted.
```
{"pattern":"my name is [text]}
```
### Collection Types
Collection types are types that represent a collection of entities of the type. They are denoted by appending a start to the singular type like this: `location*`.

### Context Conditions
Each pattern definition can specify context relating conditions that determine if the pattern is relevant in a certain condition. Here are the possible context related conditions

#### active object type is {type}
The active object is the object that can be referenced using the pronouns it,he,she, they, or using the possesive its, her, his. It can be used like this:
```
{"pattern":"its address","type":"text","context":"active object is customer"}
```
#### {type} in context
A specific type is in context. this is the entity that can be refered to as the {type} (like *the customer*).

### Parsing Engine
TODO
### Case sensitivity
TODO

## Function Binding Entries
Function binding entries refer to binding of actions and expressions to javascript functions. 

**Actions** are patterns with type "action", representing operations the system should execute. Action functions should either return `true` when the action is successful or `false` when it fails. Asynchonous actions should return a promise with the relevant boolean return value.

```
{
	"pattern":"show directions to [location]",
	"type":"action",
	"bind":"showDirections@dodido/google-maps"
}
```

The dodido server expects users requests to parse as actions, unless the message is an answer to a question TODO see ...

**Expressions** are natural language expressions that are bound to javascript functions representing a calculated value. The bounded functions should return the expression's value as a simple javascript value or a javascript promise. Conceptually, expression functions should be functional, i.e. have no side effects. Mutating values should be done using actions.

```
{"pattern":"today","type":"date","bind":"today@dodido/dates"}
{"pattern":"distance from [location] to [address]","type":"distance","bind":"distance@dodido/maps"}
```
Function patterns are defined using the following properties:

### pattern
A pattern text as described in [here][patterns]. The contained patterns are assumed to the the arguments of the bound functions.

### bind
The function to bind the pattern to in the form of
```
{"bind":"functionName@module-name}
```
The module-name should be the name of the javascript file in the working directory or in child directories like this:
```
{"bind":"functionName@path/to/folder/module-name}
```
The module-name can also refer to node modules installed in the node_modules folder under the working directory.

### type
Type represents the pattern type, or the type of slot it can fill. In the pattern `show directions to [location]`, any pattern with type location can fill in the location slot. It is important to note that the types are pattern concepts. They do not affect the generated javascript program. 

types must start with a lower-case character followed by any lower-case character,digits,space or dash.

### regex
Regular expressions can be used instead of the regular `pattern` properties. They use the regular expression syntax to define the pattern. The output or regular expressions is always a string so the `bind` property is ignored in case of regular expressions. The regular expression body is defined as a string so it is important to remember to duplicate backslashes are patterns that are defined using regular expressions:

```
{"regex":"\\d*","type":"number"}
```
When both properties, `pattern` and `regex` are defined, `pattern` takes precedence.

The regular expression support is very limited. In includes the following features:
* TODO specify

## Concepts and Class binding
Just like expressions can be bound to functions, concepts can be bound to classes. Concepts are entities that have properties. Concepts are mapped to classes and their properties are defined to class properties. Here is an example:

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

The system used [meta patterns] to expand class patterns. For example, having a concept customer with properties phone number and address, will allow users to use phrases like
```
> what is the address of John Doe
> change his phone number to 765-987-9876
> show directions to John Doe 
```
Here are the description of the properties used to define concept entities:
### bindClass
The javascript class to bind to, pointing to the constructor function similar to `bind` property.

### type
The type of the concept

### properties
An array of property object describing the properties of the concept. Each property object may have the following properties:
* **name** - name of the property - e.g.`home address`. Property names may contain any alphanumeric character, space, underscore or dash.
* **type** - type of the property - e.g.`location`
* **bind** - an optional javascript property name to use. By default, the bind value is the same as the property name.
### Unique Property Classes
The system identifies certain property formats as unique and gives them some "special treatment". They are expanded using [meta patterns] in a manner unique to the property class to support other ways of using them.

* **Collections** - any property with a plural type like `row*` are marked `collection`. Users can then use syntax like `add a new row to the table` without specifying this form explicitly.
* **Traits** - any property with type `boolean` is interpreted as a trait. For a property name `nice`, users can then use phrases like `is he nice` and `show a list of all people that are not nice`.

#### type
## Meta Patterns
Meta patterns are mechanisms for expanding patterns. Typically, they will not be used in regular package definitions. They are used to extend other patterns. They use pattern meta-data to extend the pattern. 
Here is how we expand property definitions. For the property `address` of `customer` typed `location` we generate the following patterns:

```
{
	"type":"location",
	"typeVariables":{"Property":"address","Container":"customer"}
	"pattern":"[property of a concept]"
}
```
All packages include implicitly the "concept" package which includes patterns like the following:

```
[
	{"type":"property of a concept","pattern":"[Property] of [Container]"},
	{"type":"property of a concept","pattern":"the [Property] of [Container]"},
	{"type":"property of a concept","pattern":"[Container] [Property]"},
	{"type":"property of a concept","pattern":"[Container]'s [Property]"}
]
```

to match text in the form of `address of the customer`.

TODO

##The Parsing Engine
All dictionary entries are used by the parsing engine to process incomming user request and generate javascript code. It is not a typical programming language parser. It is non-deterministic, trying to produce the best, most reasonable parse.


