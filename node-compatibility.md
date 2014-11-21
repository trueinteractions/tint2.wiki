Tint is fully compatible with node.

What does this mean?

* Binary compatibility - Node compiled projects work with Tint, without modification. C++ object, C functions, calling conventions and the C++/C API and exported symbols are the same as in Node.
* Command line compatibility - Node command line arguments are honored by Tint. Tint also reproduces the exact same command line output as node, unmodified or appended.
* Event loop order and contract - Tint executes event loop callbacks in the same order as Node.
* API compatibility - Any and all API's and their behavior is retained by Tint.
* Stability compatibility - Tint always aims to use the latest stable release of Node.

There is one exception to the compatibility that is known.

* Exiting - Tint requests an application runtime event loop, this is incompatible with node's exit-if-theres-nothing philosophy. The application event loop does not exit unless explicitly asked to.