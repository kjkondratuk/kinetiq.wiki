# Developing Plugins

Developing plugins is most easily done, in the project's current state, by [getting it
running](./Running.md) using either method and setting up a local build to publish the compiled module to the
location the volume is pointing at.  Since kinetiq facilitates hot-reload, as the module is
recompiled, it will automatically reconfigure the server.

## Debugging

The current implementation of the golang WASM compiler [does not support debugging](https://go.dev/wiki/WebAssembly#debugging).  
So, as the documentation suggests, you're relegated to using "good 'ol `println()`" (or stdout) as the case may be.