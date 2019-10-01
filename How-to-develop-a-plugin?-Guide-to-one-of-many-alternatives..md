A minimal working example (MWE) plugin to illustrate essential TiddlyWiki techniques in solving the following task:   
The JavaScript macro **`hello`** creates a string "Hello, World!". This JS macro is called in a tiddler from the markdown and macro programming language TiddlyWiki WikiText when clicking a button and then appears "Hello, World!" in the tiddler.  

* To set up a development environment, follow this YouTube playlist:   
[How to work with a TiddlyWiki development environment](https://www.youtube.com/playlist?list=PLuiC_HFhI4OxtThoQf92ws875R9zgNGSd) from Mario Pietsch, January 2018  
**Short summary**:  
✔ Brackets with git extension  
✔ fork https://github.com/Jermolene/TiddlyWiki5
* create a new subdirectory in the `plugins` directory:    
I have chosen the name **mwe** for this guide.  
![](https://github.com/CarpeDiemKopi/images/blob/master/images/28-09-_2019_19-20-23.png)   
   ❓ still to be exchanged ❓
* create a new subdirectory in the new directory with the plugin name: `helloworld`    
* create new files in the latter:  
`plugin.info`  
`readme.tid`  
`hello.tid`  
`hello.js`
* edit `readme.tid`:     
```
This example plugin creates a new tab "hello" within this plugin description and outputs the string "Hello, World!".
```
* edit `plugin.info`:
```
{
	"title": "$:/plugins/MWE/helloworld",
	"description": "'Hello, World!' plugin",
	"author": "MWE",
	"core-version": ">=5.1.21",
	"list": "readme hello"
}
```
* edit hello.js:
```
/*\
title: $:/plugins/mwe/helloworld/hello.js
type: application/javascript
module-type: ?? startup

A minimal working example of a TiddlyWiki plugin.

\*/
(function(){

})();
   
``` 
* create a new subdirectory `mwe` in the `editions` directory
* create a new file `tiddlywiki.info`in the new directory 
```
{
	"description": "MWE edition",
	"plugins": [
		"mwe/helloworld" 
        ],
	"themes": [
		"tiddlywiki/vanilla",
		"tiddlywiki/snowwhite"
	],
	"build": {
		"index": [
			"--rendertiddler","$:/core/save/all","mwe.html","text/plain"
                         ]
                 }
}
```
* create a new subdirectory `output` in the new directory




**It's going to go further.**