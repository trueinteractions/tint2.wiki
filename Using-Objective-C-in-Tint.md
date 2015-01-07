# Getting Started with Node, Tint and Objective-C #
1. Download the current binaries for Tint from our github releases.
2. The runtime can be executed by the command prompt (e.g., ``` tint some.js ```). 
3. Import any existing system framework (e.g., appkit) or import your own framework.
4. Integrate or use any node library using npm. 

## Which OSX API is best with Tint?
Using Cocoa or CG API's are generally not allowed within the Apple Store. It's best stick to using the NS* or UI* objective-c classes and "Core" or "Foundation" sets. Use of apple script or other tools is discouraged but possible.

## OSX Objective-C Native Bridge
You can use Objective-C Classes, Frameworks (both built in and external) with Tint.  The language bridge exists at process.bridge.objc and is globally (always) available. The bridge supports:

* Any compiled external or built-in Objective-C Framework (to import)
* Objective-C Classes, static (+) or instance (-) methods (selectors)
* Functions (``NSMakeRect, NSLog, etc.``)
* Variadic Functions (e.g, ``NSLog(@"Foo %@", SomeObject);`` )
* Block Functions (e.g., ``^(type1 arg1, type2 arg2){ some anonymous function ... }``)
* Class Properties, Static Structures and Simply Types (e.g., char *, int, etc).
* Inheriting, overloading, overriding Classes and Methods (Selectors)
* Extending Classes (or creating new ones from NSObject)
* Delegates/Protocols


### Importing an OSX Objective-C Framework

```Javascript
process.bridge.objc.import('SomeFramework');
```

Once imported the classes, functions, structures and constants are imported onto the process.bridge.objc object. For example if you import Foundation, NSString now exists as a javascript class at process.bridge.objc.NSString. 

### Sending OSX Objective-C Messages
The following shows an example of how we create native windows using Tint in objective-c. The first step is to import the AppKit framework.  Next, we allocate a new NSWindow class, then initialize it with initWithContentFrame. After an object is established and returned from init we can then use it in a slightly modified objective-c syntax suitable for javascript that follows: object('selectorString', <argument>, 'nextSelectorArg', <argument>);  Note that strings in javascript are cast as const char * (NOT NSString).

```Javascript
var $ = process.bridge.objc; // done for ease of use.
$.import('AppKit');

var mywindow = $.NSWindow('alloc')('initWithContentFrame', $.NSMakeRect(0,0,500,500), 
               'styleMask', ($.NSTitledWindowMask | $.NSClosableWindowMask | $.NSMiniaturizableWindowMask | 
                             $.NSResizableWindowMask | $.NSTexturedBackgroundWindowMask)
               'backing', $.NSBackingStoreBuffered,
               'defer', $.NO);

mywindow('makeKeyAndOrderFront', mywindow);
mywindow('setTitle', $('This is my title.')); // note strings are const char * in Obj-C, wrapping
                                              // wrapping it in $() turns it into a NSString for us.
```

### Creating OSX Objective-C Classes

You can extend any objective-c class using the .extend('NewClassName').  This function is available on all obj-c classes. It returns back a "unsealed" class, unsealed classes can use addMethod, addClassMethod to add to it (or overwrite a method on its super class). Once you're ready to use the class use .register() on the unsealed class to finalize it.

The .addClassMethod([selector name], [signature type], function(self, selector, ...) {}); can be used to add class (+) methods. You can add instance methods (-) using the same execution signature but addMethod (rather than addClassMethod) method. Finally once you want the class to be sealed and registered with Objective-C use .register().

So to create a class in objective-c from javascript; 1) use $.SuperClass.extend('NameOfNewClass').  It will return an unsealed class.  2) Use the unsealed classes "addMethod" and "addClassMethod" functions to add functionality or overwrite methods on the super class. Finally, 3) once you're ready use "register" on the unsealed class to finalize it. 4) Start using it..

```Javascript
var $ = process.bridge.objc; // for convenience

var SomeNewClass = $.NSObject.extend('SomeNewClass'); // Extend NSObject to SomeNewClass, inherit its selectors.
    // Add a new +(void)someSelector:id method.
    SomeNewClass.addClassMethod('someSelector','v@:@', function(self, selector, someClassArg) {
        console.log('someSelector executed on the class!');
    });
    // Add a new -(id) init: method, it just returns itself.
    SomeNewClass.addMethod('init:','@@:', function(self, selector) { return self; });
    // Add a new -(void) someInstanceSelector method, no arguments.
    SomeNewClass.addMethod('someInstanceSelector','v@:', function(self, selector) {
        console.log('someInstanceSelector executed on the object!');
    });
    SomeNewClass.register(); // Seal it, the class can no longer be modified.

    // lets start using it! After we register, its now on the objc-bridge as $.SomeNewClass
    var obj = $.SomeNewClass('alloc')('init');
    obj('someInstanceSelector'); // prints out 'someInstanceSelector executed on the object!'
```

### OSX Objective-C Type Encodings

Objective-C has type encodings which are strings that describe a method or functions type. When using addMethod or addClassMethod (when creating your own class) you'll need to refer to the objective-c runtime reference to figure out how to express the signature of the method through the type encoding format:

https://developer.apple.com/library/mac/documentation/Cocoa/Conceptual/ObjCRuntimeGuide/Articles/ocrtTypeEncodings.html#//apple_ref/doc/uid/TP40008048-CH100-SW1

For example 'v@:@' says (returns void, executes an object/class on ':' selector, then takes in an id (@)).  All methods second and third values in the string should be '@:', directly after the return type. 

### OSX Objective-C/C Passing By Reference

Below is an example that loads up Apple's recent iPhone keynote using QuickTime classes in QTKit and decodes it into a QTMovie class (although Quicktime is now deprecated for AV Foundation)

```javascript
> require('Bridge');
{}
> process.bridge.objc.import('QTKit')
undefined
> process.bridge.objc.QTMovie
[Class: QTMovie]
> var errorRef = process.bridge.objc.alloc(process.bridge.objc.NSError).ref()
> var qtMovie = process.bridge.objc.QTMovie('movieWithURL', process.bridge.objc.NSURL('URLWithString',process.bridge.objc('http://p.events-delivery.apple.com.edgesuite.net/14pijnadfpvkjnfvpijhabdfvpijbadfv09/refs/14oijhbaefvohi9_hd_vod_ref.mov')), 'error', errorRef);
```

Any method from the QTMovie class is now accessible on the target video (but really AV foundation should be used as QTKit is now deprecated). 

_NOTE:_

1. errorRef is a double pointer "reference" to an NSError object, method(selectors) with NSError ** are asking for a pointer to a reference where it can place an error, if an error happens I can use errorRef to find out what happened (its an NSError object). Or it will equal null if no error occured. 

2. It seems weird I passed the string for the url of the apple movie into process.bridge.objc(), but remember NSObject and objective-c uses NSString not "char *" (which javascript uses) so process.bridge.objc() is short hand for allocating a NSString for me quickly so I don't have to create one manually from a ASCII value (or UTF8 Value). 

3. Remember to require('Bridge') or require('Application') (one or the other, or both, no harm will be done).

### OSX Objective-C Common Errors

A common error is:

```javascript
TypeError: error setting argument 2 - writePointer: Buffer instance expected as third argument
    at bridge.writePointer (ref.js:730:11)
    at bridge.set (ref.js:478:13)
    at bridge.alloc (ref.js:508:13)
    at ForeignFunction.proxy (_foreign_function.js:48:22)
    at unwrapper (core.js:300:31)
    at Class.module.exports.Class.msgSend (class.js:189:34)
    at Function.rtn [as NSURL] (core.js:374:47)
    at repl:1:79
    at REPLServer.self.eval (repl.js:110:21)
    at repl.js:249:20
```

It means the wrong type or selector was passed into one of the methods(selectors).  Double check the arguments passed in, ensure javascript strings were converted to NSString first (by passing them through process.bridge.objc('my string')).  Also make sure the class hasn't been inappropriately used (e.g., trying to use a static (+) method on a instance, or an instance method/selector (-) on a class object).