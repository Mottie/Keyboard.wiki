Wiki Pages: [[Home]] | [[FAQ]] | [[Setup]] | [[Options]] ( [[Layout]], [[Language]], [[Useability]], [[Actions]] ) | [[Methods]] | [[Theme]] | [[Log]]

# **Changelog**

###Version 1.7.6 (4/6/2011)

* Pressing the tab or enter key inside of an input will now be ignored. Previously it added a "\t" or "\r\n" respectively which sometimes appeared to be adding a space.
* Made keyactions into a public method to make it easier to modify. For example, to make the enter key inside an input to automattically submit the form, do something like this:
```javascript
$.keyboard.keyaction.enter = function(base){
  if (base.el.tagName === "input") {
    base.accept();      // accept the content
    $('form').submit(); // submit form on enter
  } else {
    base.insertText('\r\n'); // textarea
  }
};
```
* Updated the typing keyboard extension to work properly with the public keyactions
* The "change" event now provides the event object from the change. To use it, bind to the keyboard change event as follows:
```javascript
$('.ui-keyboard-input').bind('change', function(event, elemnt, keyEvent){
  var txt = event.type + ' event triggered on ' + $(elemnt).attr('name') +
    '; key code = ' + (keyEvent.which !== 1 ? keyEvent.which : keyEvent.text); 
  console.debug(txt);
});
```
 * When using the virtual keyboard, keyEvent.text contains the actual text (keyEvent.which == 1).
 * When typing on a real keyboard, keyEvent.text doesn't exist and keyEvent.which contains the key code.
 * Maybe there is a better method for this.

###Version 1.7.5 (4/2/2011)

* Keyboards in IE should no longer continue to expand with each opening of the keyboard - Fix for issue #6. 

###Version 1.7.4 (3/24/2011)

* Fixed issue #4, no more inifintie loop in IE. Thanks pgambling!

###Version 1.7.3 (3/20/2011)

* Fixed a bug introduced with the watermark/placeholder script that clears out existing values.

###Version 1.7.2 (3/2/2011)

* Fixed a problem with tabbing into an input. When the keyboard opened, the tab would be added (when the keyup event fired) into the keyboard preview area. It will still do it if you keep holding down the tab key because of the auto-repeat. Opera still doesn't add a tab to the area, but instead continues to cycle through the keyboard keys - already a known issue =(.
* Changed some more code around to make JSLint happy, it sure is grouchy around this time of month.

###Version 1.7.1 (3/1/2011)

* Password type inputs will now have virtual keyboards with no key hover effects. Hopefully this will increase password security.
* Some code rearrangment.

###Version 1.7 (2/25/2011)

* Added <code>autoAccept</code> option which, if true, will automatically accept the preview window content when clicking outside the keyboard popup. 
* Added <code>change</code> callback/event which fires when the input has been changed (key clicked or manually added to the keyboard window).
* Added input watermarks. Use HTML5 placeholder attribute, the script will emulate it if the browser doesn't support it.
* Changed accepting content in input boxes from pressing enter to shift-enter (now the same as the textareas). This was changed to allow selecting items in the autocomplete popup when using the extension.
* Rearranged code to allow limited chaining of functions and opening a virtual keyboard externally - the function is named <code>reveal</code>. See example below.
* Renamed "acceptClose" function to <code>accept</code>. This function will accept the content and close the keyboard.
* Renamed "kbHide" function to <code>close</code>. This function will close the keyboard and ignore the contents.
* Made some functions chainable to allow the following code:
```javascript
  // $('#example').getkeyboard() returns keyboard data object, same as $('#example').data('keyboard')
  var example = $('#example').getkeyboard();
  example
   .reveal()                   // opens the virtual keyboard (chainable)
   .insertText('Hello World'); // instantly enters "Hello World" into the input area 
  // do something else here
  // when done you can 
  example.accept();            // accepts the content & closes the keyboard
```

* Added an extension which will simulate typing on the keyboard for tutorials, etc. Please read the documentation for more details.
    * Setup:
```javascript
  // all keyboards
  $('.ui-keyboard-input')
   .keyboard(options)
   .typing();

  // or if targeting a specific keyboard
  $('#keyboard1')
   .keyboard(options)
   .typing();
```

    * Basic Usage:
```javascript
  // get keyboard object, open it, then start typing simulation
  $('#keyboard-input').getkeyboard()
   .reveal()
   .typeIn('Hello World', 700); // types in the text with a 700ms delay between letters. No callback included.

  // get keyboard object, open it, type in "This is a test" with 700ms delay between types, then the callback function will accept & close the keyboard.

  var kb = $('#keyboard-input').getkeyboard();
  kb
   .reveal()
   .typeIn('This is a test', 500, function(){ kb.accept(); }); // types in the text with a 500ms delay, then accepts the content when done.
```

* Added an extension which integrates the keyboard with jQuery UI's autocomplete widget. Please read the documentation for more details.

    * Setup:
```javascript
  // target a specific keyboard, or use $('.ui-keyboard-input') to target all
  $('#keyboard1')
   .keyboard(options)     // keyboard plugin
   .autocomplete(options) // jQuery UI autocomplete
   .addAutoComplete();    // keyboard autocomplete extension, there are no options
```

###Version 1.6.2 (2/18/2011)

* Prevent keyboard below the accept key from opening (stopped the event propogation) - fixed issue #2.

###Version 1.6.1 (2/13/2011)

* Setting <code>restrictInput</code> to true now prevents showing invalid keys in the input/textarea while typing.
* Added <code>preventPaste</code>. When true, it prevents pasting content into the input/textarea by either (ctrl-v) or the right-click menu.
* Fixed issue #1 to prevent potential problems with prototype.

###Version 1.6 (2/11/2011)

* Numerous problems were introduced with the release of jQuery 1.5 and jQuery UI 1.8.9, so the core code no longer uses the jQuery UI widget factory, but still needs jQuery UI. There were no changes to the way this plugin is called or modified with options.
* Cleaned up code and made some parts more readable.
* Fixed IE keyboard going across the screen. Removed 100% width from the <code>.ui-keyboard-preview</code> css as the width is now set in the code.
* Fixed IE placing cursor at beginning of content when opened a second time.
* Fixed IE memory overflow error using custom events. Somehow related to jQuery 1.5.
* Fixed IE problem with clicking in another input block which did close the previous virtual keyboard, but did not initialize the keyboard in the input/keyboard that was clicked inside. Added an overlay under the keyboard, in IE only, to resolve this problem.
* Replaced custom caret code and added the Caret plugin (by C.F.,Wong) into the core. This resolved caret positioning problems in IE, except in textareas with lots of carriage returns.
* Pressing "Enter" inside of an input or pressing "Shift-Enter" inside of a textarea will now accept the content. Added label to the Accept button to indicate this shortcut is now available.
* Pressing "Tab" inside of the keyboard input/textarea will now add a tab instead of navigating to the first key in the keyboard.
* Known problems section added to readme.

### Version 1.5.6 (1/29/2011)

* Added <code>restrictInput</code> option which when true will only allow keys that exist in the virtual keyboard to be typed/pasted into the window.

### Version 1.5.5 (1/16/2011)

* Removed jquery-ui class "ui-helper-hidden-accessible" as the recent change now prevents the popup from showing.

### Version 1.5.4 (12/5/2010)

* Copied code from the jQuery Caret plugin to allow inserting text at the caret inside the preview window. It may not be perfect, but it appears to work in the latest versions of Firefox, Chrome, IE and Opera.
* Added a `maxLength` option to limit the amount of text. It is set to `false` by default which disables the limit.
* Added a way to name keys, these names are added to the key's title attribute. If a tooltip plugin is used on the page, just target '.ui-keyboard-button' and get the tooltip from the title.
    * Keys defined in the `display` option follow this format "Key Name:Key's Label". The "Key Name" is what is actually shown on the virtual keyboard, while "Key's Label" is added to the key's title attribute. The "Key's Label" can include spaces.
```javascript
  display: {
    'accept' : 'Accept:Accept the Content',
    'meta1'  : '\u2666:Alternate character set',  // Diamond
    'meta2'  : '\u2665:Some other character set', // Heart
  }
```
    * The key names defined in the `customLayout` cannot include spaces, the script will assume you want a new key. So only in the `customLayout` follow this format "key:Key_Label" - replace all spaces with an underscore. Here is an example (view demo.js for another example - Meta):
```javascript
  customLayout: {
    'default' : [
      '! @:this_is_an_at_symbol # $ % ^ & *:this_is_an_asterisk ( ) - + {bksp}'
    ]
  }
```
    * View demo.js source for more examples.
* Added `dec` to the `display` options for the decimal key (only allows one decimal). It wasn't previously added because the decimal key was just a period; now it can have a label! YAY!
* Added a+e and o+e ligatures to the combination keys.
* Replaced Hebrew characters from the Meta Sets Demo - it added characters from right-to-left and mixing them with left-to-right characters would just confuse people too much (as it did to me o.O)
* Changed Custom: Junk demo to include vowels and accent keys to allow visualization of inputing combo keys.

### Version 1.5.3  (12/1/2010)

* Added optional modifier keys (meta) to add additional key sets. There is no limit on the number of meta keys you can add. Look for meta key in the customLayout section for more details.
* Changed keyset class names to include '-keyset' in them.
* Completely changed the layout format
    * When adding a custom layout, each keyset is named with all of it rows. This will make it easier to add meta key sets without defining shift and alt key sets as would be necessary in the original formatting. See the customLayout section for more details.
    * Each keyset now contains the keyboard rows instead of each row containing each keyset. See the example HTML in the Theme section above.
* Added another method to position the keyboard since the `position` property `of` works well if you target a single target. This new method requires the target to be added to the element data - in a variable named `keyboardPosition`. See the positioning section above for more details.

### Version 1.5.2 (11/30/2010)

* Keyboard build now occurs after the target element gets focus to speed up startup.

### Version 1.5.1 (11/29/2010)

* Added 'ui-keyboard-input' class to the target element.
* Added `wheelMessage` to allow changing the language - this message is added to the hovered key's title attribute to so the user knows they can use the mousewheel to see the other key sets for that same key.
* Added event triggers - `accepted`, `canceled`, `hidden` and `visible`. Open the (Firefox) firebug console to see the callback messages on the demo page.
* Added `position` property `of`. By default (when it is `null`) it is set to the input element, but you can change it so the keyboard attaches to another object.
* Modified the code to work with hidden inputs - but not `type="hidden"` inputs! See the last example on the demo page.
* Added destroy method.

### Version 1.5 (11/28/2010)

* Changed class of preview window from 'ui-state-active' to 'ui-widget-content' because it looks bad in some themes.
* Added 'ui-widget-content' class to the element (input or textarea).
* Added International keyboard Layout (AltGr key) and expanded the keysets up to four.
* Added more special/"action" keys:
    * Previous text only keys now have a companion symbol only key. The abbreviated names contain only a symbol so as to fit the layout style as desired.
    * Added alt key to allow accessing two additional key sets.
    * Changed name of {neg} to {sign}. This key changes the sign of the input.
    * Added tab key
* Fixed positioning utility problem I added in the last version - show the popup before positioning (duh).
* Added `position` option to allow positioning the keyboard anywhere around the input/textarea.
* Added `display` option to support multiple languages or change key symbols.
* Added `actionClass` option to allow changing the style of the accept and cancel keys.
* Added `lockInput` option to lock or unlock the ability to access the preview window.
* Added `keyBinding` option to change the keyboard key behaviour.
* Added `useCombos` to enable the dead key emulation which allows entering diacritic key combinations.
* Using the escape key now closes the keyboard.
* Added mousewheel support to allow scrolling through the other keysets while hovering over a key.
* Added ARIA support (may not be complete).

### Version 1.4.2 (11/26/2010)

* Made a copy of the code and documentation hosted at [snipplr][3] on github.
* Slightly modified the code to correct JSLint nags. All except functions in a loop and adding conditions inside for in loop - will be fixed in next version.
* Had to fix the keyboard positioning so it would work in IE properly
    * Using jQuery UI position utility was causing a bug where opening the keyboard popup more than once would move the popup down and left
    * See a demo of the problem here: http://jsfiddle.net/Mottie/EMXGF/.
* Will add you Jeremy when you get a github account :)

### Version 1.4.1 (11/18/2010)

* Attach keyboard to the body tag for instances where a parent element is position relative
* Add focus method to refocus the input preview so that a cursor is visible

### Version 1.4

* Update positioning to jQuery UI 1.8 position method
* Other tweaks for cleaning code

### Version 1.3 (1/17/2010)

* Hide keyboard when clicking outside of keyboard
* Tweek positioning to fit better on screen if page scrolled or resized

### Version 1.2 (1/15/2010)

* Align keyboard with element it is called from
* Append keyboard DOM to elements parent instead of body

### Version 1.1 (10/30/2009)

* Change Preview window to clone the selected element to match the proper formatting of the element (i.e. not showing characters in password fields)
* Add Return key to insert new lines into textareas
* Change style of Accept and Cancel buttons to "ui-state-highlight" to standout
* Add ability for designer to create a custom keyboard layout

### Version 1.0 (10/21/2009)

* Initial build by Jeremy Satterfield.