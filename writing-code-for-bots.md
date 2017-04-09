Writing code for the Dodido platform
====================================
Using the Dodido platform, user requests stated in natural langauge such as English are translated into a computer program written in Javascript. Each user request is translated to javascript code based on dictionary entries written by Bot makers. The Dodido platform offers an API for operations such as communicating with users and storing data on the Dodido server. In this document we will explain how to write bot Javascript code that uses the capabilities of the Dodido platform. It is possible not to use any of the API calls and mechanisms descrited here, but it sure is easier writing bots using them.

## Generated Code 
Whe a javascript function is mapped to a dictionary concept or pattern it is not called directly. Each function is wrapped in a dispatcher function that manages execution conntext and promise lifecycle. Take for example the following dictionary entry:

```
{"pattern":"hello world","type":"action","bind":"helloWorld@dodido/test-basic"}
```

It will translate to the following code:

```
da(require('dodido/test-basic').helloWorld)(frame)
```

`da` is a dispatching function that calls the `helloWorld` function. The `da` function  does the following:

1. It waits until all arguments that are promises are resolved. This way, the function programmer does not need to handle arguments that are promises

2. Appends a context frame object as the last argument. The context frame is an object representing the context in which the function was called. It functionality is described over [here][context_frame_object].

## Writing a mapped function
There are three basic types of mapped functions: actions, expressions and classes.

1. **Actions** represents something the bot should do. For example, the dictionary entry `hi there` might be mapped to the function `greetings` that greets the bot user. This is an action. Actions do not need to return any values. However, in many cases, the actions may not complete immediately. For examples, actions that need to communicate with other servers using HTTP are aysnchronous. The Dodido framework relies on Javascript promises to handle asynchronicity. The action function should return a promise that resolves when the asynchronous operation is completed. The bot will not continue to the next operation until the promise is resolved. If a promise returned by the function is rejected, the bot will send an error message to the user with the first argument of the `reject` function as the error message.

2. **Expressions** represent a function that returns a value. For example, the dictionary entry `today` will be mapped to an expression function returning a date object for today. The result of the expression function is passed to some other expression function or to an action function. The text `what meetings do I have today` might be written as a meeting query function that takes the result of the `today` function as an argument. Unlike action functions, expression functions must return a value. The value may be a regular Javascript object or it may be a promise resolving to the value of the expression. The Dodido framework will wait until the expression is resolved before passing it on to the action function using its value.

3. **Classes** represent natural language concepts that are mapped to Javascript objects. The property `bindClass` usually points to a constructor function returning a new object of that class. The concept `customer` in a CRM bot may be mapped to a Javascript constructor named `customer`. The Dodido platform will then map some actions such as `create a new customer` or `the name of the customer is 'John Doe'` to object code sush as `new customer()` and `customer.name = 'John Doe'`. Some details of writing code mapped to concepts can be found [here][mapping-concepts-to-objects]. 


## Context Frame Object
As described earlier, each mapped function is dispatched by the dispatcher function, adding a context frame argument at the end of the argument list. The context frame provides the interface for communicating with the bot user, interacting with context and with user entities.

The context frame API can be divided to three main functionality groups:
* Interact with the user
* Manage context
* Manage user entities

### Interact with the user
Sends events to the client to facilitate interaction with the bot user. The exact manifestation of these functions depend on the bot client implementation. The API sends the events to the client application. For most bot implementations, only this group of functions will be required.

#### say(text)
Send a text message to the user. This is the usual way the bot interacts with the bot user.
``` js
function greet(d){
	d.say('Hi there. I am a bot');
}
```
#### log(text[,text2...])
Send a log message to the user client. This is used for development purposes and acts as `console.log`. It's exact implementation depends on the client.
``` js
function greet(d){
	d.log('I am going to ask the user something');
	d.say('Hi there. I am a bot');
}
```

#### error(message,code)
Sends an error message to the bot client. The exact implementation depends on the bot client.

``` js
function greet(d){
	d.error('This function is not implemented yet','not-implemented');
}
```
#### show(content,type)
Show some JSON content in `type` format. The implementation of this function is client dependant. It is a general way of passing data for display to the client. See [here](https://github.com/dodidoio/hucomdic/wiki/Show-Format-Types) for a list of possible predefined content formats.
``` js
function someFunction(d){
	d.show({
		title: 'This is the title of the file',
		filename: 'my-text-file.txt',
		contentType: 'text/plain',
		data: 'aGVsbG8gd29ybGQ='
		},'file);
	});
}
```
#### ask(question, expecting/options,timeout)
Ask the user a question and receive the answer. It takes the following arguments:
* **question** - a string with a question to ask
* **expecting** - either a string with the expected type of answer. This can be any type defined in the dictionary. Default type is `text` but it can also be other types like `customer name` or `url`. The type is used by the NLP engine to translate user text to javascript code. The return value will be the value of the expression specified by the user
* **options** - Alternatively, the second argument can be an array of strings of possible answers. The user will be choose from a list of options, usually implemented as a list of buttons.
* **timeout** - timeout in milliseconds - The function will fail if the user did not answer within `timeout` milliseconds. Default is 30 seconds.

The function returns a promise that is resolved to the users answer or rejected when the question timed-out or when user's answer cannot be interpreted.

``` js
function greet(d){
	d.ask('What is your name').then((response)=>{
		d.say('Nice meeting you ' + response);
	}).catch((err)=>{
		if(err === 'timeout'){
			d.say('You did not answer! That is very rude');
		}else if(err === 'fail'){
			d.say('Sorry, I could not understand what you said');
		}
}

function menu(d){
	d.ask('What would you like to do now',['take a brake','drink coffe','go over my mail (just kidding)']).then((res)=>{
		d.say('You said ' + res);
	});
}
```
### Manage Context
Any processing of user requests depends on the context in which the request was called. The phrase "show it" can mean different things depending on the previous user interactions (the context). This group of functions manage the user context. In most cases, the context will be managed automatically by the default implementation, so no coding is required. The conversation context is stored in the database at the end of the request processing and rertrieved back again 

#### getContextObject(type)
[TODO]
#### getContextObjectByName(type)
[TODO]
#### emitObject(obj,tag)
[TODO]

### Manage user entities
User entities are entities (Javascript objects) that the user may relate to. They can be referenced in user requests (like with user contacts when the user says `call john`) or retrieved in bot Javascript code.

#### saveUserEntity(entity,id,meta)
[TODO]
#### loadUserEntity(id)
[TODO]
#### deleteUserEntity(id)
[TODO]

## Mapping concepts to objects
When translating natural language into javascript code, concepts are treated as object oriented classes. Think of it as object oriented natural language. Each concept may have properties that are referenced as javascript properties. Collections are implemented as arrays. Take an example of the concept "table". The concept can be bound to a class constructor Table@ownername/some-package. The request `create a new table` will be translated to the code `new require('ownername/some-package').Table()`. Adding a column would translate to something like `table.columns.push(new require('ownername/some-package').Column())`. Setting the title of the table would translate to `table['title'] = 'new table title'`. 

It is possible to set specific functions to be used instead of the default object oriented style. When using function calls the context frame is also passed to the function which allows the code to ask the user questions or interact in any other way. Some functionality is not part of the Javascript built-in object handling so programmers that want to support such functionality need to provide specialized functions that map to natural language actions. The following table shows the functionality that can be mapped from natural language to programming language when working with concepts:

The following table specifies the functions that will be invoked if exists instead of typical object oriented implementation:


Action | Function Call | Default Implementation
:--- | :--- |:--- |
create new | `require('package/owner').Object.create(meta,spec,frame)` [2]| `new require('package/owner').Object(meta,spec,frame)`[2]
delete | `object.delete(frame)` | `object.delete(frame)`
get property | `object.get(propertyName,frame)` | `object['property name']`
set property | `object.set(propertyName,value,frame)`| `object['property name'] = value` 
load entity | `object.load(frame)` | `object.load(frame)`
object from text (like in name)  | `require('package/owner').Object.fromText(text, frame)` | `new require('package/owner').Object(text,frame)`
add to collection | collection.push(element) | collection.push(element)
get element in collection by position | collection.at(pos,frame)| collection[pos] 
serialize object | `JSON.stringify(object)`| `JSON.stringify(object)`
deserialize object | the JSON object is created with the bindClass prototype as prototype | same
compare objects | x.canonical() === y.canonical() | ===
initialize object [1] | $init(frame) | no action taken

[1]: Called after completed creation of a new concept instance. If the create call includes property settings like `create a new user named John Doe`, this function is called after all properties are set.In the example, the following actions will take place:
1. The platform will create a new user entity
2. It will set its `name` property to "John Doe"
3. It will call the `$init` property function of the user object

[2]: The meta argument is the meta-data such as name of concept and bind function. The spec is an initializer object where each property represents a property that should be in the constructed object
### Metadata
Any object created or used by the Dodido framework may have a property `$meta`. All metadata required for the Dodido platform is stored in this property. The meta data property is added to newly created objects after construction. The $meta property will always be an object with several properties that are used to manage the objects as described in the following table:

Property | Purpose
:--- | :--- 
name | The name of the entity the object represents. this is used so user can refer to the entity by name. For a customer entity in a CRM application, the name can refer to a name of the customer. The user can refer to this entity by its name in any natural language interaction.
type | The type of the entity using the type defined in the concept dictionary entry
class | A reference to the constructor function of the object. This can be used to reconstruct the javascript object from its JSON format

## Converting data using `as` function
In different situations, entities should be displayed in different ways. A task can be displayed differently when there is an html web view or as a cell within a table. Each object can provide specialized display options using the `as` function translating to the various possible display formats. The `as` function is called whenever a display or integration in a collection display is required. If the object does not have the function, the system will use a general purpose `as` function. If a display type is not supported, the function should return `null`.

Here is a list of display types used by the interact module:

Type | Description | Format
:--- | :--- | :--
name | The name of the entity | string
cell | The entity as displayed in a table cell | string
text | Stand alone text representation of the entity | string
entity-properties | List of properties of the entity | 
description | Description of the entity. This will be displayed along with name of the entity separately. | string
context-actions | An array of action specifications for context menu actions| an array of strings in the form of `title:action` or `action`[1]

[1] When the action is activated, the action is called as if the user sent that request with the entity in context of the the request

