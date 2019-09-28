* To set up a development environment, follow this YouTube playlist:   
[How to work with a TiddlyWiki development environment](https://www.youtube.com/playlist?list=PLuiC_HFhI4OxtThoQf92ws875R9zgNGSd) from Mario Pietsch, January 2018  
**Short summary**:  
✔ Brackets with git extension  
✔ fork https://github.com/Jermolene/TiddlyWiki5
* create a new subdirectory in the `plugins` directory:  
[[❓ Image explaining the meaning of the directory name]]  
(I have chosen the name **MWE**, abbreviation of minimal working example, for this guide.) 
* create new files in your new directory:  
`plugin.info`  
`readme.tid`  
`hello.tid`
* edit `readme.tid`:     
`This example plugin creates a new tab "hello" within this plugin description and outputs the string "Hello world!".`
* edit `plugin.info`:
```
{
	"title": "$:/plugins/MWE/hello",
	"description": "hello plugin",
	"author": "MWE",
	"core-version": ">=5.1.21",
	"list": "readme hello"
}
```

    




**It's going to go further.**