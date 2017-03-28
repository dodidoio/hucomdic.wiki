Show Format Types
=================

The `show` function of the context frame [[TODO reference]] is function that should be called to display content on the bot client. The function takes a first argument which is a JSON object and a second type argument which specifies the format of the data object. In this document we describe the various formats used to show content on the bot client. The bot client should attempt to display the type it receives via the show call or convert it to another content type it supports. Note that the client should be able to handle JSON structures with missing properties.

## text
The most basic format. The object is a string, to be displayed as plain message text.
```
show('This is a plain message','text);
```

## file
This is used to display or download a file. It has the following properties:

Property | type | Description
:--- | :-- | :---
filename | string | The name of the file
title | string | Title of the file
filename | string | Name of the file
contentType | string | A mime style contentType string
data | string | a base64 encoded file content

```
show({
	title: 'This is the title of the file',
	filename: 'my-text-file.txt',
	contentType: 'text/plain',
	data: 'aGVsbG8gd29ybGQ='
	},'file);
});
```

## entity-summary
Intended to show some entity with additional information or image. It has the following properties:

Property | type | Description
:--- | :-- | :---
id | string | a string that uniquely identifies the entity
name | string | name of the entity
title | string | Title of the entity - This should be used in the title of the entity widget
description | string | Description of the entity
content | string | The content of the entity for conent based entities
link | url | a link to a web url of the entity
image | url | a url the image file of the entity.

example:
```
show({
	id: 'Orson_Welles',
	name: 'Orson Welles',
	title: 'Orson Welles',
	description: 'an American actor, director, writer, and producer who worked in theatre, radio, and film.',
	link:'https://en.wikipedia.org/wiki/Orson_Welles',
	image:'https://en.wikipedia.org/wiki/Orson_Welles#/media/File:Orson_Welles_1937.jpg'
	},'entity-summary');
```

	
})

## short text
A string with short representation of the entity. Example of usage is in a list.This should only show a summary of the issue. Assume title/name is not displayed separately.

## entity-list
Simply an array of entity-summary JSON objects.

## table
A tabular organization of content. 

Property | type | Description
:--- | :-- | :---
title | string | Title of the table
columns | array of strings | An array of table column names
rows | array of array of string| An array of rows, each row is an array of strings with content of cell

```
show({
	title: 'Academy Awards for Best Picture',
	columns: ['film','year'],
	rows: [
		['Spotlight',2015],
		['Birdman',2014]]
	},'table');
```

## facebook
Send a JSON message using the Facebook message format. This is intended for Messenger bots, the BotEngine just passes the message using Facebook API.