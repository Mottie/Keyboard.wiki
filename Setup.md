Wiki Pages: <a href="https://github.com/Mottie/Keyboard/wiki">Home</a> | <a href="https://github.com/Mottie/Keyboard/wiki/Setup">Setup</a> | <a href="https://github.com/Mottie/Keyboard/wiki/Options">Options</a> ( <a href="https://github.com/Mottie/Keyboard/wiki/Layout">Layout</a> , <a href="https://github.com/Mottie/Keyboard/wiki/Language">Language</a> , <a href="https://github.com/Mottie/Keyboard/wiki/Useability">Useability</a> )  <a href="https://github.com/Mottie/Keyboard/wiki/Methods">Methods</a> | <a href="https://github.com/Mottie/Keyboard/wiki/Theme">Theme</a> | <a href="https://github.com/Mottie/Keyboard/wiki/Log">Log</a>

* Page Head

        <!-- jQuery & jQueryUI + theme -->
        <link href="http://ajax.googleapis.com/ajax/libs/jqueryui/1.8/themes/ui-lightness/jquery-ui.css" type="text/css" rel="stylesheet" />
        <script src="http://ajax.googleapis.com/ajax/libs/jquery/1.4/jquery.min.js" type="text/javascript"></script>
        <script src="http://ajax.googleapis.com/ajax/libs/jqueryui/1.8/jquery-ui.min.js" type="text/javascript"></script>
        <script src="js/jquery.mousewheel.js" type="text/javascript"></script>

        <!-- keyboard widget css & script -->
        <link href="css/keyboard.css" type="text/css" rel="stylesheet" />
        <script src="js/jquery.keyboard.js" type="text/javascript"></script>

* CSS (from the keyboard.css file)

        .ui-keyboard { padding: .3em; position: absolute; left: 0; top: 0; z-index: 16000; }
        .ui-keyboard div { font-size: 1.1em; }
        .ui-keyboard-button { height: 2em; width: 2em; margin: .1em; }
        .ui-keyboard-widekey { width: 4em; }
        .ui-keyboard-space { width: 15em; }
        .ui-keyboard-preview { width: 100%; text-align: left; margin-bottom: 3px; }
        .ui-keyboard-keyset { text-align: center; }

* HTML

        <textarea id="keyboard"></textarea>

* Script (showing defaults)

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
          display      : {
            'a'      : '\u2714', // check mark - same action as accept
            'accept' : 'Accept',
            'alt'    : 'AltGr',
            'b'      : '\u2190', // Left arrow (same as &larr;)
            'bksp'   : 'Bksp', // Left arrow (same as &larr;)
            'c'      : '\u2716', // big X, close - same action as cancel
            'cancel' : 'Cancel',
            'clear'  : 'C',      // clear num pad
            'e'      : '\u21b5', // down, then left arrow - enter symbol
            'enter'  : 'Enter',
            's'      : '\u21e7', // thick up arrow
            'shift'  : 'Shift',
            'sign'   : '\u00b1', // +/- sign for num pad
            'space'  : 'Space',
            't'      : '\u21e5', // right arrow to bar (used since this virtual keyboard works with one directional tabs)
            'tab'    : '\u21e5 Tab' // \u21b9 is the true tab symbol (left & right arrows)
          },
          // Message added to the key title while hovering, if the mousewheel plugin exists
          wheelMessage : 'Use mousewheel to see other keys',

          // Class added to the Accept and cancel buttons (originally 'ui-state-highlight')
          actionClass : 'ui-state-active',

          // *** Useability ***
          // Prevents direct input in the preview window when true
          lockInput    : false,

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