## Premake
Gwen's project files are managed by premake. It's nothing to be scared of. Just open the gwen/Projects folder from the command line and run

premake4 [action]

|**Action**|**Description**|
|----------|---------------|
|vs2013|Generate Visual Studio 2013 project files|
|vs2012|Generate Visual Studio 2012 project files|
|vs2010|Generate Visual Studio 2010 project files|
|vs2008|Generate Visual Studio 2008 project files|
|vs2005|Generate Visual Studio 2005 project files|
|gmake|Generate GNU Makefiles (including Cygwin and MinGW)|

It should make a new folder with your OS name. Open that folder and inside should be a project for your compiler. Simple.

**Visual Studio 2013 may require [premake v5](http://premake.bitbucket.org/download.html#v5)**
## Compiling
Just compile as normal. Libraries are compiled to gwen/lib/os/compiler/ and binaries are compiled to gwen/bin/