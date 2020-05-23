#### Under all scenarios, patching of `framework-res.apk` still exists as a fallback.
However, this option is less user friendly and only viable if the system does not enforce the package signature of `framework-res.apk` or if it is signed with public keys that would allow anyone to re-sign a tampered system package.

| Situation                                                | Action                                                 |
|----------------------------------------------------------|--------------------------------------------------------|
| RRO support                                              | Pin package to appropriate signature                   |
| Package whitelisted / user build      | Place WebView Stub                       |
| Package whitelisted / userdebug build | Remove preinstalled package                            |
| Package not whitelisted                         | Give up or patch `framework-res.apk`, expect bootloops |

#### Terms used in this table
**"Action"** describes what needs to be done before a custom WebView package can be installed or updated as by the user. Accordingly, this implies upgrading a system app or installing the WebView package as a user app entirely.  
**"Package"** refers to a custom WebView package and its current or potential package name interchangeably.  
**"Stub"** refers to a minimal package that can be placed into the system partition to turn a custom WebView into a "preinstalled app" from androids point of view. It may also refer to a regular version of the custom WebView package as it delivers the same outcome in regards to preinstalling.  
**"Whitelist"** assumes the untampered WebView provider whitelist built into the system unless in has been patched or overlayed.

#### Additional notes
I think that prior to Android 7.0, no WebView package must be a system app, i.e that installation as a user app was supported regardless of build type so long as the package name was whitelisted.  
However, all i have to support this claim is that it applied to the Stock OxygenOS of my OnePlus X which was based on Android 5.1. Any links to relevant portions of the AOSP source code would be nice.