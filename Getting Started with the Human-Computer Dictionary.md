Getting Started with the Human-Computer Dictionary
==================================================
The Human-Computer Dictionary is a project intended for translating natural language request into computer code to enable conversational UI. The basic concept is this: Computers "understand" code such as in APIs, humans understand natural language such as English, let's build a service that translates natural language into computer code, just like translation programs can translate Italian into English. The translation service uses a Human-Computer Dictionary which maps natural language concepts into javascript code. 

In this tutorial we will go through the different stages required to build a bot using the Human-Computer Dictionary. For an overview of the Human-Computer Dictionary project, read [here](https://github.com/dodidoio/hucomdic/wiki/Overview)

1. Sign-up for the human-computer dictionary
--------------------------------------------
[TODO]

2. Prepare a hucomdic Envirnoment
---------------------------------
Adding dictionary packages (groups of entries) and javascript code (mapped to the human concepts) are done using the hucomdic command-line application. Basically, you create your own hucomdic environment on your own computer and then upload it to the server. 

Start by installing the hucomdic application using npm

```bash
$ npm install -g hucomdic
```

View the [readme](https://github.com/dodidoio/hucomdic) of the package for some more details. The command installs two global applications: `hucomdic` for uploading files to the server and `bot` for connecting to the server with a bot like command-line interface.

Now create a new directory for the hucomdic environment and initialize it

```bash
$ mkdir myhucomdic
$ cd myhucomdic
$ hucomdic init
```

You will be prompted for your username and password. The `init` command will create a `.dodido.json` file with basic connection data:

```json
{
  "server": "wss://assist.dodido.io",
  "token": "xyxyxyxyxyxyxyxyxyxyxyxyxyxyxyxyxy",
  "userid": "test",
  "lastUpdate": 1479028456465
}
```

3. Write and Upload a hucomdic Dictionary Package
-------------------------------------------------
It's time for your first dictionary package. The dodido platform uses the Human-Computer Dictionary to translate natural language into computer code. Dictionary entries are grouped in packages, each package represents a topic. Packages are defined in JSON files. A dictionary entry is basically a text pattern bound to some javascript code. 

Let's start with the inevitable hello world example. First, create a file named 'hello.dic' in `myhucomdic` dir as follows:
**Note: You will need to replace the text `test` with your own username**

```json
{
	"description":"My first hello world dictionary package",
	"entries":[
		{"pattern":"hello world", "type":"action", "bind":"helloWorld@test/first-package"},
		{"pattern":"hello there", "type":"action", "bind":"helloWorld@test/first-package"}
	]
}
```

This is a dictionary file with the entry "hello world". Whenever a user sends the request "hello world", the function `helloWorld` in the module will be called. "hello there" is a synonym invoking the same function call. Note the property `type` of the json entry object. This means that the type of the pattern is an `action`. User requests are treated as actions so this text can be sent as a user request.

The format of the `bind` property value is as follows: functionName@user/package-name. In the example above, we are refering to the function `helloWorld` defined by the user `test` in the module `first-package.js`.

Now, let's write the code to bind to the "hello world" pattern. In the myhucomdic dir, create a file named `first-package.js` with the following content:

```javascript
module.exports = {
	helloWorld : function(d){
		d.say('Hello to you too');
		return d.ask('What is your name').then((response)=>{
			d.say('Nice meeting you ' + response);
		});
	}
};
```

For each function mapped to a dictionary entry, there is an argument that is appended as the last argument. It represents the context of the function call. It can be used to interact with the user or manage the context of the conversation. Click [here](https://github.com/dodidoio/hucomdic/wiki/writing-code-for-bots) for a more detailed reference. The first function, `say` sends the message "hello to you too" to the user. The second function `ask` asks the user a question and returns a promise. The promise is resolved to the user's answer. Note that teh bot code relies heavily on ES6 promises.

Let's upload the files to the Dodido server by calling `hucomdic` from the hucomdic environment:

```bash
$ hucomdic
```

You will get a message saying "Completed uploading 2 files". The command uploads all files changed since last call to `hucomdic`.

Next, let's try the new entry using the `bot` command-line application. This app can be used for testing dictionary entries and their code. From the command-line type `bot` and you will get the bot prompt. The type the following text
**You will need to replace the text `test` with your own username**

```
$ bot
> +test/hello
> hello world
```

The `bot` command starts the bot prompt. The line `+test/hello` adds the dictionary package `hello` of the user `test` to the bot context. Now the bot can understand all dictionary entries defined in the package `hello`. We can also add additional packages we want the bot to understand. The request `hello world` is sent to the server and mapped to the `helloWorld` function. It will say "Hello to you too" and ask "What is your name" as defined in the code. You can exit the bot prompt by typing `.exit`. See the [hucomdic reference](https://github.com/dodidoio/hucomdic) or type from the command-line `bot --help` for further details.

4. Attach a Dictionary Concept to Javascript Object
---------------------------------------------------
The "hello world" example was pretty basic and some would say boring. The power of the dictinary is in  its cabability to reuse language definitions without rewriting code. The next example shows how concepts are mapped to javascript objects, providing a working conversational application without writing any code.

The next application will be a database of movies and directors. Create a dictionary file named "movies.dic" with the following content:

```json
{
	"description":"A database of movies",
	"entries":[
		{
			"entry":"concept",
			"type":"movie",
			"bindClass":"entity@dodido/user-entity",
			"properties":[
				{"name":"name","type":"text"},
				{"name":"director","type":"director"},
				{"name":"year","type":"date"}
			]
		},
		{
			"entry":"concept",
			"type":"director",
			"bindClass":"entity@dodido/user-entity",
			"properties":[
				{"name":"name","type":"text"},
				{"name":"born","type":"date"}
			]
		}
	]
}
```

In this file we defined two concepts: movie and director. The `type` property represents the concept we defined. Both concepts are bound to the class `entity` defined in `dodido/user-entity`. This represents a data entity that is stored in the Dodido database. Similarly, concepts can be bound to classes that store the data in any database, remove service or even google spreadsheet.

Each concept has properties, and each property has a `name` and a `type`. Notice that the "movie" concept has a property of type "director". Concepts can reference each other. Any bot request has a default package used for general user interaction and concept handling. After uploading the "movies.dic" dictionary entry, the bot can now understand basic concept handling. Here is an example (lines prefixed with `>` represent user requests). 
**You will need to replace the text `test` with your own username**

```
$ hucomdic
$ bot --new
> +test/movies
> +dodido/datetime
add a director
his name is Steven Spielberg
he was born on December 18, 1946
add a new director named Martin Scorsese
he was born November 17, 1942
add a movie named Jaws
its director is Steven Spielberg
add a movie Taxi Driver

```

5. Define a Bot
---------------