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
Any processing of user requests depends on the context in which the request was called. The phrase "show it" can mean different things depending on the previous user interactions (the context). This group of functions manage the user context. In most cases, the context will be managed automatically by the default implementation.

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

It is possible to set specific functions to be used instead of the default object oriented style. When using function calls the context frame is also passed to the function which allows the code to ask the user questions or interact in any other way. The following table specifies the functions that will be invoked if exists instead of typical object oriented implementation:

Action|Typical Javascript Use | Alternative Function Call
:--- | :--- |:--- |
create new | `new require('package/owner').Object(frame)` | `require('package/owner').Object.create(frame)`
get property | `object['property name']` | `object.get(propertyName,frame)`
set property | `object['property name'] = value` | `object.set(propertyName,value,frame)`
object from text (like in name) | `new require('package/owner').Object(text,frame)` | `require('package/owner').Object.fromText(text, frame)`
add to collection | collection.push(element) | collection.push(element)
get element in collection by position | collection[pos] | collection.at(pos,frame)
serialize object | `JSON.stringify(object)` | Not implemented yet
deserialize object | the JSON object is created with the bindClass prototype as prototype | not implemented yet

## Hook Class Functions
The following functions are called, if exists, in specific situations. They provide a hook to be executed when certain events occur:

Function | Description
:--- | :--- |
$init(frame) | Called after completed creation of a new concept instance. If the create call includes property settings like `create a new user named John Doe`, this function is called after all properties are set.

## Meta-data
Any object created or used by the Dodido framework may have a property `$meta`. All meta-data required for the Dodido platform is stored in this property. The meta data property is added to newly created objects after construction. The $meta property will always be an object with several properties that are used to manage the objects as described in the following table:

Property | Purpose
:--- | :--- 
name | The name of the entity the object represents. this is used so user can refer to the entity by name. For a customer entity in a CRM application, the name can refer to a name of the customer. The user can refer to this entity by name.
type | The type of the entity
class | A reference to the constructor function of the object. This can be used to reconstruct the javascript object from its JSON format

## Context
In natural language, the context of the request is very significant. Phrases like "change the customer name to John Doe" references a customer entity that was referenced in the context of the conversation. Some phrases can be interpreted differently based on its context. 
## Serializing and Deserializing Context

-----------------------

The actual binding of patterns to functions is a bit more complex. Each function is wrapped with a wrapping function. The wrapping function does several things:
* Wait for promises - if some of the arguments are unresolved promises, for example in case of functions waiting for http requests, the wrapper waits for the arguments to resolve before passing them to the bound function. This can be very useful when the arguments are functions calling HTTP REST APIs
* Pass a context argument - The context argument is a Dodido class, always passed as the last argument to the function. This argument can be used for any of the Dodido services TODO fill reference

**Actions** are patterns with type "action", representing operations the system should execute. Action functions should either return `true` when the action is successful or `false` when it fails. Asynchonous actions should return a promise with the relevant boolean return value.


**Expressions** are natural language expressions that are bound to javascript functions representing a calculated value. The bounded functions should return the expression's value as a simple javascript value or a javascript promise. Conceptually, expression functions should be functional, i.e. have no side effects. Mutating values should be done using actions.
