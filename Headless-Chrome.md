# Headless Chrome 
* [Headless Chrome (Chromium document)](https://chromium.googlesource.com/chromium/src/+/lkgr/headless/README.md)
* [Headless Chrome Arachiecture](https://docs.google.com/document/d/11zIkKkLBocofGgoTeeyibB2TZ_k7nR78v7kNelCatUE/edit?usp=sharing)
* [Rendering Control for Headless Chrome](https://groups.google.com/a/chromium.org/forum/#!topic/headless-dev/S5CoLs46AiE)
* [Getting Started with Headless Chrome](https://developers.google.com/web/updates/2017/04/headless-chrome#further_resources)
# Headless shell
## Build
```
$ ninja -C out/Release headless_shell
```
## WebGL support
* [Issue 617551: Support WebGL in headless](https://bugs.chromium.org/p/chromium/issues/detail?id=617551)
* [Issue 765284: Support GPU hardware in headless mode](https://bugs.chromium.org/p/chromium/issues/detail?id=765284)

# etc
## [Puppeteer](https://pptr.dev/)
 Puppeteer is a Node library which provides a high-level API to control Chrome or Chromium over the DevTools Protocol. Puppeteer runs headless by default, but can be configured to run full (non-headless) Chrome or Chromium.

Most things that you can do manually in the browser can be done using Puppeteer! Here are a few examples to get you started:
* Generate screenshots and PDFs of pages.
* Crawl a SPA and generate pre-rendered content (i.e. "SSR").
* Automate form submission, UI testing, keyboard input, etc.
* Create an up-to-date, automated testing environment. Run your tests directly in the latest version of Chrome using the latest JavaScript and browser features.
* Capture a timeline trace of your site to help diagnose performance issues.
* Test Chrome Extensions.
