## Information
* [Design Doc](https://docs.google.com/document/d/1uxbDh4uONFQOiGuiumlJBLGgO4KDWB8ZEkp7Rd47fw4/edit#heading=h.guvbepjyp0oj)
* [meta bug](https://bugs.chromium.org/p/chromium/issues/detail?id=591099)
* [Next Generation Engine (BlinkOn 7)](https://docs.google.com/presentation/d/14zWNOAzqP5IDnlCK72HyXrDT2DbjaYKMGk9sqyJzrPw/edit?usp=sharing)
* [Announce](https://groups.google.com/a/chromium.org/forum/#!topic/layout-dev/A-9v6MyCTRY)

## Bugs
* [Support context-preserving shaping for LayoutNG](https://bugs.chromium.org/p/chromium/issues/detail?id=666758)

## Testing
``` 
out/Release/chrome -enable-blink-features=LayoutNG
```

## Call stacks
```
#7 0x7f364c107448 blink::NGBlockLayoutAlgorithm::FinishCurrentChildLayout()
#8 0x7f364c1066ef blink::NGBlockLayoutAlgorithm::Layout()
#9 0x7f364c10b568 blink::NGBlockNode::Layout()
#10 0x7f364c106666 blink::NGBlockLayoutAlgorithm::Layout()
#11 0x7f364c10b568 blink::NGBlockNode::Layout()
#12 0x7f364c106666 blink::NGBlockLayoutAlgorithm::Layout()
#13 0x7f364c10b568 blink::NGBlockNode::Layout()
#14 0x7f364c106666 blink::NGBlockLayoutAlgorithm::Layout()
#15 0x7f364c10b568 blink::NGBlockNode::Layout()
#16 0x7f364c102875 blink::LayoutNGBlockFlow::layoutBlock()
#17 0x7f364bf95ce1 blink::LayoutBlock::layout()
#18 0x7f364bfa5f58 blink::LayoutBlockFlow::positionAndLayoutOnceIfNeeded()
#19 0x7f364bfa6347 blink::LayoutBlockFlow::layoutBlockChild()
#20 0x7f364bfa4f6e blink::LayoutBlockFlow::layoutBlockChildren()
#21 0x7f364bfa2fe9 blink::LayoutBlockFlow::layoutChildren()
#22 0x7f364bfa2ae0 blink::LayoutBlockFlow::layoutBlock()
#23 0x7f364bf95ce1 blink::LayoutBlock::layout()
#24 0x7f364c09d5f6 blink::LayoutView::layoutContent()
#25 0x7f364c09dd3a blink::LayoutView::layout()
#26 0x7f364bc606fb blink::FrameView::performLayout()
#27 0x7f364bc5d349 blink::FrameView::layout()
#28 0x7f364bc6cb05 blink::FrameView::updateStyleAndLayoutIfNeededRecursiveInternal()
#29 0x7f364bc6a20b blink::FrameView::updateStyleAndLayoutIfNeededRecursive()
#30 0x7f364bc69099 blink::FrameView::updateLifecyclePhasesInternal()
#31 0x7f364bc68ea1 blink::FrameView::updateAllLifecyclePhases()
#32 0x7f364c1d6aaa blink::PageAnimator::updateAllLifecyclePhases()
#33 0x7f36538c6108 blink::WebViewImpl::updateAllLifecyclePhases()
#34 0x7f3656244a9d cc::ProxyMain::BeginMainFrame()
```
