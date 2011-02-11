Wiki Pages: [[Home]] | [[Setup]] | [[Options]] ( [[Layout]], [[Language]], [[Useability]] ) | [[Methods]] | [[Theme]] | [[Log]]

* Page Head
```html
  <!-- jQuery & jQueryUI + theme -->
  <link href="http://ajax.googleapis.com/ajax/libs/jqueryui/1.8/themes/ui-lightness/jquery-ui.css" type="text/css" rel="stylesheet" />
  <script src="http://ajax.googleapis.com/ajax/libs/jquery/1.4/jquery.min.js" type="text/javascript"></script>
  <script src="http://ajax.googleapis.com/ajax/libs/jqueryui/1.8/jquery-ui.min.js" type="text/javascript"></script>
  <script src="js/jquery.mousewheel.js" type="text/javascript"></script>

  <!-- keyboard widget css & script -->
  <link href="css/keyboard.css" type="text/css" rel="stylesheet" />
  <script src="js/jquery.keyboard.js" type="text/javascript"></script>
```

* CSS (from the keyboard.css file)
```css
  .ui-keyboard { padding: .3em; position: absolute; left: 0; top: 0; z-index: 16000; }
  .ui-keyboard div { font-size: 1.1em; }
  .ui-keyboard-button { height: 2em; width: 2em; margin: .1em; cursor: pointer; }
  .ui-keyboard-widekey { width: 4em; }
  .ui-keyboard-space { width: 15em; }
  .ui-keyboard-preview { width: 100%; text-align: left; margin-bottom: 3px; }
  .ui-keyboard-keyset { text-align: center; }
  .ui-keyboard-overlay { height: 100%; width: 100%; background: transparent; position: absolute; top: 0; left: 0; z-index: 15999; }
```

* HTML
```html
  <textarea id="keyboard"></textarea>
```

* Script (showing defaults)
```javascript
  $('#keyboard').keyboard({

    // *** choose layout ***
    layout       : 'qwerty',
    customLayout : { default: ['{cancel}'] },
    position     : {
      of : null, // optional - null (attach to input/textarea) or a jQuery object (attach elsewhere)
      my : 'center top',
      at : 'center top'
    },

    // *** change keyboard language & look ***
    display : {
      'a'      : '\u2714:Accept',      // check mark - same action as accept
      'accept' : 'Accept:Accept',
      'alt'    : 'AltGr:Alternate Graphemes',
      'b'      : '\u2190:Backspace',   // Left arrow (same as &larr;)
      'bksp'   : 'Bksp:Backspace',
      'c'      : '\u2716:Cancel',      // big X, close - same action as cancel
      'cancel' : 'Cancel:Cancel',
      'clear'  : 'C:Clear',            // clear num pad
      'dec'    : '.:Decimal',          // decimal point for num pad (optional) - if used, only one decimal point is allowed
      'e'      : '\u21b5:Enter',       // down, then left arrow - enter symbol
      'enter'  : 'Enter:Enter',
      's'      : '\u21e7:Shift',       // thick hollow up arrow
      'shift'  : 'Shift:Shift',
      'sign'   : '\u00b1:Change Sign', // +/- sign for num pad
      'space'  : 'Space:Space',
      't'      : '\u21e5:Tab',         // right arrow to bar (used since this virtual keyboard works with one directional tabs)
      'tab'    : '\u21e5 Tab:Tab'      // \u21b9 is the true tab symbol (left & right arrows)
    },
    // Message added to the key title while hovering, if the mousewheel plugin exists
    wheelMessage : 'Use mousewheel to see other keys',

    // Class added to the Accept and cancel buttons (originally 'ui-state-highlight')
    actionClass : 'ui-state-active',

    // *** Useability ***
    // Prevents direct input in the preview window when true
    lockInput    : false,

    // Set the max number of characters allowed in the input, setting it to false disables this option
    maxLength    : false,

    // When the character is added to the input
    keyBinding : 'mousedown',

    // combos (emulate dead keys : http://en.wikipedia.org/wiki/Keyboard_layout#US-International)
    // if user inputs `a the script converts it to à, ^o becomes ô, etc.
    useCombos  : true,

    // *** Methods ***
    // Callbacks - attach a function to any of these callbacks as desired
    accepted : null,
    canceled : null,
    hidden   : null,
    visible  : null

  });
```