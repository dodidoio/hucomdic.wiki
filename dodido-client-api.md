<a name="module_dodido-client"></a>

## dodido-client
dodido-client enables clients to connect with the Dodido server. It can be used to upload dictionary files andbot files to the server or to handle user requests using the Dodido platform.


* [dodido-client](#module_dodido-client)
    * [~connect(url, token)](#module_dodido-client..connect) ⇒ <code>Promise</code>
    * [~signin(username, pswd)](#module_dodido-client..signin) ⇒ <code>Promise</code>
    * [~request(input, cid, isParsed, context)](#module_dodido-client..request) ⇒ <code>Promise</code>
    * [~callHandler(handler, data, cid)](#module_dodido-client..callHandler) ⇒ <code>Promise</code>
    * [~whoami()](#module_dodido-client..whoami) ⇒ <code>Promise</code>
    * [~answer(qid, response, expecting)](#module_dodido-client..answer) ⇒ <code>Promise</code>
    * [~saveFile(name, body)](#module_dodido-client..saveFile)
    * [~deleteFile(name)](#module_dodido-client..deleteFile) ⇒ <code>Promise</code>
    * [~deleteManifest(name)](#module_dodido-client..deleteManifest) ⇒ <code>Promise</code>
    * [~saveManifest(name, body)](#module_dodido-client..saveManifest)
    * [~disconnect()](#module_dodido-client..disconnect)
    * ["error" (message)](#event_error)
    * ["say" (message)](#event_say)
    * ["show" (type, body)](#event_show)
    * ["ask" (message, id, description, expecting)](#event_ask)
    * ["log" (message)](#event_log)
    * ["progress" (message)](#event_progress)
    * ["fail"](#event_fail)
    * ["upload" (body, name, title)](#event_upload)
    * ["options" (options)](#event_options)
    * ["timeup"](#event_timeup)
    * ["opened"](#event_opened)
    * ["closed"](#event_closed)
    * ["userid"](#event_userid)
    * ["token"](#event_token)

<a name="module_dodido-client..connect"></a>

### dodido-client~connect(url, token) ⇒ <code>Promise</code>
Connect to the Dodido server

**Kind**: inner method of <code>[dodido-client](#module_dodido-client)</code>  
**Returns**: <code>Promise</code> - a promise resolved when the connection is successfule. The promise is rejected if the connection                   fails with an error message  
**Emits**: <code>[opened](#event_opened)</code>, <code>[closed](#event_closed)</code>  

| Param | Type | Description |
| --- | --- | --- |
| url | <code>string</code> | the server url (e.g. wss://assist.dodido.io) |
| token | <code>string</code> | the token used to access the server. It is possible to connect without a token                          but a [signin](signin) is required before performing any actions |

<a name="module_dodido-client..signin"></a>

### dodido-client~signin(username, pswd) ⇒ <code>Promise</code>
Signin to the server after connecting without a token. This function connects to the server with specified useridand emits a token that can be used in subsequent calls.

**Kind**: inner method of <code>[dodido-client](#module_dodido-client)</code>  
**Returns**: <code>Promise</code> - an event emitter promise  
**Emits**: <code>[token](#event_token)</code>  

| Param | Type | Description |
| --- | --- | --- |
| username | <code>string</code> | the user name |
| pswd | <code>string</code> | the user password |

<a name="module_dodido-client..request"></a>

### dodido-client~request(input, cid, isParsed, context) ⇒ <code>Promise</code>
Pass a text request from the user to the Dodido server. The server parses the request and translatesit into an intermediary format that can be converted into a computer program. If only one requestinterpretaion exists, it executes it. Otherwise, it fires an [options](#event_options) event with the possible interpretations. Thebot communicates with the user by emitting events that should be handled by the API user.

**Kind**: inner method of <code>[dodido-client](#module_dodido-client)</code>  
**Returns**: <code>Promise</code> - an event emitter promise  
**Emits**: <code>[say](#event_say)</code>, <code>[options](#event_options)</code>, <code>[ask](#event_ask)</code>, <code>[show](#event_show)</code>, <code>[log](#event_log)</code>, <code>[progress](#event_progress)</code>, <code>[error](#event_error)</code>, <code>[fail](#event_fail)</code>, <code>[upload](#event_upload)</code>  

| Param | Type | Description |
| --- | --- | --- |
| input | <code>Object</code> | an object containing request data |
| input.input | <code>string</code> | the request text or an array of possible request text. The array option can                                    be used with voice input when there are several possible transcripts. The                                    text element in the array gets precedence over the rest. |
| input.expecting | <code>string</code> | the expected parse type. By default this is 'action' - meaning an action the bot                                   should take in response to a request. |
| input.packages | <code>Array</code> | an array of package names to use when processing the request. The parser looks                                  for definitions contained in these packages |
| cid | <code>string</code> | conversation id - this is a string id used to keep context of the                                   conversation. It should be unique per userid. If a single userid manages several                                  bots, the cid should be prefixed with the full name of the bot |
| isParsed | <code>boolean</code> | true if the request text is  a parsed request returned in the options transcript.                                  For regular text requests, this should be false. If the request is parsed, the                                   request function bypasses the parser and executes the request immediately. The                                  parsed format is a text string containing the binding of the request                                   interpretation to javascript code |
| context | <code>Object</code> | The context of the request. Each property name is a name of a context object that                                  may be used by the bot code. This should include data such as userid and other                                  data that may be needed by the bot code. |

**Example**  
```js
var client = require('dodido-client');client.connect('wss://assist.dodido.io','some-token').then(()=>{	return request({input:'hello world'},'some-conversation-id',false,{userid:'the userid'})	.on('say',(message)=>{ 	console.log(message);  }).on('error',(message)=>{  	console.error(message);   });});
```
<a name="module_dodido-client..callHandler"></a>

### dodido-client~callHandler(handler, data, cid) ⇒ <code>Promise</code>
Call a handler function, passing it some data object. A handler is a function defined in the human-computer dictionary. The format should be functionName@user/moduleIt uses the 'bind' format as specified in the human-computer dictionary reference.

**Kind**: inner method of <code>[dodido-client](#module_dodido-client)</code>  
**Returns**: <code>Promise</code> - an event emitter promise  
**Emits**: <code>[say](#event_say)</code>, <code>[ask](#event_ask)</code>, <code>[show](#event_show)</code>, <code>[log](#event_log)</code>, <code>[error](#event_error)</code>, <code>[upload](#event_upload)</code>  

| Param | Type | Description |
| --- | --- | --- |
| handler | <code>string</code> | a bind spec in the format functionName@owner/package |
| data | <code>Object</code> | the data to pass to the handler function as its first argument |
| cid | <code>string</code> | context id. The context may be used by the handler code |

<a name="module_dodido-client..whoami"></a>

### dodido-client~whoami() ⇒ <code>Promise</code>
Get the currently connected userid.

**Kind**: inner method of <code>[dodido-client](#module_dodido-client)</code>  
**Returns**: <code>Promise</code> - and event emitter promise  
**Emits**: <code>[userid](#event_userid)</code>  
<a name="module_dodido-client..answer"></a>

### dodido-client~answer(qid, response, expecting) ⇒ <code>Promise</code>
Answer a question the user was asked. This call should reference a previously received [ask](#event_ask).

**Kind**: inner method of <code>[dodido-client](#module_dodido-client)</code>  
**Returns**: <code>Promise</code> - an event emitter promise  
**Emits**: <code>[options](#event_options)</code>, <code>[error](#event_error)</code>, <code>[timeup](#event_timeup)</code>  

| Param | Type | Description |
| --- | --- | --- |
| qid | <code>string</code> | question id as received by [ask](#event_ask) |
| response | <code>Object</code> | a response object in the form of [request](request) input parameter or plain text |
| expecting | <code>string</code> | the expected type as received by [ask](#event_ask) - default "text" |

<a name="module_dodido-client..saveFile"></a>

### dodido-client~saveFile(name, body)
Save a file on Dodido server. The type of the file is assumed based on the dot ending - file.js is assumed to bea javascript file. The name may be a path like 'path/to/location/filename.js

**Kind**: inner method of <code>[dodido-client](#module_dodido-client)</code>  
**Emits**: <code>[error](#event_error)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | file name including the dot ending - filename.js. |
| body | <code>string</code> | file body as base64 encoded |

<a name="module_dodido-client..deleteFile"></a>

### dodido-client~deleteFile(name) ⇒ <code>Promise</code>
Delete a file from the server

**Kind**: inner method of <code>[dodido-client](#module_dodido-client)</code>  
**Returns**: <code>Promise</code> - an event emitter promise object  
**Emits**: <code>[error](#event_error)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | file name |

<a name="module_dodido-client..deleteManifest"></a>

### dodido-client~deleteManifest(name) ⇒ <code>Promise</code>
Delete a definition manifest from the server. If the manifest does not exist, no error message is returned

**Kind**: inner method of <code>[dodido-client](#module_dodido-client)</code>  
**Returns**: <code>Promise</code> - an event emitter promise object  
**Emits**: <code>[error](#event_error)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | mafniest name |

<a name="module_dodido-client..saveManifest"></a>

### dodido-client~saveManifest(name, body)
Saves a mafniest JSON object. This function is used to save JSON definition of some object like dictionary files or bot files.

**Kind**: inner method of <code>[dodido-client](#module_dodido-client)</code>  
**Emits**: <code>[error](#event_error)</code>  

| Param | Type | Description |
| --- | --- | --- |
| name | <code>string</code> | name of the file including the dot ending. The manifest type is assumed based on the dot                        ending. Eg. name.bot is assumed to be a bot definition JSON object |
| body | <code>Object</code> | a JSON manifest object |

<a name="module_dodido-client..disconnect"></a>

### dodido-client~disconnect()
Disconnect from the Dodido server

**Kind**: inner method of <code>[dodido-client](#module_dodido-client)</code>  
<a name="event_error"></a>

### "error" (message)
Report an error message to the user.

**Kind**: event emitted by <code>[dodido-client](#module_dodido-client)</code>  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>string</code> | the error message |

<a name="event_say"></a>

### "say" (message)
Send a text message to the user. When voice is enabled, this should be spoken to the user

**Kind**: event emitted by <code>[dodido-client](#module_dodido-client)</code>  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>string</code> | the message to send to the user |

<a name="event_show"></a>

### "show" (type, body)
Show a widget in the messaging platform UI. The format of the widget definition may depend on the messagingplatform.

**Kind**: event emitted by <code>[dodido-client](#module_dodido-client)</code>  

| Param | Type | Description |
| --- | --- | --- |
| type | <code>string</code> | the widget type (e.g. 'table' or 'facebook' for passing directly to Facebook messenger) |
| body | <code>Object</code> | a JSON object with the data to display in the widget specialised format |

<a name="event_ask"></a>

### "ask" (message, id, description, expecting)
Ask the user a question. The message should be sent to the user as a question (if relevant for the platform).The id and expecting fields should be stored in the conversation state so the next request will be treatedas an answer to the question.

**Kind**: event emitted by <code>[dodido-client](#module_dodido-client)</code>  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>string</code> | the question to ask |
| id | <code>string</code> | the question id. This is the reference to the question. It should be passed back                     to the server when returning the user's answer |
| description | <code>string</code> | some description of the expected answer - may be displayed to the user as                             further explanation to the question |
| expecting | <code>string</code> | the expected answer type - this specifies the patterns the parser may accept |

<a name="event_log"></a>

### "log" (message)
Log a message. This message should be sent to the application log for development purposes

**Kind**: event emitted by <code>[dodido-client](#module_dodido-client)</code>  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>string</code> | the message to send to the log |

<a name="event_progress"></a>

### "progress" (message)
Show a progress message. This is a message that should be displayed in the request view to updatethe user as to the state of the request.

**Kind**: event emitted by <code>[dodido-client](#module_dodido-client)</code>  

| Param | Type | Description |
| --- | --- | --- |
| message | <code>string</code> | the progress message |

<a name="event_fail"></a>

### "fail"
Failed to parse the request. Client should show a message notifying the user the request could not beunderstood by the bot

**Kind**: event emitted by <code>[dodido-client](#module_dodido-client)</code>  
<a name="event_upload"></a>

### "upload" (body, name, title)
Send a file to the user

**Kind**: event emitted by <code>[dodido-client](#module_dodido-client)</code>  

| Param | Type | Description |
| --- | --- | --- |
| body | <code>string</code> | the file base64 encoded |
| name | <code>string</code> | file name |
| title | <code>string</code> | file title |

<a name="event_options"></a>

### "options" (options)
The Dodido server identified several possible interpretations for the user request. The options is an arrayof possible parses. Each object in the array has the following fields:<ul> parsed - a parsed interpretation of the request using a special format incorporating the text, its parseand binding<ul> text - the interpretation in human readable text formatThe client should either choose the most likely interpretation (the first one) and send the parsed text to serverusing the request function with format parsed format or ask the user to choose between the interpretations.

**Kind**: event emitted by <code>[dodido-client](#module_dodido-client)</code>  

| Param | Type | Description |
| --- | --- | --- |
| options | <code>Array.&lt;Option&gt;</code> | an array of option objects. |
| options.transcript | <code>string</code> | the rewritten option in a format that includes the function binding.                                    This should be passed on to subsequent 'request' calls |
| options.text | <code>string</code> | the request interpretation in plain text format |

<a name="event_timeup"></a>

### "timeup"
When the server is waiting for an answer to a question, timeup event is fired when the server is no longerwaiting for the answer. After this event is fired, answer calls should not be sent to the server.

**Kind**: event emitted by <code>[dodido-client](#module_dodido-client)</code>  
<a name="event_opened"></a>

### "opened"
The connection to the Dodido server was opened

**Kind**: event emitted by <code>[dodido-client](#module_dodido-client)</code>  
<a name="event_closed"></a>

### "closed"
The connection to the Dodido server was closed

**Kind**: event emitted by <code>[dodido-client](#module_dodido-client)</code>  
<a name="event_userid"></a>

### "userid"
In response to the whoami request, return the userid

**Kind**: event emitted by <code>[dodido-client](#module_dodido-client)</code>  
<a name="event_token"></a>

### "token"
The user token - used when connecting with username/password - fires a generated token

**Kind**: event emitted by <code>[dodido-client](#module_dodido-client)</code>  
