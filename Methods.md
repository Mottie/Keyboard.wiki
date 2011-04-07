Wiki Pages: [[Home]] | [[FAQ]] | [[Setup]] | [[Options]] ( [[Layout]], [[Language]], [[Useability]], [[Actions]] ) | [[Methods]] | [[Theme]] | [[Log]]

**Callbacks &amp; Events**

`visible`, `hidden`, `change`, `canceled` or `accepted` callbacks - [Function] callback function called

* Callbacks / Triggered Events:

    * `accepted` - Event called when the accept button on the virtual keyboard is pressed
    * `canceled` - Event called when the virtual keyboard was closed without accepting any changes.
    * `change` - Event called when there is a change in the virtual keyboard input (key clicked or manual input).
    * `hidden` - Event called when the virtual keyboard is hidden.
    * `visible` - Event called when the virtual keyboard is visible.

* Add a function to any or all of these callbacks in the initialization code as seen in the example below.
* `e` is the event variable - `e.target` is the same object as `el`.
* `el` in the example below is the `#keyboard` object (non-jQuery object). Use value to get the input/textarea content. Use `el.keyboard` to access the popup keyboard object.
```javascript
  // Using Callbacks
  $('#keyboard').keyboard({
    accepted : function(e, el){ alert('The content "' + el.value + '" was accepted!'); }
  });

  // Using triggered events - set up to target all inputs on the page!
  $('.ui-keyboard-input').bind('accepted', function(e, el){
    var txt = 'Input ID of ' + el.id + ' has the accepted content of ' + el.value;
    alert(txt);
  });
```