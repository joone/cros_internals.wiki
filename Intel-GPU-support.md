

## Tech Docs
* https://software.intel.com/en-us/articles/zero-copy-texture-uploads-in-chrome-os
* https://01.org/blogs/2016/sharing-cpu-and-gpu-buffers-linux
## Zero-copy Texture upload

## Video accelerations
### Bugs
* [NV12 overlay support on Intel](https://bugs.chromium.org/p/chromium/issues/detail?id=813250)
* [try and remove the use of the Video processing pipeline inside the va video decode accelerator](https://bugs.chromium.org/p/chromium/issues/detail?id=822346)
* [CrGpuMain spending a lot of time on VAVDA::OutputSurface](https://bugs.chromium.org/p/chromium/issues/detail?id=813250)
* [YUV video overlay support in Chrome OS IA](https://bugs.chromium.org/p/chromium/issues/detail?id=683347)

### CL
* [VaVDA: preparation for decode on client NativePixmaps](https://chromium-review.googlesource.com/c/chromium/src/+/1180295)
* [vaapi: decode on client NativePixmaps](https://chromium-review.googlesource.com/c/chromium/src/+/1021675) (reverted)
* [vaapi: decode on client NativePixmaps](https://chromium-review.googlesource.com/c/chromium/src/+/1181464)

## Desktop Support
* https://www.pcsuggest.com/chromium-hardware-accelerated-video-decoding-linux/

## Intel HD Graphics reference manual
* [Programmer's Reference Manual, Volume5: Memory Views](https://01.org/sites/default/files/documentation/intel-gfx-prm-osrc-kbl-vol05-memory_views.pdf) (For the 2016-2017 Intel Core™ Processors, Celeron™ Processors, and Pentium™ Processors based on the "Kaby Lake" Platform)

## VAAPI
* https://github.com/intel/media-driver

## Readings..
* [Notes on DRM Format Modifiers](https://varadgautam.wordpress.com/2017/01/10/notes-on-drm-format-modifiers/)
* [Texture tiling and swizzling](https://fgiesen.wordpress.com/2011/01/17/texture-tiling-and-swizzling/)
