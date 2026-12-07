# Patched webview_go

This is `github.com/webview/webview_go` at
`v0.0.0-20240831120633-6173450d4dd6` (the latest upstream commit), wired in
through a `replace` in the top-level `go.mod`. The `examples/` directory,
`webview_test.go` and upstream's `.github/` CI config were left out; nothing
else differs except the patch below.

## The patch

`libs/webview/include/webview.h`, `get_webkit_library()`: probe the versioned
WebKitGTK SONAMEs (`libwebkit2gtk-4.1.so.0`, `libwebkit2gtk-4.0.so.37`) before
the unversioned names.

On Linux, `eval()` finds the already-loaded WebKitGTK with
`dlopen(name, RTLD_NOLOAD)`. Upstream only tried `libwebkit2gtk-4.1.so` and
`libwebkit2gtk-4.0.so`, which are symlinks shipped by the `-dev` packages.
glibc matches an already-loaded library by its SONAME or by a file it can find,
so on a system without the `-dev` package (stock Debian, Ubuntu, Mint, Fedora)
the probe failed and `eval()` did nothing. Every bound function's reply goes
back to JavaScript through `eval()`, so no `window.getInitialData()` or
`window.save*()` promise ever settled. The Settings window showed empty
dropdowns and saved nothing (eyed-labs/sussurro#25). Arch ships the symlink in
the main package, which is why development machines never saw it.

Upstream report: webview/webview_go#53. The core `webview/webview` library has
since replaced the `dlopen` lookup with a direct call, but `webview_go` has not
picked that up. Remove this directory and the `replace` once it does.
