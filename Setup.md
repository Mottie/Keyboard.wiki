Sections:
<a href="#pagehead">Page Head</a> |
<a href="#css">CSS</a> |
<a href="#html">HTML</a> |
<a href="#script">Script</a> |
<a href="#extensions">Extensions</a>

Extensions:
<a href="#altkeyspopup">AltKeysPopup</a> |
<a href="#autocomplete">Autocomplete</a> |
<a href="#caret">Caret</a> |
<a href="#extender">Extender</a> |
<a href="#previewkeyset">Preview Keyset</a> |
<a href="#mobile">Mobile</a> |
<a href="#navigation">Navigation</a> |
<a href="#scramble">Scramble</a> |
<a href="#typing">Typing</a>

<a name="pagehead"></a>
## **Page Head**

```html
<!-- jQuery -->
<script src="http://ajax.googleapis.com/ajax/libs/jquery/3.1.0/jquery.min.js"></script>

<!-- jQuery UI theme or Bootstrap (optional, if you create a custom theme) -->
<link href="http://ajax.googleapis.com/ajax/libs/jqueryui/1.12.0/themes/ui-lightness/jquery-ui.css" rel="stylesheet">
<link href="css/bootstrap.min.css" rel="stylesheet">

<!-- jQuery UI position utility (optional, if you position the keyboard yourself) -->
<script src="http://ajax.googleapis.com/ajax/libs/jqueryui/1.12.0/jquery-ui.min.js"></script>

<!-- keyboard widget css & script -->
<link href="css/keyboard.css" rel="stylesheet">
<script src="js/jquery.keyboard.js"></script>

<!-- css for the preview keyset extension -->
<link href="css/keyboard-previewkeyset.css" rel="stylesheet">

<!-- keyboard optional extensions - include ALL (includes mousewheel) -->
<script src="js/jquery.keyboard.extension-all.js"></script>
<!-- or include individual extensions, as desired -->
<!--
<script src="js/jquery.mousewheel.js"></script>
<script src="js/jquery.keyboard.extension-altkeypopup.js"></script>
<script src="js/jquery.keyboard.extension-autocomplete.js"></script>
<script src="js/jquery.keyboard.extension-caret.js"></script>
<script src="js/jquery.keyboard.extension-extender.js"></script>
<script src="js/jquery.keyboard.extension-mobile.js"></script>
<script src="js/jquery.keyboard.extension-navigation.js"></script>
<script src="js/jquery.keyboard.extension-previewkeyset.js"></script>
<script src="js/jquery.keyboard.extension-scramble.js"></script>
<script src="js/jquery.keyboard.extension-typing.js"></script>
-->
```

<a name="css"></a>
## **CSS**

Snippet from the keyboard.css file

```css
/* keyboard - jQuery UI Widget */
.ui-keyboard { padding: .3em; position: absolute; left: 0; top: 0; z-index: 16000; }
.ui-keyboard-has-focus { z-index: 16001; }
.ui-keyboard div { font-size: 1.1em; }
.ui-keyboard-button { height: 2em; min-width: 2em; margin: .1em; cursor: pointer; overflow: hidden; line-height: 2em; -moz-user-focus: ignore; }
.ui-keyboard-button span { padding: 0; margin: 0; white-space:nowrap; display: inline-block; }
.ui-keyboard-button-endrow { clear: left; }
.ui-keyboard-space { width: 15em; }
.ui-keyboard-space span, .ui-keyboard-empty span { font: 0/0 a; text-shadow: none; color: transparent; } /* see http://nicolasgallagher.com/another-css-image-replacement-technique/ */
.ui-keyboard-preview-wrapper { text-align: center; }
.ui-keyboard-preview { text-align: left; margin: 0 0 3px 0; display: inline; width: 99%;} /* width is calculated in IE, since 99% = 99% full browser width =( */
.ui-keyboard-keyset { text-align: center; white-space: nowrap; }
.ui-keyboard-input { text-align: left; }
.ui-keyboard-input-current { -moz-box-shadow: 1px 1px 10px #00f; -webkit-box-shadow: 1px 1px 10px #00f; box-shadow: 1px 1px 10px #00f; }
.ui-keyboard-placeholder { color: #888; }
.ui-keyboard-nokeyboard { color: #888; border-color: #888; } /* disabled or readonly inputs, or use input[disabled='disabled'] { color: #f00; } */
.ui-keyboard-spacer { display: inline-block; width: 1px; height: 0; cursor: default; }
.ui-keyboard-input.light, .ui-keyboard-preview.light { color: #222; background: #ddd; }
.ui-keyboard-input.dark, .ui-keyboard-preview.dark { color: #ddd; background: #222; }

/* combo key styling - toggles diacritics on/off */
.ui-keyboard-button.ui-keyboard-combo.ui-state-default { border-color: #ffaf0f; }

/* (in)valid inputs */
button.ui-keyboard-accept.ui-keyboard-valid-input { border-color: #0c0; background: #080; color: #fff; }
button.ui-keyboard-accept.ui-keyboard-valid-input:hover { background: #0a0; }
button.ui-keyboard-accept.ui-keyboard-invalid-input { border-color: #c00; background: #800; color: #fff; opacity: 0.5; filter: alpha(opacity=50); }
button.ui-keyboard-accept.ui-keyboard-invalid-input:hover { background: #a00; }

/*** Caret extension definition ***/
/* margin-top => is added to the caret height (top & bottom) */
.ui-keyboard-caret { background: #c00; width: 1px; margin-top: 3px; }

/* jQuery Mobile specific definitions
 * Toggle button image definitions
 * Extender button image
 * Media queries can be found in the keyboard.css file,
 * but are not included here
 */
```

<a name="html"></a>
## **HTML**

```html
<!-- placeholder attribute adds a watermark to the input/textarea; if the
  browser doesn't support HTML5, the plugin will take care of it
  automatically -->
<textarea id="keyboard" placeholder="Enter Text..."></textarea>
```

When adding a chained set of inputs (e.g. telephone number), add a "keyboard-init-focus" class on the input that will get the initial focus.

```html
<input type="text" class="keyboard-init-focus" />
<input type="text" />
<input type="text" />
```

Then set the [`initialFocus` option](Usability#initialfocus) to `false`.

<a name="script"></a>
## **Script**

Showing defaults

```js
$('#keyboard').keyboard({

  // set this to ISO 639-1 language code to override language set by the layout
  // http://en.wikipedia.org/wiki/List_of_ISO_639-1_codes
  // language defaults to "en" if not found
  language     : null,  // string or array
  rtl          : false, // language direction right-to-left

  // *** choose layout ***
  layout       : 'qwerty',
  customLayout : { 'normal': ['{cancel}'] },

  position : {
    // optional - null (attach to input/textarea) or a jQuery object
    // (attach elsewhere)
    of : null,
    my : 'center top',
    at : 'center top',
    // used when "usePreview" is false
    // (centers keyboard at bottom of the input/textarea)
    at2: 'center bottom'
  },

  // allow jQuery position utility to reposition the keyboard on window resize
  reposition : true,

  // preview added above keyboard if true, original input/textarea used if false
  usePreview : true,

  // if true, the keyboard will always be visible
  alwaysOpen : false,

  // give the preview initial focus when the keyboard becomes visible
  initialFocus : true,
  // Avoid focusing the input the keyboard is attached to
  noFocus : false,

  // if true, keyboard will remain open even if the input loses focus.
  stayOpen : false,

  // Prevents the keyboard from closing when the user clicks or
  // presses outside the keyboard. The `autoAccept` option must
  // also be set to true when this option is true or changes are lost
  userClosed : false,

  // if true, keyboard will not close if you press escape.
  ignoreEsc : false,

  // if true, keyboard will only closed on click event instead of mousedown or
  // touchstart. The user can scroll the page without closing the keyboard.
  closeByClickEvent : false,

  // *** change keyboard language & look ***
  display : {
    // \u2714 = check mark - same action as accept
    'a'      : '\u2714:Accept (Shift-Enter)',
    'accept' : 'Accept:Accept (Shift-Enter)',
    'alt'    : 'AltGr:Alternate Graphemes',
    // \u232b = outlined left arrow with x inside
    'b'      : '\u232b:Backspace',
    'bksp'   : 'Bksp:Backspace',
    // \u2716 = big X, close - same action as cancel
    'c'      : '\u2716:Cancel (Esc)',
    'cancel' : 'Cancel:Cancel (Esc)',
    // clear num pad
    'clear'  : 'C:Clear',
    'combo'  : '\u00f6:Toggle Combo Keys',
    // decimal point for num pad (optional);
    // change '.' to ',' for European format
    'dec'    : '.:Decimal',
    // down, then left arrow - enter symbol
    'e'      : '\u21b5:Enter',
    'empty'  : '\u00a0', // &nbsp;
    'enter'  : 'Enter:Enter',
    // \u2190 = left arrow (move caret)
    'left'   : '\u2190',
    // caps lock
    'lock'   : '\u21ea Lock:Caps Lock',
    'next'   : 'Next',
    'prev'   : 'Prev',
    // \u2192 = right arrow (move caret)
    'right'  : '\u2192',
    // \u21e7 = thick hollow up arrow
    's'      : '\u21e7:Shift',
    'shift'  : 'Shift:Shift',
    // \u00b1 = +/- sign for num pad
    'sign'   : '\u00b1:Change Sign',
    'space'  : '&nbsp;:Space',

    // \u21e5 = right arrow to bar; used since this virtual
    // keyboard works with one directional tabs
    't'      : '\u21e5:Tab',
    // \u21b9 is the true tab symbol (left & right arrows)
    'tab'    : '\u21e5 Tab:Tab',
    // replaced by an image
    'toggle' : ' ',

    // added to titles of keys
    // accept key status when acceptValid:true
    'valid': 'valid',
    'invalid': 'invalid',
    // combo key states
    'active': 'active',
    'disabled': 'disabled'
  },

  // Message added to the key title while hovering, if the mousewheel plugin exists
  wheelMessage : 'Use mousewheel to see other keys',

  css : {
    // input & preview
    input          : 'ui-widget-content ui-corner-all',
    // keyboard container
    container      : 'ui-widget-content ui-widget ui-corner-all ui-helper-clearfix',
    // keyboard container extra class (same as container, but separate)
    popup: '',
    // default state
    buttonDefault  : 'ui-state-default ui-corner-all',
    // hovered button
    buttonHover    : 'ui-state-hover',
    // Action keys (e.g. Accept, Cancel, Tab, etc); replaces "actionClass"
    buttonAction   : 'ui-state-active',
    // used when disabling the decimal button {dec}
    buttonDisabled : 'ui-state-disabled',
    // empty button class name {empty}
    buttonEmpty    : 'ui-keyboard-empty'
  },

  // *** Useability ***
  // Auto-accept content when clicking outside the keyboard (popup will close)
  autoAccept : false,
  // Auto-accept content even if the user presses escape
  // (only works if `autoAccept` is `true`)
  autoAcceptOnEsc : false,

  // Prevents direct input in the preview window when true
  lockInput : false,

  // Prevent keys not in the displayed keyboard from being typed in
  restrictInput : false,
  // Additional allowed characters while restrictInput is true
  restrictInclude : '', // e.g. 'a b foo \ud83d\ude38'

  // Check input against validate function, if valid the accept button
  // is clickable; if invalid, the accept button is disabled.
  acceptValid : true,
  // Auto-accept when input is valid; requires `acceptValid`
  // set `true` & validate callback
  autoAcceptOnValid : false,

  // if acceptValid is true & the validate function returns a false, this option
  // will cancel a keyboard close only after the accept button is pressed
  cancelClose : true,

  // Use tab to navigate between input fields
  tabNavigation : false,

  // press enter (shift-enter in textarea) to go to the next input field
  enterNavigation : true,
  // mod key options: 'ctrlKey', 'shiftKey', 'altKey', 'metaKey' (MAC only)
  // alt-enter to go to previous; shift-alt-enter to accept & go to previous
  enterMod : 'altKey',

  // if true, the next button will stop on the last keyboard input/textarea;
  // prev button stops at first
  // if false, the next button will wrap to target the first input/textarea;
  // prev will go to the last
  stopAtEnd : true,

  // Set this to append the keyboard immediately after the input/textarea it
  // is attached to. This option works best when the input container doesn't
  // have a set width and when the "tabNavigation" option is true
  appendLocally : false,

  // Append the keyboard to a desired element. This can be a jQuery selector
  // string or object
  appendTo : 'body',

  // If false, the shift key will remain active until the next key is (mouse)
  // clicked on; if true it will stay active until pressed again
  stickyShift : true,

  // caret placed at the end of any text when keyboard becomes visible
  caretToEnd : false,

  // Prevent pasting content into the area
  preventPaste : false,

  // caret stays this many pixels from the edge of the input
  // while scrolling left/right; use "c" or "center" to center
  // the caret while scrolling
  scrollAdjustment : 10,

  // Set the max number of characters allowed in the input, setting it to
  // false disables this option
  maxLength : false,

  // allow inserting characters @ caret when maxLength is set
  maxInsert : true,

  // Mouse repeat delay - when clicking/touching a virtual keyboard key, after
  // this delay the key will start repeating
  repeatDelay : 500,

  // Mouse repeat rate - after the repeatDelay, this is the rate (characters
  // per second) at which the key is repeated. Added to simulate holding down
  // a real keyboard key and having it repeat. I haven't calculated the upper
  // limit of this rate, but it is limited to how fast the javascript can
  // process the keys. And for me, in Firefox, it's around 20.
  repeatRate : 20,

  // resets the keyboard to the default keyset when visible
  resetDefault : false,

  // Event (namespaced) on the input to reveal the keyboard. To disable it,
  // just set it to an empty string ''.
  openOn : 'focus',

  // When the character is added to the input
  keyBinding : 'mousedown',

  // enable/disable mousewheel functionality
  // enabling still depends on the mousewheel plugin
  useWheel : true,

  // combos (emulate dead keys)
  // http://en.wikipedia.org/wiki/Keyboard_layout#US-International
  // if user inputs `a the script converts it to à, ^o becomes ô, etc.
  useCombos : true,

  // *** Methods ***
  // Callbacks - add code inside any of these callback functions as desired
  initialized   : function(e, keyboard, el) {},
  beforeVisible : function(e, keyboard, el) {},
  visible       : function(e, keyboard, el) {},
  beforeInsert  : function(e, keyboard, el, textToAdd) { return textToAdd; },
  change        : function(e, keyboard, el) {},
  beforeClose   : function(e, keyboard, el, accepted) {},
  accepted      : function(e, keyboard, el) {},
  canceled      : function(e, keyboard, el) {},
  restricted    : function(e, keyboard, el) {},
  hidden        : function(e, keyboard, el) {},

  // called instead of base.switchInput
  switchInput : function(keyboard, goToNext, isAccepted) {},

  // used if you want to create a custom layout or modify the built-in keyboard
  create : function(keyboard) { return keyboard.buildKeyboard(); },

  // build key callback (individual keys)
  buildKey : function( keyboard, data ) {
    /*
    data = {
      // READ ONLY
      // true if key is an action key
      isAction : [boolean],
      // key class name suffix ( prefix = 'ui-keyboard-' ); may include
      // decimal ascii value of character
      name     : [string],
      // text inserted (non-action keys)
      value    : [string],
      // title attribute of key
      title    : [string],
      // keyaction name
      action   : [string],
      // HTML of the key; it includes a <span> wrapping the text
      html     : [string],
      // jQuery selector of key which is already appended to keyboard
      // use to modify key HTML
      $key     : [object]
    }
    */
    return data;
  },

  // this callback is called just before the "beforeClose" to check the value
  // if the value is valid, return true and the keyboard will continue as it
  // should (close if not always open, etc)
  // if the value is not value, return false and the clear the keyboard value
  // ( like this "keyboard.$preview.val('');" ), if desired
  // The validate function is called after each input, the "isClosing" value
  // will be false; when the accept button is clicked, "isClosing" is true
  validate : function(keyboard, value, isClosing) {
    return true;
  }

});
```

<a name="extensions"></a>
# **Extensions**

Make sure you include the appropriate extension script in the head (see the <a href="#pagehead">page head</a> section above)

<a name="altkeyspopup"></a>
## **AltKeysPopup**

Adds alternative keys to display in a popup window after pressing and holding down a specified keyboard key. For example, pressing and holding down the "a" key would show these default alternatives: `å æ ā ă ą à á â ã ä`

This CSS has been included in the keyboard.css file to style the keyboard overlay & popup button container.

```css
/*** Alt-Keys Popup extension (included in the keyboard.css file) ***/
/* clickable overlay on top of keyboard to hide the popup */
.ui-keyboard-overlay {
  position: absolute;
  top: 0;
  left: 0;
  bottom: 0;
  right: 0;
  background: rgba(0, 0, 0, 0.5);
}
/* the actual popup styling, class names from the css.container option
 are also added */
.ui-keyboard-popup {
  display: inline-block;
  /* default buttons are 2em wide + .1em margin on either side (set in
   .ui-keyboard-button definition); so use multiples of 2.2em for a
   max-width if you don't want any extra white space on the sides,
   e.g. 5 buttons * 2.2em = 11em, 6 buttons * 2.2em = 13.2em, etc
  */
  max-width: 22em; /* 10 buttons */
}
```

Javascript

```js
// add some extra popups
$.extend( $.keyboard.altKeys, {
  // additional "fancy" exclamation points!
  '!' : '\u00a1 \u2762 \u2763',
  // action keys the "!!" makes the button get the "ui-state-active"
  // (set by the css.buttonActive option)
  'enter' : '{!!clear} {!!a} {!!c}',
  // smileys
  '\u263a' : '\u2639 \u263b'
});

$('#keyboard')
  .keyboard(options)
  .addAltKeyPopup({
    // time to hold down a button in milliseconds to trigger a popup
    holdTime : 500,
    // events triggered when popup is visible & hidden
    popupVisible  : 'popup-visible',
    popupHidden   : 'popup-hidden',
    // optional reposition popup callback function
    popupPosition : function(keyboard, data) {
      console.log(data);
      /*
      {
        $kb         : Keyboard element (jQuery object),
        $key        : Clicked key element (jQuery object),
        $popup      : Popup container (jQuery object),
        kbHeight    : Keyboard element outer height,
        kbWidth     : Keyboard element outer width,
        popupHeight : Popup container height,
        popupWidth  : Popup container width,
        popupLeft   : Popup container left position,
        popupTop    : Popup container top position
      }
      example (shift popup left 100px):
      data.$popup.css('left', data.popupLeft - 100);
      */
    }
  })
  // optional: use popup visible event to do something to the overlay,
  // popup container or buttons
  .on('popup-visible', function( keyboard ) {
    // access the overlay from keyboard.altKeyPopup_$overlay
    // or keys container from keyboard.altKeyPopup_$overlay.find('.ui-keyboard-popup')
    // or keys from keyboard.altKeyPopup_$overlay.find('.ui-keyboard-button')
    var keyboard = $(this).data('keyboard');
    // reposition the popup - setting top to zero & left to zero will
    // overlap the preview input, if usePreview is true
    keyboard.altKeyPopup_$overlay.find('.ui-keyboard-popup').css({
      top: 0,
      left: 0
    });
  })
  // popup close
  .on('popup-hidden', function( keyboard ) {
    // event fired when altkeypopup closes - added in v1.25.11
  });
```

<a name="autocomplete"></a>
## **Autocomplete**

Integrate with jQuery UI Autocomplete

```js
// target a specific keyboard, or use $('.ui-keyboard-input') to target all
$('#keyboard')
  // keyboard plugin - see the full list of options above.
  .keyboard(options1)
  // jQuery UI autocomplete
  // go to http://jqueryui.com/autocomplete/ for a complete
  // list of options
  .autocomplete(options2)
  // keyboard autocomplete extension
  .addAutocomplete({
    // set position of autocomplete popup
    position: {
      of: null,
      my: 'right top',
      at: 'left top',
      collision: 'flip'
    },
    // custom autocomplete widget settings
    data: '',
    events: ''
  });
```

If you create a custom autocomplete widget, like [this example from the jQuery UI docs](https://jqueryui.com/autocomplete/#categories),
You'll need to also set the custom data and event names (added v1.26.3).
These *usually* match the custom widget name - see [this demo](https://jsfiddle.net/Mottie/pf79f43c/).

```js
$(function() {
  $.widget("custom.catcomplete", $.ui.autocomplete, {
    _create: function() {
      this._super();
      this.widget().menu("option", "items", "> :not(.ui-autocomplete-category)");
    },
    _renderMenu: function(ul, items) {
      var that = this,
        currentCategory = "";
      $.each(items, function(index, item) {
        var li;
        if (item.category != currentCategory) {
          ul.append("<li class='ui-autocomplete-category'>" + item.category + "</li>");
          currentCategory = item.category;
        }
        li = that._renderItemData(ul, item);
        if (item.category) {
          li.attr("aria-label", item.category + " : " + item.label);
        }
      });
    }
  });
  var data = [
    { label: "anders", category: "" },
    { label: "andreas", category: "" },
    { label: "antal", category: "" },
    { label: "annhhx10", category: "Products" },
    { label: "annk K12", category: "Products" },
    { label: "annttop C13", category: "Products" },
    { label: "anders andersson", category: "People" },
    { label: "andreas andersson", category: "People" },
    { label: "andreas johnson", category: "People" }
  ];

  $('#keyboard')
    .keyboard()
    .catcomplete({
      delay: 0,
      source: data
    })
    .addAutocomplete({
      // custom autocomplete has unique data
      // To find the name, enter $('#keyboard').data()
      // in the console and look for a matching widget
      // data name.
      data: 'catcomplete',
      events: 'catcomplete',
      // add autocomplete window positioning
      // options here (using position utility)
      position: {
        of: null,
        my: 'right top',
        at: 'left top',
        collision: 'flip'
      }
    })
    // activate the typing extension
    .addTyping({
      showTyping: true,
      delay: 250
    });
});
```


<a name="caret"></a>
## **Caret**

Add a caret, which can be styled, to the input or textarea

```js
// QWERTY Text Area
// ********************
$('#qwerty')
	.keyboard(options)
	.addCaret({
		// extra class name added to the caret
		// "ui-keyboard-caret" class is always added
		caretClass : 'blinking-cursor',
		// *** for future use ***
		// data-attribute containing the character(s) next to the caret
		charAttr   : 'data-character',
		// # character(s) next to the caret (can be negative for RTL)
		charIndex  : 1,

		// *** caret adjustments ***
		// adjust horizontal position (pixels)
		offsetX    : 0,
		// adjust vertical position (pixels); also adjust margin-top in css
		offsetY    : 0,
		// adjust caret height (pixels)
		adjustHt   : 0
	});
```

CSS

```css
/*** Caret extension definition; included in keyboard.css ***/
/* margin-top => is added to the caret height (top & bottom) */
.ui-keyboard-caret { background: #c00; width: 1px; margin-top: 3px; }

/* Additional css to make the caret blinky; NOT included in the
 keyboard.css file */
.blinking-cursor {
  -webkit-animation: 1s blink step-end infinite;
  -moz-animation:    1s blink step-end infinite;
  -ms-animation:     1s blink step-end infinite;
  -o-animation:      1s blink step-end infinite;
  animation:         1s blink step-end infinite;
}
@keyframes "blink"         { from, to { opacity: 100%; } 50% { opacity: 0; } }
@-moz-keyframes blink      { from, to { opacity: 100%; } 50% { opacity: 0; } }
@-webkit-keyframes "blink" { from, to { opacity: 100%; } 50% { opacity: 0; } }
@-ms-keyframes "blink"     { from, to { opacity: 100%; } 50% { opacity: 0; } }
@-o-keyframes "blink"      { from, to { opacity: 100%; } 50% { opacity: 0; } }
```

<a name="extender"></a>
## **Extender**

Extender allows adding an extra togglable keyset (numpad by default).

* This extension includes a `'numpad'` layout.

    ```js
    'numpad' : {
      'normal' : [
        '{clear} / * -',
        '7 8 9 +',
        '4 5 6 %',
        '1 2 3 =',
        '0 {dec} {left} {right}'
      ]
    }
    ```

* Include the `{extender}` button in your layout to allow the user to toggle the extender layout.

    ```js
    $('#keyboard').keyboard({
      layout: 'custom',
      customLayout : {
        'normal': [
          '` 1 2 3 4 5 6 7 8 9 0 - = {bksp}',
          '{tab} q w e r t y u i o p [ ] \\',
          'a s d f g h j k l ; \' {enter}',
          '{shift} z x c v b n m , . / {shift}',
          '{accept} {space} {cancel} {extender}'
        ],
        'shift': [
          '~ ! @ # $ % ^ & * ( ) _ + {bksp}',
          '{tab} Q W E R T Y U I O P { } |',
          'A S D F G H J K L : " {enter}',
          '{shift} Z X C V B N M < > ? {shift}',
          '{accept} {space} {cancel} {extender}'
        ]
      }
    }).addExtender({
      layout     : 'numpad',
      showing    : false,
      reposition : true
    });
    ```

* Set the `layout` option to use any layout, but **only the normal keyset will be added**.
* The `showing` option sets the current (or initial) view of the extender layout.
  * Use `$('#keyboard').data('keyboard').extender_toggle()` to toggle the current view.
  * Or, `$('#keyboard').data('keyboard').extender_toggle(set)` where `set` is either `true` or `false` to set the view.
* Set `reposition` to `true` to automatically reposition the keyboard. This option only works:
  * after the extender layout view has toggled.
  * if the main plugin `repostiion` option is `true`, `appendTo` is set to `'body'` (default), and jQuery UI position utility has been included.
* Extra css has been included in the keyboard.css file.
  * If using a lighter color layout, you can uncomment out the `fill: #111` background image for a darker icon.
  * To change the color of the icon, modify the fill & stroke colors of the `keyboard.svg` in the `css/images` folder in your text editor, then encode it using [this site](https://www.base64encode.org/).

<a name="previewkeyset"></a>
## **Preview Keyset**

Preview keyset adds data-attributes from selected keysets to every selected keyset.

Include css from the included stylesheet (add to page head):

```html
<link href="../css/keyboard-previewkeyset.css" rel="stylesheet">
```

Javascript

```js
$('#keyboard')
  .keyboard({
    layout: 'international'
  })
  .previewKeyset({
    sets : [ 'normal', 'shift', 'alt', 'alt-shift' ]
  });
```

For the above example, the "a" key would have the following additional data-attributes included:

```html
<button class="ui-keyboard-button ui-keyboard-97" data-normal="a" data-shift="A" data-alt="á" data-alt-shift="Ä">
  <span class="ui-keyboard-text">a</span>
</button>
```

The preview is added using pure css via a content attribute setting. So all styling is controlled by the css.

Note: The data-attribute for the keyset is *only* added if the keyset is included in the extension `sets` option.

```css
/* show mini-shift keyset with normal keyset */
.ui-keyboard-keyset-normal .ui-keyboard-button::after {
  content: attr(data-shift);
  font-size: 0.6em;
  color: #999;
  position: absolute;
  top: -1em;
  left: 2px;
  z-index: 200;
}
```

<a name="mobile"></a>
## **Mobile**

Switch keyboard theme to match jQuery Mobile theme styles

```js
// target a specific keyboard, or use $('.ui-keyboard-input') to target all
$('#keyboard')
  .keyboard({
    keyBinding : 'mousedown touchstart',
    alwaysOpen : true
  })
  // For a better idea of what the theme letters represent, try out the mobile
  // demo, or go directly to the jQuery Mobile theming overview page:
  // http://demos.jquerymobile.com/1.4.5/theme-classic/
  .addMobile({
    // keyboard wrapper theme
    container   : { theme:'b', cssClass:'ui-body' },
    // keyboard duplicate input
    input       : { theme:'b', cssClass:'' },
    // theme added to all regular buttons
    buttonMarkup: { theme:'b', cssClass:'ui-btn', shadow:'true', corners:'true' },
    // theme added to all buttons when they are being hovered
    buttonHover : { theme:'b', cssClass:'ui-btn-hover' },
    // theme added to action buttons (e.g. tab, shift, accept, cancel);
    // parameters here will override the settings in the buttonMarkup
    buttonAction: { theme:'b', cssClass:'ui-btn-active' },
    // theme added to button when it is active (e.g. shift is down)
    // All extra parameters will be ignored
    buttonActive: { theme:'b', cssClass:'ui-btn-active' },
    // if more than 3 mobile themes are used, add them here
    allThemes   : 'a b c'
  });
```

<a name="navigation"></a>
## **Navigation**

Allows navigating the virtual keyboard using the arrow keys (use F1 to toggle the mode).

CSS needed to better highlight the action keys (shift, enter, accept, etc)

```css
/* Add this css so we can see when the action (orange) keys are highlighted */
.ui-keyboard-button.ui-state-active.ui-state-hover {
  border: 1px solid #fff;
  -moz-box-shadow: 1px 1em 1px #ffba2b inset;
  -webkit-box-shadow: 1px 1em 1px #ffba2b inset;
  box-shadow: 1px 1em 1px #ffba2b inset;
}
/* Class added to indicate the virtual keyboard has navigation focus */
.hasFocus {
  border-color: #59b4d4;
}
```

Javascript

```js
$('#keyboard')
  .keyboard(options)
  .addNavigation({
    // set start position [row-number, key-index]
    position   : [0,0],
    // true = navigate the virtual keyboard, false = navigate in input/textarea
    toggleMode : false,
    // css class added to the keyboard when toggle mode is on
    focusClass : 'hasFocus'

    // **** deprecated ****
    // now set by $.keyboard.navigationKeys.toggle;
    // default set as 112 (event.which value for function 1 key)
    // toggleKey  : null
  });
```


### Navigation method

Target a key

```js
// use either "navigate" or "navigateTo" (they are the same)
var row = 2, // third row from the top (zero-based index)
  index = 1; // second key from the left (zero-based index);
$('#keyboard').trigger('navigateTo', [ row, index ]);
```

Execute an action

```js
/* keys from $.keyboard.navigationKeys
 Always active actions:
 ======================
  'toggle', 'caretRight' & 'caretLeft'
  Any defined $.keyboard.keyaction

 Additional actions, when toggle is active:
 ==========================================
  'enter', 'pageup', 'pagedown', 'end', 'home',
  'left', 'up', 'right', 'down',
  'caretrt', 'caretlt'
*/
var $keyboard = $('#keyboard'),
	keyboard = $keyboard.data('keyboard');
$keyboard.trigger('navigate', 'toggle');
keyboard.showKeySet('shift'); // new in v1.23.2
$keyboard.trigger('navigateTo', [ 2,5 ]);
$keyboard.trigger('navigate', 'enter');
keyboard.showKeySet(''); // "normal"/default keyset
$keyboard.trigger('navigate', [ 1,8 ]);
$keyboard.trigger('navigate', 'enter');
$keyboard.trigger('navigate', 'toggle');
```

<a name="scramble"></a>
## **Scramble**

Scramble targeted keyboard keys by row or entire keyset.

```js
// target a specific keyboard, or use $('.ui-keyboard-input') to target all
$('#keyboard')
  // keyboard plugin - see the full list of options above.
  .keyboard(options1)
  .addScramble({
    // keys to randomize (regex)
    targetKeys    : /[a-z\d]/i,
    // true = randomize by row, otherwise randomize all keys
    byRow         : true,
    // true = randomize one keyset & duplicate
    byKeySet      : false,
    // true = randomize only once on keyboard visible
    randomizeOnce : true,
    // scramble extension initialized callback
    init          : null // function(keyboard){}
  });
```

<a name="typing"></a>
## **Typing**

Visualize or simulate typing into the keyboard (tutorials or assist user input)

Setup

```js
// Setup: targeting a specific keyboard, or use
// $('.ui-keyboard-input') to target all
$('#keyboard')
  .keyboard(options)
  .addTyping({
    // if true, typing on real keyboard will not highlight keys on the keyboard
    showTyping : true,
    // prevent user typing WHILE using the typing simulator `.typeIn('foobar')`
    lockTypeIn : false,
    // change default simulated typing delay
    delay      : 250
  });
```

### Simulated typing

Usage

```js
keyboard.reveal().typeIn('text', time, callback);
```

* `'text'` will be entered into the keyboard one character at a time; include any these action keys:
  * caret left = `{l}`
  * caret right = `{r}`
  * delete = `{d}`
  * tab = `\t` or `{t}`
  * backspace = `\b` or `{b}`
  * enter = `\n` or `\r` or `{e}`
* `time` is the time in milliseconds between key strokes.
* `callback` is a function that is called when typing has completed.

Example:

```js
// the following will type in the text with a 500ms delay then accept
// and close the keyboard when done.
var kb = $('#keyboard-input').getkeyboard();
kb
  .reveal()
  .typeIn('This is a test', 500, function(){ kb.accept(); });
```

***
Wiki Pages: [[Home]] | [[FAQ]] | [[Setup]] | [[Usage]] | [[Options]] ( [[Layout]], [[Language]], [[Usability]], [[Actions]] ) | [[Methods]] | [[Theme]] | [[Log]]
