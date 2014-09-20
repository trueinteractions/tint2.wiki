# Overview

### Tint in a nutshell.
Tint uses javascript runtimes with an event loop integration system to allow javascript to run in-tandum (safely) with the applications main thread. This is done through the modules/Runtime folder.  In addition Tint does not (via the compiler) include bindings for OS integration.  It uses an FFI language bridge (OS X uses objective-c/c, while Windows uses c#/c) to access and marshall native objects back-and-forth from javascript to the OS. This allows for rapid development of modules and OS integration methods (along with native widgets).  Note that all javascript callbacks are ran on the main thread to ensure thread safety (even if they are called by a delegate in the OS on a separate thread).  This helps alleviate many issues of thread concurrency and safety in Javascript. With the exception of workers no javascript is ever executed outside of the main thread.


### Building Tint, GYP and it's Toolchain
Tint uses GYP as a build toolchain for its projects.  This allows one file to be modified and then subsequently project files for ninja, make, Visual Studio and Xcode to be built. Adding, removing or changing files should be done in tint.gyp, also build/common.gypi and build/config.gypi can be modified to globally change project settings.

To regenerate the project files use (OSX/Linux):

```bash
$ ./config.sh
```

To build Tint, use (OSX/Linux):

```bash
$ ./build.sh
```

To regenerate the project files use (Windows):

```bash
C:\Tint\ > config.bat
```

To build tint use (Windows):

```bash
C:\Tint\ > build.bat
```

### Platform Specific Files
GYP automatically filters files based on the platform by the suffix (not extension) of a file. So _mac.XXX files are only included on OS X builds.  You can use this to add platform specific files to the build process (regardless of their extension). Linux can use _lnx or _linux, Android _and or _android, iOS uses _ios, Windows uses _win and Mac uses _mac.


### Unit Testing & GUI Testing
Tint has a set of GUI-tools to create real mouse, scroll, touch and keyboard events.  You'll find these javascript functions in test/tools/utilities.js.  This allows us to test GUI functionality. Testing the GUI functionality is pivotal to Tint's success and has proved extremely useful.  All unit tests are automatically ran by our continuous integration system (travis-ci for Linux, iOS and OS X) and Appveyor for Windows. Any javascript file added to ./test/ is automatically treated as a unit test.  See existing tests for examples on how to use these. 

To run all unit tests, use:

```bash
$ ./test.sh
```

Or to run a specific unit test use:

```bash
$ cd test
$ ./run.sh <testname>.js
```

Note that all unit tests are performed on ALL platforms. Unit tests that are specific to a platform should NOT be placed here. 

### Runtime and Event Loops
Tint's runtime is mostly based on V8/Node, however work on iOS is done using bindings from V8/node/uv to JavaScriptCore to comply by Apple's submission guidelines. You'll find the runtimes in modules/Runtime/. These files are responsible for application event loop integration with javascript, managing callback's from javascript and integrating items which cannot be expressed through Tint's language bridges (such as non-thread safe operations). Integration of UV's event loop and the application event loop is done through pooling on a separate thread and posting tasks to the main application event loop.  See the runtime files for more information on how this works. 

### Standard and Specifications
Tint aims at being as standard as possible, recent published specs and standards are contained in the specifications folder and should be used when developing any API that already has a published standard or spec. Do not add to this folder any specifications that are not from a standard organization body or are not listed as working draft, editor's draft, ratified or final. 