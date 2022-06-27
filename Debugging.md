## print logs
Show frame rate counter and GPU memory usage
```
--show-fps-counter --vmodule="head*=1" --enable-logging=stderr
```
Show log information
``
--enable-logging=stderr --v=2
``

## How to filter logs using --vmodule
```
--vmodule=*/ui/display/manager/*=1,*/ui/ozone/platform/drm/*=2
--vmodule=*/ui/display/manager/*=1,*/ui/ozone/platform/drm/*=2
```

## Using StackTrace class
* https://chromium.googlesource.com/chromiumos/docs/+/HEAD/stack_traces.md

