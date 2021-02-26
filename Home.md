Originally posted by Jeremy Satterfield in his [blog](http://jsatt.blogspot.com/2010/01/on-screen-keyboard-widget-using-jquery.html), [jQuery plugins](http://plugins.jquery.com/project/virtual_keyboard) and on [Snipplr](http://snipplr.com/view/21577/virtual-keyboard-widget/).

## Contents

* [Features](#features-demo)
* [Keyboard Layout References](#keyboard-layout-references)
* [Main Demos](#main-demos)
* [Playgrounds](#playgrounds)
* [More Demos](#more-demos)
  * [Themes](#themes)
  * [Layout](#layout)
  * [Custom Keys](#custom-keys)
  * [Manipulating text](#manipulating-text)
  * [How-to](#how-to)
  * [Use with editors](#use-with-editors)
  * [Implemented](#implemented)
* [Known Problems](#known-problems)
* [Licensing](#licensing)

## **Features** ([Demo](http://mottie.github.com/Keyboard/))

* An on-screen virtual keyboard embedded within the browser window which will popup when a specified entry field is focused.
* The user can then type and preview their input before Accepting or Canceling.
* Attach a keyboard to inputs, textareas or **contenteditable** elements (added in v1.27.0).
* Add custom keyboard layouts easily.
* Add up to four standard key sets to each layout that use the shift and alt keys (default, shift, alt and alt-shift).
* Add any number of optional modifier keys (meta keys) to add more key sets.
* Each meta key set also includes the shift, alt and alt-shift keysets - New in version 1.8.9.
* Position the keyboard in any location around the element, or target another element on the page.
* Easily modify the key text to any language or symbol.
* Allow direct input or lock the preview window.
* Set a maximum length to the inputted content.
* Scroll through the other key sets using the mouse wheel while hovering over a key to bypass the need to use alt, shift or meta keys.
* Easily type in characters with diacritics. Here are some default combination examples - it is possible to add more.

    * ' + vowel ( vowel with acute accent, e.g. ' + e = é )
    * \` + vowel ( vowel with grave accent, e.g., \` + e = è )
    * " + vowel ( vowel with diaresis, e.g., " + e = ë )
    * ^ + vowel ( vowel with circumflex accent, e.g., ^ + e = ê )
    * ~ + certain letters ( letter with tilde, e.g. ~ + n = ñ, ~ + o = õ )

* Enable, disable or add more diacritic functionality as desired.
* Use callbacks and event triggers that occur when the keyboard is open or closed and when the content has been accepted or canceled.
* ARIA support (may not be fully implemented).
* As jQuery UI is an *optional* dependency, this plugin's styling will automatically match the selected jQuery UI theme with the exception of the required CSS listed below.
* Built in watermarking. Emulates HTML5 placeholder if the browser doesn't support it.
* Typing extension allows you to simulate typing into the keyboard for demo purposes or to assist user input.
* Autocomplete extension will integrate this keyboard plugin with jQuery UI's autocomplete widget.
* Multiple region specific keyboard layouts included in a separate directory. This is a work in progress and slowly growing.

## **Keyboard Layout References**

* http://ascii-table.com/keyboards.php
* https://docs.microsoft.com/en-us/globalization/windows-keyboard-layouts
* http://www.greywyvern.com/code/javascript/keyboard
* https://en.wikipedia.org/wiki/Keyboard_layout & various keyboard specific layouts (e.g. [Romanian keyboard layout](http://en.wikipedia.org/wiki/Romanian_keyboard_layout))
* http://gate2home.com/
* http://www.google.com/webelements/virtualkeyboard/ (which sadly no longer exists)
* Users, like you :smile_cat:

## **Main Demos**

* [Main demo](https://mottie.github.io/Keyboard/index.html) - Includes demos of almost all of the keyboard features.
* [Basic demo](https://mottie.github.io/Keyboard/docs/basic.html) - Use this as a starter for any project.
* [Mobile extension](https://mottie.github.io/Keyboard/docs/mobile.html) - A demo using jQuery mobile and it's themes.
* [Mobile extension numeric demo](https://mottie.github.io/Keyboard/docs/jquery-mobile-1.4.html) - A demo using jQuery mobile and it's themes.
* [Layouts](https://mottie.github.io/Keyboard/docs/layouts.html) - Different language layouts (slowly adding more).
* [Scramble](https://mottie.github.io/Keyboard/docs/scramble.html) - Scramble keyboard layout (by row or all alphanumeric characters).
* [Navigate extension](https://mottie.github.io/Keyboard/docs/navigate.html) - A demo of the navigation extension; press F1 to toggle modes.
* [Calculator](https://mottie.github.io/Keyboard/docs/calculator.html) - My feeble attempt at making a scientific calculator.

## Playgrounds

* [Basic Keyboard Playground](https://jsfiddle.net/Mottie/egb3a1sk/)
* [Alt-keys Popup](https://jsfiddle.net/Mottie/k7741r7n/).
* [Autocomplete](https://jsfiddle.net/Mottie/n6xeoLyp/) ([custom autocomplete widget](https://jsfiddle.net/Mottie/pf79f43c/)).
* [Caret](https://jsfiddle.net/Mottie/24n8wsak/) (includes extra css for password preview).
* [Extender](https://jsfiddle.net/Mottie/eu7u0bad/) & [Extender with multiple layouts](https://jsfiddle.net/Mottie/gn3qcxLn/); see [#505](https://github.com/Mottie/Keyboard/issues/505) &amp; [#510](https://github.com/Mottie/Keyboard/issues/510).
* [Navigation](https://jsfiddle.net/Mottie/c6ftvy7r/).
* [Preview Keysets](https://jsfiddle.net/Mottie/c2nmeop2/).
* [Scramble](https://jsfiddle.net/Mottie/65apbufj/).
* [Typing](https://jsfiddle.net/Mottie/4180axxn/).
* Sorry, no Mobile extension demo because it doesn't like jsFiddle.

## **More Demos**

**NOTE** 

If the demo you open doesn't appear to work, change the jQuery version from "Edge" to something like v1.9.1 - only because JSFiddle doesn't show an option to load jQuery UI until you choose that version - but the keyboard itself should work for all jQuery versions; it's jQuery UI - the keyboard uses the [position utility](https://jqueryui.com/position/) if you set the option - that doesn't work with jQuery 3.4.1+.

### Themes
* Basic [Light](https://jsfiddle.net/Mottie/jsh0377k/) using [keyboard-basic.css](https://github.com/Mottie/Keyboard/blob/master/css/keyboard-basic.css).
* Basic [Dark](https://jsfiddle.net/Mottie/6dmqhLvh/) using [keyboard-dark.css](https://github.com/Mottie/Keyboard/blob/master/css/keyboard-dark.css).
* [Bootstrap theme](https://jsfiddle.net/Mottie/gfgkb4o1/). This demo shows how you can use Bootstrap class names to style your keyboard.
* [Bootstrap dark theme](https://jsfiddle.net/Mottie/emLfqchq/). This demo uses Bootswatch Dark theme.

### Layout
* [Keyboard at bottom of page](https://jsfiddle.net/Mottie/qnoga7vj/) (jQuery UI position utility not loaded).
* [Donation Form Demo](https://jsfiddle.net/Mottie/k22Lybw3/) - This demo adds a "next" and "prev" button to allow switching between inputs in a form.
* [Change "Next" button text to "Submit" on last input](http://jsfiddle.net/Mottie/egb3a1sk/2371/). See [issue #524](https://github.com/Mottie/Keyboard/issues/524).
* [Different sized key](https://jsfiddle.net/Mottie/uw7hmL6q/) - position the key absolutely/relatively inside the keyset, it is possible to add different shaped keys as well, but you'll have to use a background image, and add a hover state.
* [Enter serial number in sequence](https://jsfiddle.net/Mottie/zLtr6L02/). See [issue #172](https://github.com/Mottie/Keyboard/issues/172).
* [Enter phone number in sequence](https://jsfiddle.net/Mottie/bwpc31nj/) (set up for U.S. phone numbers).
* [Make keyboard draggable](https://jsfiddle.net/Mottie/ec41uhgc/) - add a bar across the top of the keyboard and use that as a handle to make the keyboard draggable.
* [Swap layout based on external link](https://jsfiddle.net/Mottie/j7r3L7e9/). See [issue #333](https://github.com/Mottie/Keyboard/issues/333).
* [Swap layout based on custom action keys](http://jsfiddle.net/Mottie/856ar8u3/). See issues [#532](https://github.com/Mottie/Keyboard/issues/532) &amp [#547](https://github.com/Mottie/Keyboard/issues/547).
* [Multiple keyboards with different styles](https://jsfiddle.net/Mottie/kjrbvawu/). See [issue #378](https://github.com/Mottie/Keyboard/issues/378).

### Custom keys
* [Custom Action Key](https://jsfiddle.net/Mottie/hd2Lrom6/) - Add double exclamation points (`!!`) to the action key name only in the layout to make the key stand out.

### Manipulating text
* [Select Text](https://jsfiddle.net/Mottie/q1e5osps/) - Select all text when keyboard opens.
* [Capitalizing](https://jsfiddle.net/Mottie/1vfa6gbk/) - Captialize first letter and letters immediately after a '. ' (period + space). See [issue #428](https://github.com/Mottie/Keyboard/issues/428).
* [Wrap selected text](https://jsfiddle.net/Mottie/3z5byru6/) - this demo shows you how to wrap selected input. As if wrapping text with a `<strong>` tag.
* [Numpad with fractional value keys](https://jsfiddle.net/Mottie/z163aaub/) ([limited use version](https://jsfiddle.net/Mottie/smhgmsm8/)) - Include a toggle button to add or subtract fractional values from the current (see [issue #237](https://github.com/Mottie/Keyboard/issues/237)).
* [Numpad limits to two decimal places](https://jsfiddle.net/Mottie/e1c8nqe2/) - Allow the user to enter any numbers, but limit to two decimal places - see [issue #243](https://github.com/Mottie/Keyboard/issues/243).
* [Numpad limits integer and fractional parts](https://jsfiddle.net/Mottie/kgd3d9uc/) - Set max integer and max decimal parts separately. See [issue #608](https://github.com/Mottie/Keyboard/issues/608).
* [Include units](https://jsfiddle.net/Mottie/66x8zogz/) - This demo automatically adds &amp; removes any units in the input (e.g. "100 km"). See [issue #270](https://github.com/Mottie/Keyboard/issues/270).
* [Numpad with auto-inserted commas](http://jsfiddle.net/egb3a1sk/1616/). See [issue #467](https://github.com/Mottie/Keyboard/issues/467).
* [Remap keys using `beforeInsert`](https://jsfiddle.net/Mottie/xkk95vf6/). See [issue #470](https://github.com/Mottie/Keyboard/issues/470).
* [Delete previous word](https://jsfiddle.net/Mottie/ohcqf41a/). See [issue #756](https://github.com/Mottie/Keyboard/issues/756).

### How-to
* Use FontAwesome icons as [custom css](https://jsfiddle.net/Mottie/1shxou56/) or [html](https://jsfiddle.net/Mottie/6w13bvuq/) (action keys only). See [issue #701](https://github.com/Mottie/Keyboard/issues/701).
* [Multiple inputs](https://jsfiddle.net/Mottie/9t1nrrbh/) - Stacking keyboards to make it appear there is one keyboard.
* [Auto close after input](https://jsfiddle.net/Mottie/ytxk89sL/) - Only one state can be entered.
* [Restricted input](https://jsfiddle.net/Mottie/4vwndj18/) - A demo with long words, restricted input and no pasting allowed.
* [Add class to input when keyboard opens](https://jsfiddle.net/Mottie/sLh7x1Lb/) - Ohh pretty red input!
* [Using enterNavigation](https://jsfiddle.net/Mottie/4djve3fv/) - Use tab or enter to shift to the next input/textarea.
* [Add clicky noise](https://jsfiddle.net/Mottie/w9zqog0h/) - This only adds a click sound while clicking or touching the virtual keyboard keys. See [issue #135](https://github.com/Mottie/Keyboard/issues/135).
* [Using a keyboard within a dialog](https://jsfiddle.net/Mottie/nf6so7r0/) - Using jQuery UI Dialog. See [issue #335](https://github.com/Mottie/Keyboard/issues/335).
* [Disable Accept & Bksp keys when preview is empty](https://jsfiddle.net/Mottie/u0g4u5c8/).
* [Use with select2](https://jsfiddle.net/Mottie/mp4t3qdk/). See [Stackoverflow](http://stackoverflow.com/q/29298356/145346).
* [Use with chosen](https://jsfiddle.net/Mottie/c2hpx9vt/). See [issue #737](https://github.com/Mottie/Keyboard/issues/737).
* [Zoom in initially](https://jsfiddle.net/Mottie/azn1o859/) for caret placement; using [AnythingZoomer](https://github.com/CSS-Tricks/AnythingZoomer).
* [Toggle stickyShift](https://jsfiddle.net/Mottie/omrzjmsp/) with a long click on the shift key.
* [Use with Bootstrap Typeahead](https://jsfiddle.net/Mottie/j8hc5yLm/) autocomplete script.
* [Use inside Bootstrap modal](https://jsfiddle.net/Mottie/jLu8ysh0/). See [issue #462](https://github.com/Mottie/Keyboard/issues/462).
* [Enable keyboard after it becomes visible](https://jsfiddle.net/Mottie/sL8cgrx6/). See [issue #426](https://github.com/Mottie/Keyboard/issues/426).
* [Double click meta keys to activate](http://jsfiddle.net/Mottie/egb3a1sk/1687/). See [issue #474](https://github.com/Mottie/Keyboard/issues/474).
* [Use with Handsontable](https://jsfiddle.net/Mottie/stqxoox2/). See [issue #523](https://github.com/Mottie/Keyboard/issues/523).
* [Open calculator in a popup window](https://jsfiddle.net/Mottie/ct2qkzj0/).
* [Dynamically resize keys based on the viewport](https://jsfiddle.net/Mottie/dge9hbpg/). See [issue #538](https://github.com/Mottie/Keyboard/issues/538).
* [Close keyboard after a certain amount of time due to user inactivity](http://jsfiddle.net/Mottie/d3q97mss/). See [issue #612](https://github.com/Mottie/Keyboard/issues/612).
* [Type on hover](http://jsfiddle.net/Mottie/n4fg7km8/). See [issue #589](https://github.com/Mottie/Keyboard/issues/589).
* [Add text or trigger action on mouseover](http://jsfiddle.net/Mottie/0wft9tpv/). See [issue #626](https://github.com/Mottie/Keyboard/issues/626).
* [Edit table cell content using dynamically added input](http://jsfiddle.net/Mottie/kg5b7rdd/). See [issue #638](https://github.com/Mottie/Keyboard/issues/638).
* iFrames (The iframe *must* be on the same domain as the parent!):
  * [Attach keyboard to child iframe input](https://jsfiddle.net/Mottie/2efyqt3u/). See [issue #230](https://github.com/Mottie/Keyboard/issues/230).
  * [Show keyboard in parent of iframe](http://jsfiddle.net/Mottie/zndkuotd/). See [issue #622](https://github.com/Mottie/Keyboard/issues/662).
* [Use with Twitter typeahead](https://jsfiddle.net/Mottie/pvb02Lwr/). See [issue #720](https://github.com/Mottie/Keyboard/issues/720).
* [Use with DataTable's search](https://jsfiddle.net/Mottie/fLv6ywz2/). See [issue #300](https://github.com/Mottie/Keyboard/issues/300).
* [Replace multiple words dynamically](https://jsfiddle.net/Mottie/avjg0L6z/). See [issue #769](https://github.com/Mottie/Keyboard/issues/769).
* [Use select to change layout dynamically](http://jsfiddle.net/Mottie/u0g9a6sz/). See [issue #778](https://github.com/Mottie/Keyboard/issues/778).
* [Keyboard pattern unlock](https://jsfiddle.net/Mottie/4mz0taqf/). See [issue #782](https://github.com/Mottie/Keyboard/issues/782).
* [Add a blurred backdrop](https://jsfiddle.net/Mottie/acng12je/). Note [`backdrop-filter`](https://developer.mozilla.org/en-US/docs/Web/CSS/backdrop-filter) is not supported by all browsers by default. See [issue #802](https://github.com/Mottie/Keyboard/issues/802).

### Use with editors
* [Use with Codemirror](http://jsfiddle.net/Mottie/vyuuas1o/). May not be fully implemented! See issues [#306](https://github.com/Mottie/Keyboard/issues/306#issuecomment-133707121) and [#551](https://github.com/Mottie/Keyboard/issues/551); thanks [jsbain](https://github.com/jsbain) and [@Tophgirl](https://github.com/Tophgirl)!
* [Use with Ace editor](https://jsfiddle.net/Mottie/7kpae2xv/). See [issue #306](https://github.com/Mottie/Keyboard/issues/306#issuecomment-158651377); thanks [@knod](https://github.com/knod)!
* [Use with summernote](https://jsfiddle.net/Mottie/56fuh17s/). See [issue #712](https://github.com/Mottie/Keyboard/issues/712).

### Implemented
* [Touch key auto-repeat](https://jsfiddle.net/Mottie/Em8sG/1253/) - Simulate keydown repeating character with touchstart/mousedown. This is now built into version 1.9+.
* [Move caret with virtual arrow keys](https://jsfiddle.net/MK947/1351/) - Action keys added in version 1.17.10.
* [Lock/unlock physical keyboard input](https://jsfiddle.net/Mottie/93e9zn5e/). See [issue #144](https://github.com/Mottie/Keyboard/issues/144).
* [Reset keyset](https://jsfiddle.net/Mottie/4gL8z40n/) - Make sure the default keyset is showing when the keyboard opens - implemented, see `resetDefault` option.

## **Known Problems**

* All browsers: Only inputs of type "text", "search", "url", "telephone" and "password" <strong>support caret positioning</strong> ([ref](https://html.spec.whatwg.org/#do-not-apply)). Using this keyboard with any other input type will break  the caret left/right, backspace and delete keys (see [issue #241](https://github.com/Mottie/Keyboard/issues/241) for details).
* Caps Lock: There is no reliable <em>cross-browser</em> way to detect the state of the caps lock key. Although the plugin can detect the differences in the characters while actively typing, the shift key on the virtual keyboard may not reliably display this state.
* Autocomplete: When using the autocomplete extension and the suggestion window is open, pressing the up or down arrow keys too fast will reset the list.
* IE: In a textarea with multiple (more than three) carriage returns, repositioning the caret near the end of the content will add the following clicked keys at the end.
* Opera: When pressing the tab key while inside a textarea, all browsers but Opera add the tab to the virtual keyboard input.

## **Licensing**

* Keyboard code & extensions: [MIT License](http://www.opensource.org/licenses/mit-license.php).
* Caret code by C. F., Wong (Cloudgen): [MIT License](http://www.opensource.org/licenses/mit-license.php).
* Layout files: Most are under [WTFPL](http://sam.zoy.org/wtfpl/), unless the file itself specifies otherwise.
