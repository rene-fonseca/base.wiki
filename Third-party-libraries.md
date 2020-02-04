Third-party dependencies MUST be registered via ```MODULE_REGISTER``` in ```<base/Module.h>``` to allow automatic runtime detection of such dependencies.

```MODULE_REGISTER``` will put the module into a linked list for runtime traveral so you can easily see which modules are used. There is no significant overhead/side-effects when using ```MODULE_REGISTER```.

It is recommended that modules are included by dynamic linking (ie. as shared libraries) so these can be patched independently from BASE for fast response to security issues.

The currently registered modules are available here:
https://dev.azure.com/renefonseca/base/_search?action=contents&text=ext%3Acpp%20(MODULE_REGISTER_EXPLICIT%20OR%20MODULE_REGISTER)&type=code&pageSize=25&filters=ProjectFilters%7Bbase%7D&result=DefaultCollection%2Fbase%2Fbase%2FGBmaster%2F
