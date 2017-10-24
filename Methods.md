Sections: [Events](#events) | [Callbacks](#callbacks) | [Method Variables](#variables) | [Method Functions](#callback-functions)

Callbacks: [accepted](#accepted) | [beforeClose](#beforeclose) | [beforeInsert](#beforeinsert) | [beforeVisible](#beforevisible) | [buildKey](#buildkey) | [canceled](#canceled) | [change](#change) | [hidden](#hidden) | [initialized](#initialized) | [restricted](#restricted) | [switchInput](#switchinput) | [validate](#validate) | [visible](#visible)

Method Variables: [Objects](#objects) | [Values](#values) | [States](#states)

Method Functions: [reveal](#reveal) | [redraw](#redraw) | [accept](#accept) | [close](#close) | [insertText](#inserttext) | [caret](#caret) | [checkCombos](#checkcombos) | [checkMaxLength](#checkmaxlength) | [getKeySet](#getkeyset) | [showKeySet](#showkeysetmeta) | [reposition](#reposition) | [toggle](#toggle) | [destroy](#destroy)

# Events

* Triggered Events (all event namespacing was removed in v1.21.0):

  * `initialized` - Event called immediately after the keyboard has been initialized for the first time.
  * `beforeVisible` - Event called before the keyboard is made visible, and before being positioned by the position utility (if used)
  * `visible` - Event called when the virtual keyboard is visible.
  * `change` - Event called **after** the virtual keyboard content has been accepted or canceled (non-namespaced event).
  * `keyboardChange` - Event called with **every** change in the virtual keyboard input (key clicked or manual input) (changed v1.21.0); this event is also fired along with the keyup and keydown events.
  * `beforeClose` - Event called when the keyboard is about to close
    * This event has an additional variable which indicates if the content was accepted or ignored. Example added below.
    * This event occurs before the accept or cancelled events, but after the content has been validated.
  * `accepted` - Event called when the accept button on the virtual keyboard is pressed.
  * `canceled` - Event called when the virtual keyboard was closed without accepting any changes.
  * `hidden` - Event called when the virtual keyboard is hidden.
  * `inactive` - Event called when the virtual keyboard loses focus but is always open (called instead of `hidden`).
  * `restricted` - Event called when the `restrictInput` is `true` and the user types in a restricted value.
  * `keysetChange` - Event called when the user changes the keyset.

* Prior to v1.21.0, the only events that **did not** included a `.keyboard` namespace were: `restricted` & `change`.
* The `change.keyboard` event was renamed to `keyboardChange` to prevent event conflicts.

```js
// Using triggered events - set up to target all inputs on the page!
$('.ui-keyboard-input').bind('accepted', function(e, keyboard, el){
  var txt = 'Input ID of ' + el.id + ' has the accepted content of ' + el.value;
  alert(txt);
});

// Binding to the "beforeClose" event - it has an extra parameter ("accepted")
$('.ui-keyboard-input').bind('beforeClose', function(e, keyboard, el, accepted){
  var txt = "Virtual Keyboard for " + el.id + " is about to close, and it's contents were ";
  txt += (accepted ? 'accepted' : 'ignored');
  txt += '. Current content = ' + el.value;
  txt += '. Original content = ' + keyboard.originalContent;
  alert(txt);
});
```

### Event names

* Any of the following triggered event names can be changed by modifying the following variable (v1.20.0+):

```js
$.keyboard.events = {
  // keyboard events
  kbChange        : 'keyboardChange',
  kbBeforeClose   : 'beforeClose',
  kbBeforeVisible : 'beforeVisible',
  kbVisible       : 'visible',
  kbInit          : 'initialized',
  kbInactive      : 'inactive',
  kbHidden        : 'hidden',
  kbRepeater      : 'repeater',
  kbKeysetChange  : 'keysetChange',
  // input events
  inputAccepted   : 'accepted',
  inputCanceled   : 'canceled',
  inputChange     : 'change',
  inputRestricted : 'restricted'
};
```

Please do not omit any of the definitions in the example above otherwise they will be undefined, if you only want to rename a few event names, use jQuery `$.extend()`:

```js
$.extend($.keyboard.events, {
  kbInit    : 'keyboard-has-initialized-prepare-for-world-domination',
  kbVisible : 'rawr-here-we-go',
  kbHidden  : 'okay-maybe-next-week'
});
```

* All of the above events are triggered on the input/textarea element.
* There is one exception, the `kbRepeater` event which is triggered on the key being held down. This allows it to repeat the key within the input/textarea.

# Callbacks

* Internally, the following callbacks are bound to the triggered event, so the function will not be executed before functions bound before tablesorter is initialized.
  * accepted
  * beforeClose
  * beforeVisible
  * canceled
  * hidden
  * initialized
  * restricted
  * visible

* Most of these callbacks include the same three parameters and can be used as follows:

```js
$('#keyboard').keyboard({
  accepted : function(event, keyboard, el) {
    console.log('The content "' + el.value + '" was accepted!');
  }
});
```

* Parameters:
  * `event` is the event variable - `event.target` is the same object as `el`.
  * `keyboard` is the keyboard data object which you can also access using `$('#keyboard').getkeyboard()`
  * `el` is the `#keyboard` object (DOM object). Use value to get the input/textarea content. Use `el.keyboard` to access the popup keyboard object.

## <a name="accepted">**accepted**</a> - [Function]

* This callback function is executed only after the contents of the input have been accepted.
* Therefore if the `autoAccept` option is `true`, this callback is always executed.

```js
$('#keyboard').keyboard({
  accepted : function(event, keyboard, el) {
    console.log('The content "' + el.value + '" was accepted!');
  }
});
```

## <a name="beforeclose">**beforeClose**</a> - [Function]

* This callback function is executed immediately before the keyboard is closed.
* If `alwaysOpen` is `true`, this callback is not used.
* An extra boolean parameter `accepted` is included. It is `true` when the content has been accepted.

```js
// Binding to the "beforeClose" event -
$('#keyboard').keyboard({
  beforeClose : function(e, keyboard, el, accepted) {
    console.log("Virtual Keyboard for " + el.id +
      " is about to close, and it's contents were " +
      (accepted ? 'accepted' : 'ignored') +
      '. Current content = ' + el.value +
      '. Original content = ' + keyboard.originalContent
    );
  }
});
```

## <a name="beforeinsert">**beforeInsert**</a> - [Function]

* This callback function (added in v1.26) allows you to intercept the value before it is inserted into the input or textarea.
* This function is unlike the other callbacks (except the `validate` callback) in that it is only a callback - there is not triggered event.
* It works for both physical and virtual typing.
* The parameters include the same three passed to the triggered callbacks: `event` (either `keypress` or whatever the [[keyBinding|Usability#keybinding]] is set to use.
* The last parameter is the actual character(s) about to be inserted.
* Always return a value from this function. It can be an alterated string or a boolean `false` to prevent the text from being entered.

    ```js
    beforeInsert: function(e, keyboard, el, txt) {
      // replace "A" with "Z"; all other keys are returned
      return txt === "A" ? "Z" : txt;
    }
    ```

* Return `false` to prevent text from being inserted.
* Return `\b` to perform a backspace (delete the character to the left of the caret).
* Return `{d}` to perform a delete (delete the character to the right of the caret).

* Here is a simple demo remapping qwerty to enter a Greek alphabet: https://jsfiddle.net/Mottie/xkk95vf6/

    ```js
    $(function() {
      var remapGreek = {
        // use key: value pairs to remap the keys
        "A": "Α", "B": "Β", "D": "Δ", "E": "Ε", "H": "Η", "I": "Ι",
        "K": "Κ", "L": "Λ", "M": "Μ", "N": "Ν", "O": "Ο", "P": "Π",
        "R": "Ρ", "S": "Σ", "T": "Τ", "X": "Χ", "Y": "Υ", "Z": "Ζ",
        "F": "Φ", "G": "Γ", "J": "Ξ", "C": "Ψ", "V": "Ω", "U": "Θ",

        "a": "α", "b": "β", "d": "δ", "e": "ε", "h": "η", "i": "ι",
        "k": "κ", "l": "λ", "m": "μ", "n": "ν", "o": "ο", "p": "π",
        "r": "ρ", "s": "σ", "t": "τ", "x": "χ", "y": "υ", "z": "ζ",
        "f": "φ", "g": "γ", "j": "ξ", "c": "ψ", "v": "ω", "u": "θ"
      };

      jQuery.keyboard.layouts['Greek-custom'] = {
        "lang": ["el"],
        // Greek
        "normal": [
          "\\ 1 2 3 4 5 6 7 8 9 0 ' ] {bksp}",
          "{tab} : w ε ρ τ υ θ ι ο π + }",
          "α σ δ φ γ η ξ κ λ \u0384 \u00A8 # {enter}",
          "{shift} < ζ χ ψ ω β ν μ , . - {shift}",
          "{accept} {alt} {space} {alt} {cancel}"
        ],
        "shift": [
          "| ! \" # $ % & / ( ) = ? [ {bksp}",
          "{tab} ; W Ε Ρ Τ Υ Θ Ι Ο Π + }",
          "Α Σ Δ Φ Γ Η Ξ Κ Λ \u00A8 \u0385 @ {enter}",
          "{shift} < Ζ Χ Ψ Ω Β Ν Μ ; : _ {shift}",
          "{accept} {alt} {space} {alt} {cancel}"
        ],
        // latin characters
        "alt": [
          "\\ 1 2 3 4 5 6 7 8 9 0 ' ] {bksp}",
          "{tab} q w e r t y u i o p + }",
          "a s d f g h j k l \u0384 \u00A8 # {enter}",
          "{shift} < z x c v b n m , . - {shift}",
          "{accept} {alt} {space} {alt} {cancel}"
        ],
        "alt-shift" : [
          "| ! \" # $ % & / ( ) = ? [ {bksp}",
          "{tab} Q W E R T Y U I O P * {",
          "A S D F G H J K L \u00A8 \u0385 @ {enter}",
          "{shift} > Z X C V B N M ; : _ {shift}",
          "{accept} {alt} {space} {alt} {cancel}"
        ]
      };

      $('#keyboard').keyboard({
        layout: 'Greek-custom',
        beforeInsert: function(e, keyboard, el, textToAdd) {
          return keyboard.altActive ?
            // don't remap if alt is active
            textToAdd :
            // remap at all other times, but fallback
            // for un-remapped values
            remapGreek[textToAdd] || textToAdd;
        }
      });
    });
    ```

## <a name="beforevisible">**beforeVisible**</a> - [Function]

* This callback function is executed immediately before the keyboard become visible.
* Add elements, position the keyboard, or do whatever you need inside this function.

```js
$('#keyboard').keyboard({
  beforeVisible : function(event, keyboard, el) {
    keyboard.$keyboard
      .append('<a class="message">Show info</a>')
      .click(function(){
        $('.popup').show();
      });
  }
});
```

## <a name="buildkey">**buildKey**</a> - [Function]

This function is called during the initial build of a keyboard layout. It is intended to allow you to modify the HTML of the key because any HTML inside the `display` option is converted into text.

The extra values should be considered as read only as changing them will not effect the behavior of the key, unless the attributes of the `$key` are modified.

* In the `buildKey` callback, both the keyboard object (see "Callback Variables" & "Callback Functions" sections below) and key specific data are provided:

    ```js
    buildKey : function( keyboard, data ) {
      /*
      data = {
        // READ ONLY
        isAction : [boolean] true if key is an action key
        name     : [string]  key class name suffix ( prefix = 'ui-keyboard-' ); may include decimal ascii value of character
        value    : [string]  text inserted (non-action keys)
        title    : [string]  title attribute of key
        action   : [string]  keyaction name
        html     : [string]  HTML of the key; it includes a <span> wrapping a modified data.value
        // use to modify HTML
        $key     : [object]  jQuery selector of key which is already appended to keyboard
      }
      */
      return data;
    }
    ```

    Here is an example of how to use it:

    ```js
    buildKey : function( keyboard, data ) {
      if ( data.value === 'Cat Emotes' ) {
        // add break
        data.$key.html( 'Cat<br>Emotes' );
      }
      return data;
    }
    ```

**NOTE**: The html must contain a span with the class name set in the `$.keyboard.css.keyText` variable.

## <a name="canceled">**canceled**</a> - [Function]

* This callback function is executed only if the user cancels the keyboard changes:
  * Using <kbd>Esc</kbd>
  * Clicking outside the keyboard
  * Clicking the cancel button.
  * Closing the keyboard programmatically through [close()](#close) method.

```js
$('#keyboard').keyboard({
  canceled : function(event, keyboard, el) {
    console.log('changes canceled, value restored to ' + el.value);
  }
});
```

## <a name="change">**change**</a> - [Function]

* The change callback function is called on **every keyboard interaction** no matter the setting of the `usePreview` option.
* This callback is not called if the accept or cancel button is used.
* Check the `keyboard.last.virtual` value to determine if the change was triggered from the virtual (`true`) or physical (`false`) keyboard.
* It is important to note these differences from the change events:
  * The "change" **event** is *never triggered* on the preview (if `usePreview` is true).
  * The "change" **event** is *not triggered* on the original input (not the preview) until after the content has been accepted or canceled.
  * A "keyboardChange" **event** *is triggered* on the original input as the user interacts with the either the virtual or physical keyboard.
  * To detect changes in the preview input, use the `visible` callback to bind to the "input" event; but then only physical keyboard interactions are detected.
  * Try out [this demo](https://jsfiddle.net/Mottie/yogabvrm/) to better understand the differences.

```js
// this demo: https://jsbin.com/bahejuy/edit?console,output
$('#keyboard').keyboard({
  change: function(event, keyboard, el) {
    console.log('> This change callback is called on every user interaction');
    console.log('  A `keyboardChange` event was also triggered on the original input');
    console.log('  The value is now ' + keyboard.$preview.val());
  },
  visible: function(event, keyboard, el) {
    // the "change" event is not fired on the preview input, use "input" instead
    keyboard.$preview.on('input', function() {
      console.log('> User has used the physical keyboard to type in the preview');
      console.log('  we don\'t know if the virtual keyboard was used');
    });
    keyboard.$el.on('keyboardChange', function(event) {
      var updatedKeyboard = $(this).getkeyboard(),
        input = updatedKeyboard.last.virtual ? 'virtual' : 'physical';
      console.log('> The ' + input + ' keyboard was used');
    });
  },
  hidden: function(event, keyboard, el) {
    console.log('> The keyboard is now hidden');
    console.log('  A `change` event was fired on the original input');
    console.log('  The value is now ' + el.value);
  }
});
```

## <a name="hidden">**hidden**</a> - [Function]

* This callback function is executed immediately before the keyboard become hidden.
* If the `alwaysOpen` is `true`, this callback is not used; the "inactive" event is triggered (there is no "inactive" callback function).

```js
$('#keyboard').keyboard({
  hidden : function(event, keyboard, el) {
    console.log('keyboard is now hidden');
  }
});
```

## <a name="initialized">**initialized**</a> - [Function]

* This callback function is executed after the keyboard has initialized.
* This function is executed before the keyboard becomes visible if `alwaysOpen` is `true`.
* Do not use this function to add elements to the keyboard, use the `visible` event/callback instead.

```js
$('#keyboard').keyboard({
  initialized : function(event, keyboard, el) {
    console.log('keyboard plugin initialized');
  }
});
```

## <a name="restricted">**restricted**</a> - [Function]

* This callback function is only executed when the `restrictInput` option is `true` and the user entered an invalid key on "keypress".
* Pasting is not allowed when `restrictInput` is set therefore this function is not called.
* This callback can be used to alert the user.

```js
$('#keyboard').keyboard({
  restricted : function(event, keyboard, el) {
    // using http://ned.im/noty/
    noty({
      text: '"' + keyboard.last.key + '" is not a valid input'
    });
  }
});
```

## <a name="switchinput">**switchInput**</a> - [Function]

* This function is only called when the `enterNavigation` option is `true` and:
  * The "shift+enter" key is pressed; for input and textarea.
  * Or, "enter" is pressed in an input only. In a textarea, a carriage return is added.
* The following code shows the default behavior of this function.
  * It closes the current keyboard
  * Finds all keyboards on the page and figures out the index of the current keyboard.
  * Finds the next keyboard, if `goToNext` is `true` or previous keyboard, if `goToNext` is `false`.
  * If the next keyboard doesn't exist, go back to the first.
  * Or, if the previous keyboard doesn't exist, it will go to the last.
  * Give focus to the input that has a keyboard attached to open that keyboard.

```js
$('#keyboard').keyboard({
  // Go to next or prev inputs
  // goToNext = true, then go to next input; if false go to previous
  // isAccepted is from autoAccept option or true if user presses shift-enter
  switchInput : function(keyboard, goToNext, isAccepted){
    // close this keyboard
    keyboard.close(isAccepted);
    // find ALL inputs with a keyboard attached, but make sure we aren't
    // targetting the preview window - it's a clone of the original input
    var all = $('.ui-keyboard-input:not(.ui-keyboard-preview)'),
    // find the index of the current keyboard, then go forward or backward one input
    indx = all.index(keyboard.$el) + (goToNext ? 1 : -1);
    // If we're on the last input, go back to the first (zero-based index)
    if (indx > all.length - 1) { indx = 0; } // go to first input
    // focus on the selected input; this opens the keyboard for that input;
    // if indx is -1, all.eq(-1) will open the last keyboard
    all.eq(indx).focus();
  }
});
```

This callback was added to change the enter navigation behaviour. For example, if you don't care if a keyboard is attached to the input, then just change the following line to target all inputs (that are not the preview):

```js
    var all = $('input:not(.ui-keyboard-preview)'),
```

## <a name="validate">**validate**</a> - [Function]

This function is unlike the other callbacks in that it is only a callback - there is no triggered event, so you can not use `bind('validate')` because this function needs to return a flag of true or false to the plugin. This function is called at two points:

* During user input
  * But only if the [[`acceptValid`|Usability#acceptvalid]] option is true.
  * It will validate the content while the user is typing.
  * If the function returns `true` because the content is valid, the accept button will have the class of "ui-keyboard-valid-input".
  * If the function returns `false` because the content is invalid the accept button will have the class of "ui-keyboard-invalid-input".
  * When adding your own validate function, make sure to use the `isClosing` variable to determine if the check is during active input or before keyboard closing. See the example below.

* Before the `beforeClose` event to check the validity of the content and abort or continue the keyboard closing.
  * The validity function is always run at this point, even if the `acceptValid` option is `false`.
  * If the function returns true, the keyboard will continue on, accept the content and close (if not always open).
  * If this function returns false and the keyboard will abort the close, but only if the `cancelClose` option is `true`.

* This function is set by default to `function(keyboard, value, isClosing){ return true; }`.
* Any other actions can be performed or called from inside of this function. For example, if the value is invalid, and you wish to then clear the keyboard input, do the following:

```js
$('#keyboard').keyboard({
  validate: function(keyboard, value, isClosing){
    // test value for an email address
    var test = /^\s*[\w\-\+_]+(\.[\w\-\+_]+)*\@[\w\-\+_]+\.[\w\-\+_]+(\.[\w\-\+_]+)*\s*$/.test(value);
    // if the value is invalid, alert the user
    if (!test && isClosing) {
        alert('please enter a valid email address');
    }
    // return valid test (true or false)
    return test;
  }
});

// modify accept keyaction to alert when content has been accepted
$.extend($.keyboard.keyaction, {
    accept: function(base) {
        if (base.accept()) {
            alert('Accepted!');
        }
    }
});
```

This example shows how to add a signal/notification that the input is invalid

```js
$('#keyboard').keyboard({
  acceptValid : true,
  validate    : function(keyboard, value, isClosing) {

    // only allow a 3-digit number
    var valid = /^\d{3}$/g.test(value);

    if (isClosing && valid) {

      // *** closing and valid ***
      return true;
    } else if (isClosing && !valid) {

      // *** closing and not valid ***
      // add an indicator/popup here to tell the user the input is not valid
      keyboard.$preview.addClass('red-border') // needs css: .red-border { border: #f00 1px solid; }
      // remove indicator after 5 seconds
      setTimeout(function(){
        keyboard.$preview.removeClass('red-border'); // no more red border
      }, 5000);
      // fire off a canceled event
      keyboard.$el.trigger('canceled', [ keyboard, keyboard.el ]  );
      return false;
    }

    // *** not closing ***
    // continuous checking during input, so don't go nuts here
    // accept button is enabled/disabled automatically if "acceptValid" is true
    return valid;
  }
});
```

## <a name="visible">**visible**</a> - [Function]

* This callback function is executed after the keyboard has become visible.
* Use this function to:
  * Add elements to the keyboard.
  * Modify elements on the keyboard.
  * Position the keyboard (if using jQuery UI Position Utility which requires the element to be visible)
  * etcetera.

```js
$('#keyboard').keyboard({
  visible : function(event, keyboard, el) {
    console.log('keyboard is now visible');
  }
});
```

# <a name="variables">Callback Variables</a>

This is a list of variables and functions available during any of the above events and callback functions.

Note that if the variable has a `$` in the name, then it is a jQuery object.

## Objects

* `keyboard.el` - original keyboard input object.
* `keyboard.$el` - original keyboard input **jQuery** object; it's the same as doing `$( keyboard.el )`.
* `keyboard.preview`
  * This will point to the preview window input object, if the `usePreview` option is `true`
  * It will point to `keyboard.el` if `usePreview` is false.
  * And it will be undefined if the keyboard is closed.
* `keyboard.$preview`
  * This will point to the preview window input **jQuery** object, if the `usePreview` option is `true`
  * It will point to `keyboard.$el` if `usePreview` is false.
  * And it will be undefined if the keyboard is closed.
* `keyboard.$keyboard`
  * jQuery object of the entire keyboard.
  * This object will be an empty array if the keyboard is closed (use `keyboard.$keyboard.length` to check).

## Values

* `keyboard.$preview.val()` - always get the current keyboard content using this method, if the keyboard is visible.
* `keyboard.originalContent` - contains the text from the input/textarea before the keyboard opened.
* `keyboard.options.{option}` - access any of the options; try not to modify them from here as it may break the keyboard.
* `keyboard.last` - contains information about the last key pressed
  * `start` - caret start position.
  * `end` - caret end position.
  * `$key` - jQuery object of the last key pressed (empty array if physical keyboard was used).
  * `key` - text of last key pressed (may not reflect accurately if mousewheel was used).
  * `keyPress` - `event.which` value of the last physical key typed; set as an empty string for virtual keys.
  * `preVal` - previous preview input value.
  * `val` - last (current) preview input value.
  * `layout` - last layout used by the keyboard (see [#333](https://github.com/Mottie/Keyboard/issues/333)).
  * `keyset` - array of keyset states for: `[ shift, alt, meta ]` keys.
  * `event` - last keyboard event (either `keypress`, `mousedown` or `touchstart`).
  * `eventTime` - time of last event, likely not the same as the `keyboard.last.event.timeStamp` value. In v1.22.0, this contains the time when the keyboard closed - useful if you want to prevent reopening the same keyboard when clicking an external link; see [#333](https://github.com/Mottie/Keyboard/issues/333).
  * `virtual` - (boolean) if `true`, the virtual keyboard caused the last (usually "change") event. If `false`, the physical keyboard caused the last event.

## States

* `keyboard.isVisible` - `true` when the keyboard is visible; `false` when hidden.
* `keyboard.isCurrent()` - function returns `true` when the keyboard is the current; Needed to figure out which one has focus when multiple keyboards are open (`alwaysOpen: true`).
* `keyboard.shiftActive` - `true` when the shift key is active; `false` when not active.
* `keyboard.altActive` - `true` when the alt key is active; `false` when not active.
* `keyboard.metaActive` - `false` when the meta key is no active, and contains the meta key name when it is active (e.g. `meta99` or `meta_symbols`)
* `keyboard.capsLock` - `true` when the caps lock key is active; `false` when not active. Please note that this particular value is not 100% reliable as it isn't possible to detect the actual state of this key.
* `keyboard.enabled` - `true` when the keyboard (all keys and preview) are enabled; set to `false` then call the `keyboard.toggle()` function to disable the keyboard keys & input.

# <a name="functions">Callback Functions</a>

Many of these functions are **NOT chainable**; each entry will specify if it is or is not chainable.

See the [[Setup]] page for more examples on how to use the typing extension.

## reveal

* Use `keyboard.reveal()`
* Opens the keyboard.
* This function is **chainable**, e.g. `keyboard.reveal().insertText('hello')` will work.
* <del>Added in v1.19.0, to change the current layout, call this function with a `true` flag:</del>
* Removed `true` flag in v1.25.22. Use `redraw()` instead.

## redraw

* Extracted the code from `keyboard.reveal()` in v1.25.22 to change the current layout.
* Use `keyboard.redraw()`
* In v1.26.8, pass the `redraw` function a new layout name.
* Removes previous keyboard & rebuilds it after you change the layout.
* This function is **chainable**.

    ```js
    keyboard.options.layout = 'french-azerty-1';
    keyboard.redraw();
    ```

   In v1.26.8, the above code can now be combined to make chaining easier

    ```js
    keyboard.redraw('french-azerty-1').caret('end');
    ```

## accept

* Use `keyboard.accept()`
* This function will accept the keyboard contents, then close the keyboard.
* This function is **not chainable**.

## close

* Use `keyboard.close()`
* This function will reject the keyboard contents, then close the keyboard.
* This function is **not chainable**.

## insertText

* Use `keyboard.insertText("text")`
* This function will insert text into the keyboard at the current caret position.
* If you want to backspace, then use "bksp" and nothing else to remove the character to the left of the current caret position.
* This function is **chainable** as of v1.26.8.

## caret

* In v1.26.8, a new function was added to allow chaining:
  * Use `keyboard.caret(param1, param2)`.
  * This `keyboard.caret()` function is **chainable**.
  * Use it in a chain as follows: `keyboard.reveal().caret(4,5).insertText('test').caret('end');`. This method **will* require setting the [`initialFocus` option](Usability#initialfocus) to `false` to prevent issues with the caret position.
  * This helper function calls the `$.keyboard.caret()` function described below.
  * The `input` required by the `$.keyboard.caret()` function is assumed to be the `keyboard.$preview`; which is automatically set to be the same as `keyboard.$el` when the `usePreview` option is `false`.
  * The `param1` and `param2` are the exact same parameters to be used by the `$.keyboard.caret()` function. See below for more details.

* This core method does not use the `keyboard` object, but instead requires calling an internal function.
* Use `$.keyboard.caret(input, param1, param2);`.
* This `$.keyboard.caret()` function is **not chainable**.
* Nothing will happen if the input is hidden.
* The first parameter must be the jQuery object of the input to target. Use the keyboard object shortcuts if available:

```js
var kb = $('#keyboard').getkeyboard();
// target the preview (equivalent to kb.$el when usePreview is false)
// set the text selection of characters 3 through 5.
$.keyboard.caret(kb.$preview, 2, 5);
// or in v1.26.8+ use
kb.caret(2, 5);
```

* **`param2`**

  * This parameter is only used if a numeric caret end value is set to enable text selection. Otherwise, the value is copied from `param1` so the text selection end matches the start.

* **`param1`**
  * Set only `param1` to the start & end numeric value of the caret position:

      ```js
      // set caret start & end after second character
      $.keyboard.caret(kb.$preview, 2);
      ```

  * Set only `param1` to the a string value of `"start"` to set the caret before the first character:

      ```js
      // equivalent to $.keyboard.caret(kb.$preview, 0);
      $.keyboard.caret(kb.$preview, 'start');
      ```

  * Set only `param1` to the a string value of `"end"` to set the caret after the last character:

      ```js
      // equivalent to $.keyboard.caret(kb.$preview, kb.$preview.val().length);
      // any string passed to this function, other than "start" will set the
      // caret to the end.
      $.keyboard.caret(kb.$preview, 'end');
      ```

  * Set only `param1` as an object containing both `start` and `end` values:

      ```js
      // get caret start & end after second character
      $.keyboard.caret(kb.$preview, {
        start: 2,
        end: 5
      });
      ```

* If no parameters are passed, an object containing information and special functions is returned:

    ```js
    var caret = $.keyboard.caret(kb.$preview);
    /* returned object = {
      // caret starting position
      start: 0,
      // caret ending position
      end:   0,
      // the selected text; is an empty string if start & end are the same
      text:  "",
      // replace string function. The selected text is replaced by the
      // value in the "str" parameter
      replaceStr: function(str) {}
    } */
    ```

## checkCombos

* Use `keyboard.checkCombos()`
* This function will check the current keyboard contents for letter combinations and convert them (e.g. ~ + o becomes &#x00f5;).
* This function is **not chainable** as it returns the modified input value.

## checkMaxLength

* Use `keyboard.checkMaxLength()`
* This function will check the length of the current keyboard contents and remove any excess.
* Nothing will happen if the `maxLength` option is `false`.
* This function is **chainable**.

## getKeySet()

* This method was added in v1.26.9.
* Use `keyboard.getKeySet()` to get the current keyset.
* The returned value will be a string containing the current keyset.
* Keyset names are always returned in alphabetical order and include `alt`, `shift` and the named `meta` keyset; or any combination of the three.
* Example values: `alt`, `alt+shift`, `shift+meta_greek` and `alt+shift+meta_1`.
* This method will return the current keyset, even if the keyboard is closed.
* This function is **not chainable**.

## showKeySet(meta)

* This method was simplified in v1.23.2.
* Use `keyboard.showKeySet(meta)`
* The "meta" variable is needed to tell the function which keyset(s) to show. The order of the keyset names does not matter.
* This function is **chainable**.
* See the examples below:

    Example: show **shift** key set

    ```js
    keyboard.showKeySet('shift');
    ```

    Example: show **alt+shift** key set

    ```js
    keyboard.showKeySet('shift+alt');
    ```

    Example: show **meta2** shifted key set

    ```js
    keyboard.showKeySet('meta2+shift');
    ```

    Example: return to **normal** (default) key set

    ```js
    keyboard.showKeySet('normal');
    ```

More details can be found on the [Usage](Usage#switchkeyset) page about the `meta` key naming changes in v1.26.8.

## reposition

* This method was added in v1.26.20.
* Use `keyboard.reposition()`
* This function will reposition the keyboard, but only when all of the following conditions are met:
  * The jQuery UI position utility is loaded.
  * The [[`position`|Layout#position]] option is not set to `false`.
  * The keyboard is visible.
* This function is **chainable**.

## toggle

* Use `keyboard.toggle()`
* This function sets the keyboard state to match the `keyboard.enabled` state; when `false`, all keys (except the toggle key) & input are disabled.
* Add a `{toggle}` button to your layout to allow the user to change this state.
* This function is **chainable**.

## destroy

* Use `keyboard.destroy()`
* This function completely removes the keyboard and events from the input.
* This function is **not chainable**.
* This function is needed if you plan to change the keyboard layout when using the same input. See the [layout demo](http://mottie.github.com/Keyboard/layouts.html).

   ```js
    keyboard = $('#keyboard').keyboard().getkeyboard();
    keyboard.destroy();
    ```
