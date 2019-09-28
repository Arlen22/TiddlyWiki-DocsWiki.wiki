* To set up a development environment, follow this YouTube playlist:   
[How to work with a TiddlyWiki development environment](https://www.youtube.com/playlist?list=PLuiC_HFhI4OxtThoQf92ws875R9zgNGSd) from Mario Pietsch, January 2018  
**Short summary**:  
✔ Brackets with git extension  
✔ fork https://github.com/Jermolene/TiddlyWiki5
* create a new subdirectory in the `plugins` directory:    
I have chosen the name **MWE**, an abbreviation of minimal working example, for this guide.  
[[❓ Image explaining the meaning of the directory name]]  
* create a new subdirectory in the new directory with the plugin name: `helloworld`    
* create new files in the latter:  
`plugin.info`  
`readme.tid`  
`hello.tid`
* edit `readme.tid`:     
```
This example plugin creates a new tab "hello" within this plugin description and outputs the string "Hello, World!".
```
* edit `plugin.info`:
```
{
	"title": "$:/plugins/MWE/helloworld",
	"description": "'Hello, World!' plugin",
	"author": "%your_name%",
	"core-version": ">=5.1.21",
	"list": "readme hello"
}
```
* edit hello.js:
```
/*\
title: $:/plugins/MWE/helloworld/hello.js
type: application/javascript
module-type: ?? startup

A minimal working example of a TiddlyWiki plugin.

\*/
(function(){

})();
   
``` 




**It's going to go further.**