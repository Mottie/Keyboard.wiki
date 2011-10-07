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
      accepted : function(e, keyboard, el){ alert('The content "' + el.value + '" was accepted!'); }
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