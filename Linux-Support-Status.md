* Add linux dependencies and build support to tools.sh (DONE)
* Add linux support for gyp (DONE)
* Add configuration params for linux to build steps (DONE)
* Add application GTK boot-event loop to node (DONE)
* node-gir needs upgrade to v0.12.0 (DONE)
* Build in bridge (modules/Bridge/Bridge_gtk.js) based on libraries/gir/gir.js to import objects (DONE).
* Memory tests for GIR/gobject introspection on GIR.
* Add build system (circle-ci?) (in progress)
* Add linux support to unit tests 
* Add gtk auto-layout support (see cassowary constraint solver) 
* Add windows, control, container javascript object
* Add webview, textinput, etc javascript classes
* Add linux documentation
* Full pass of existing unit tests 
* Add packaging support..... ?..

### Using native modules (GIR) in Tint ###
GObject Introspection is a library that retrieves or reflects other C/C++ classes back to Javascript thats built in to Tint (using node-gir). The module interface can be found after using require('Bridge') at ``process.bridge.gobj``

Currently theres only two methods search_path() and load(), load takes one argument, the name of the library to load (for example ``var libxml = process.bridge.gobj.load('libxml2');``) For more info on using native objects see: https://github.com/creationix/node-gir/tree/master/examples


### Opening a Window in GTK ###
```javascript
require('Bridge');
var gtk = process.bridge.gobj.load('Gtk', '3.0');
var win = new gtk.Window({type:gtk.WindowType.toplevel, title:'Hello World'});
win.show();
```