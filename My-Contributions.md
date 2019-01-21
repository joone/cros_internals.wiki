* All commits: https://chromium.googlesource.com/chromium/src.git/+log/master?author=joone

## CrOS support
* Separate display configurator from CrOS build
  * https://chromium-review.googlesource.com/969416
* Allow to run ozone_demo on a Linux/Intel desktop
  * https://chromium-review.googlesource.com/886836
## Linux Support
* [Issue 671601] Fix crash in libgtk2ui::SelectFileDialogImplGTK::SelectFileImpl
  * https://codereview.chromium.org/2554133003
* [Issue 408481,579408] Make File-Picker modal on Linux
  * https://codereview.chromium.org/1624793002
* [Issue 408481] System dialogs (e.g. 'Save As...') are not modal on Ubuntu
  * https://codereview.chromium.org/1624793002/
* [Issue 473228] Make *::ShowWithWindowState(minimized, maximized, fullscreen) consistent across platforms
  * https://codereview.chromium.org/1125383008
  * https://codereview.chromium.org/1138383008
  * https://codereview.chromium.org/1159703006
  * https://codereview.chromium.org/1130033003
## Wayland Support
* ozone/platform/wayland: Add support for wl_output_interface
  * https://codereview.chromium.org/2042503002
## Korean Hangul support
* Issue 50485 Korean Hangul typing issue  
  * https://codereview.chromium.org/13818036/
## Blink CSS
* [Issue 535803] Add support for 'shape' media query feature
  * https://codereview.chromium.org/2509953002
## Blink Editing
* [Issue 383677] Deprecate Blink specific "Apple*" CSS class names for editing
  * https://codereview.chromium.org/2685793002
  * https://codereview.chromium.org/2709243002
  * https://codereview.chromium.org/2718543003
* [Issue 679817] Split EditingStyle into several classes
  * https://codereview.chromium.org/2692553002
  * https://codereview.chromium.org/2687243002
  * https://codereview.chromium.org/2685783004
  * https://codereview.chromium.org/2649613002
* Remove editingStyleFromComputedStyle() from EditingStyle class
  * https://codereview.chromium.org/2684343007
* Use StringImpl::containOnlyWhiteSpace() in CompositeEditCommand
  * https://codereview.chromium.org/2673993002
* [Issue 687701] android: Fix crash in blink::LayoutText::localCaretRect()
  * https://codereview.chromium.org/2672743002
* [Issue 588060] Use the font height as caret height instead of the line height
  * https://codereview.chromium.org/2517383002
* [Issue 581004] Add absoluteSelectionBoundsOf() to GranularityStrategy class
  * https://codereview.chromium.org/2616103003
* [Issue 657631] Add a nbsp at the the end of the text when the next text has a leading space.
  * https://chromiumcodereview.appspot.com/2432083003
* [Issue 661375] Check if the next text node has a leading white space
  * https://codereview.chromium.org/2684973005
* [Issue 226941] Contenteditable issues related to backspace handling
  * https://codereview.chromium.org/2064473002
  * https://codereview.chromium.org/2117663002
* [Issue 318925] Copy and paste sometimes removes spaces between words
  * ttps://codereview.chromium.org/2193033004
  * https://codereview.chromium.org/2280513004
  * https://codereview.chromium.org/2320533002
  * https://codereview.chromium.org/2325553002
  * https://codereview.chromium.org/2336043006
* [Issue 310149] ContentEditable: &nbsp; is forced on SPACE between text nodes
  * https://codereview.chromium.org/2175163004
* [Issue 335955] Unwanted spans inserted in contentEditable elements
  * https://codereview.chromium.org/2072093002
* [issue 571420] chrome hangs on when creating bullet list in contenteditable
  * https://codereview.chromium.org/2250133004
* [Issue 634482] Formatting tags converted to spans with styles on cut/paste
  * https://codereview.chromium.org/2229703004
* [Issue 625802] Unnecessary quote appears after clicking on indent more option in compose box.
  * https://codereview.chromium.org/2175433002
* [Issue 582225] document.queryCommandState isn't working well with ```<sub>``` and ```<sup>``` [contenteditable, blink]
  * https://codereview.chromium.org/1986563002
* [Issue 584939] document.queryCommandState returns true for bold, italic, underline, and strikethrough after selecting image
  * https://codereview.chromium.org/1960553002
* [Issue 385374] queryCommandState can return true for both list types
  * https://codereview.chromium.org/2268843002
* [issue 232188] Caret color issue in content editable element
  * https://codereview.chromium.org/14098003/ 
* Refactoring: Extract restoreCollapsedTrailingSpace() and restoreCollapsedLeadingSpace() from TextIteratorAlgorithm::handleTextBox()
  * https://codereview.chromium.org/2381433002