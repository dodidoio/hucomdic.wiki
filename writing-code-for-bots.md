Writing code for the Dodido platform
====================================
Dodido is a platform for executing code generated using the human-computer dictionary. Each user request is translated to javascript code based on dictionary entries written by Bot makers. The Dodido platform offers an API for operations such as communicating with users and storing data on the Dodido server. It is possible not to use any of the Dodido platform services but that would make writing bots much more difficult.

## Generated Code 
Whe a javascript function is mapped to a dictionary concept or pattern it is not called directly. It is wrapped within a dispatching function that has sevaral functions. For example, the following dictionary entry 
```
{"pattern":"hello world","type":"action","bind":"helloWorld@dodido/test-basic"}
```
will translate to the following code:
```
da(require('dodido/test-basic').helloWorld)(frame)
```
da is a dispatching function that calss the `helloWorld` function. It does the following:
1. Wait for all arguments that are promises to resolve
2. Appends a context frame object as the last argument as described in the next section.

## Context Frame Object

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
