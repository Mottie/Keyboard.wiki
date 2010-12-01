Wiki Pages: <a href="https://github.com/Mottie/Keyboard/wiki">Home</a> | <a href="https://github.com/Mottie/Keyboard/wiki/Setup">Setup</a> | <a href="https://github.com/Mottie/Keyboard/wiki/Options">Options</a> ( <a href="https://github.com/Mottie/Keyboard/wiki/Layout">Layout</a> , <a href="https://github.com/Mottie/Keyboard/wiki/Language">Language</a> , <a href="https://github.com/Mottie/Keyboard/wiki/Useability">Useability</a> )  <a href="https://github.com/Mottie/Keyboard/wiki/Methods">Methods</a> | <a href="https://github.com/Mottie/Keyboard/wiki/Theme">Theme</a> | <a href="https://github.com/Mottie/Keyboard/wiki/Log">Log</a>

Originally posted by Jeremy Satterfield in his [blog][1], [jQuery plugins][2] and on [Snipplr][3].

**Features** ([Demo][4])

* An on-screen virtual keyboard embedded within the browser window which will popup when a specified entry field is focused.
* The user can then type and preview their input before Accepting or Canceling.
* Add custom keyboard layouts easily.
* Add up to four standard key sets to each layout that use the shift and alt keys.
* Position the keyboard in any location around the element, or target another element on the page.
* Easily modify the key text to any language or symbol.
* Allow direct input or lock the preview window.
* Scroll through the other key sets using the mousewheel while hovering over a key to bypass the need to use alt, shift or meta keys.
* Easily type in characters with diacritics. Here are some default combination examples - it is possible to add more.

    * ' + vowel ( vowel with acute accent, e.g. ' + e = é )
    * \` + vowel ( vowel with grave accent, e.g., \` + e = è )
    * " + vowel ( vowel with diaeresis, e.g., " + e = ë )
    * ^ + vowel ( vowel with circumflex accent, e.g., ^ + e = ê )
    * ~ + certain letters ( letter with tilde, e.g. ~ + n = ñ, ~ + o = õ )
    * ' + c ( becomes ç )

* Enable, disable or add more diacritic functionality as desired.
* Use callbacks and event triggers that occur when the keyboard is open or closed and when the content has been accepted or canceled.
* ARIA support (may not be fully implemented)
* As a jQuery UI widget, this widget styling will automatically match the selected jQuery UI theme with the exception of the required CSS listed below.

  [1]: http://jsatt.blogspot.com/2010/01/on-screen-keyboard-widget-using-jquery.html
  [2]: http://plugins.jquery.com/project/virtual_keyboard
  [3]: http://snipplr.com/view/21577/virtual-keyboard-widget/
  [4]: http://mottie.github.com/Keyboard/
