# How to compile

These step assume using Windows system.

1. Go to [ThirdParty](https://github.com/mhtvsSFrpHdE/prefetch/blob/master/qpp/ThirdParty) folder and look at things like `*.version.txt`,  
install these correspond version library to somewhere compiler can know.
1. Go to [prefetch](https://github.com/mhtvsSFrpHdE/prefetch/tree/master/qpp/prefetch) folder and check `README.md`,  
install correspond version Qt to somewhere compiler can know.
1. If you want to run "collect minimal release of compiled binary" script, install correspond version python,  
otherwize python is not necessary to install.
1. Build system depends on [vscode](https://github.com/mhtvsSFrpHdE/prefetch/tree/master/qpp/prefetch/.vscode),  
download and put these vscode config to your workspace folder.
1. Rename [c_cpp_propertiesExample.json](https://github.com/mhtvsSFrpHdE/prefetch/blob/master/qpp/prefetch/.vscode/c_cpp_propertiesExample.json) to `c_cpp_properties.json` and modify path information inside.
1. Rename [launchExample.json](https://github.com/mhtvsSFrpHdE/prefetch/blob/master/qpp/prefetch/.vscode/launchExample.json) to `launch.json` and modify path information inside.
1. Open vscode, use build command (usually is Ctrl+Alt+B), select one of option you prefer.  
`Qt build all release` require python to success ("collect minimal release of compiled binary"),   
or the last step will fail, but it is safe to ignore.

Find compiled binary in one of these folders:
- `prefetch\qpp\build-prefetch-Desktop_x86_windows_mingw4_8_2_32bit-Debug`
- `prefetch\qpp\build-prefetch-Desktop_x86_windows_mingw4_8_2_32bit-Release`
- ...
- `prefetch\qpp\Pack` ("minimal release of compiled binary")

# Compile option

These option can either modify compile DEFINES or the file itself directly.  
Disable a feature equal to delete related code, so they won't even appear in compiled EXE file,  
instead of do if-else statement at runtime.

If you modified after build, you may need to delete exist build completely and rebuild.  
Or the build system may not be able to detect changes.

https://github.com/mhtvsSFrpHdE/prefetch/raw/master/qpp/prefetch/Source/Define/define.h