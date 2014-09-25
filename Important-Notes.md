### WPF vs. WinForms vs. MFC

While its fine for users to deal with any (and all of) these frameworks combined, only WPF should be used within Tint applications as WinForms/MFC are not DPI aware and return in-accurate bounds, unscaled text, and non-conforming accessibility settings.  For example; the WorkArea calculations through WinForms and WFC (getclientworkarea) do not factor in high-DPI and produce twice the size of values as WPF which is DPI aware.


### Cocoa, QTKit

Use of Cocoa API's and QTKit are deprecated in most circumstances, stick to using the NS* objective-c classes and "Core" or "Foundation" sets. 