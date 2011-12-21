Wiki Pages: [[Home]] | [[FAQ]] | [[Setup]] | [[Options]] ( [[Layout]], [[Language]], [[Useability]], [[Actions]] ) | [[Methods]] | [[Theme]] | [[Log]]

### **visible**, **hidden**, **change**, **beforeClose**, **canceled** or **accepted** callbacks - [Function] callback function called

* Callbacks / Triggered Events:

    * `accepted` - Event called when the accept button on the virtual keyboard is pressed
    * `canceled` - Event called when the virtual keyboard was closed without accepting any changes.
    * `change` - Event called when there is a change in the virtual keyboard input (key clicked or manual input).
    * `beforeClose` - Event called when the keyboard is about to close, this event has an additional variable which indicates if the content was accepted or ignored. Example added below.
    * `hidden` - Event called when the virtual keyboard is hidden.
    * `visible` - Event called when the virtual keyboard is visible.

* Add a function to any or all of these callbacks in the initialization code as seen in the example below.
* When binding to an event, make sure you include the namespace '.keyboard' (e.g. "accepted.keyboard")
* `e` is the event variable - `e.target` is the same object as `el`.
* `keyboard` is the keyboard data object which you can also access using `$('#keyboard').getkeyboard()`
* `el` in the example below is the `#keyboard` object (non-jQuery object). Use value to get the input/textarea content. Use `el.keyboard` to access the popup keyboard object.

    Callbacks

    ```javascript
    // Using Callbacks
    $('#keyboard').keyboard({
      accepted : function(e, keyboard, el){
        alert('The content "' + el.value + '" was accepted!');
      }
    });
    ```

    Events

    ```javascript
    // Using triggered events - set up to target all inputs on the page!
    $('.ui-keyboard-input').bind('accepted.keyboard', function(e, keyboard, el){
      var txt = 'Input ID of ' + el.id + ' has the accepted content of ' + el.value;
      alert(txt);
    });

    // Binding to the "beforeClose" event - it has an extra parameter ("accepted")
    $('.ui-keyboard-input').bind('beforeClose.keyboard', function(e, keyboard, el, accepted){
      var txt = "Virtual Keyboard for " + el.id + " is about to close, and it's contents were ";
      txt += (accepted ? 'accepted' : 'ignored');
      txt += '. Current content = ' + el.value;
      txt += '. Original content = ' + keyboard.originalContent;
      alert(txt);
    });
    ```

### **validate** - [Function] callback function called

This function is unlike the other callbacks in that it is only a callback - there is no triggered event, so you can not use `bind('validate')` because this function needs to return a flag to the plugin to indicate if the keyboard should continue or abort the closing function.

  * This function is called just before the `beforeClose` event to check the validity of the value.
  * If the function returns true, the keyboard will continue on, accept the content and close (if not always open).
  * If this function returns false, then a "canceled" event will fire and the keyboard will abort the close.
  * This function is set by default to `function(keyboard, value){ return true; }`.
  * Any other actions can be performed or called from inside of this function. For example, if the value is invalid, and you wish to then clear the keyboard input, do the following:

```javascript
$('#keyboard').keyboard({
  validate: function(keyboard, value, isClosing){
    // test value to only allow numbers
    var test = /\d+/.test(value);
    // if the value is invalid, clear the input
    if (!test) { keyboard.$preview.val(''); }
    // return valid test (true or false)
    return test;
  }
});
```

This example shows how to add a signal/notification that the input is invalid

```javascript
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