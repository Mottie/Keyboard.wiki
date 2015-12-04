Sections:
<a href="#getobject">Get keyboard Object</a> |
<a href="#openkeyboard">Open keyboard</a> |
<a href="#addcontent"></a> |
<a href="#typingcontent"></a> |
<a href="#enabledisable"></a>

<a name="getobject"></a>
## Get the keyboard object

The following methods are equivalent:

```javascript
var keyboard = $('#keyboard').getkeyboard();
var keyboard = $('#keyboard').data('keyboard');
```

The examples below use the following button HTML

```html
<button class="open">Open Keyboard</button>
```

<a name="openkeyboard"></a>
## Open the keyboard

Open the keyboard by clicking on a button:

```javascript
$('button.open').click(function(){
  $('#keyboard').getkeyboard().reveal();
});
```

<a name="addcontent"></a>
## Open keyboard, then immediately add content

```javascript
$('button.open').click(function(){
  var keyboard = $('#keyboard').getkeyboard();
  keyboard
    .reveal()
    .insertText('Hello, my name is Inigo Montoya. You killed my father, prepare to die!');
});
```

<a name="typingcontent"></a>
## Open keyboard, then simulate typing in content

This needs the typing extension loaded and initialized - see the [[Setup]] page for more details.

```javascript
$('button.open').click(function(){
  var keyboard = $('#keyboard').getkeyboard();
  keyboard
    .reveal()
    .typeIn('As you wish!', 500, function(kb) {
      // do something after text is added (kb = keyboard)
      // kb.accept(); // close keyboard and accept changes
    });
});
```

<a name="enabledisable"></a>
### Dynamically enable or disable the keyboard keys & input

Add a `{toggle}` button to your keyboard, or if your keyboard is always open, you can add an external button to toggle the keyboard state:

```js
$('button.toggle').click(function(){
  var keyboard = $('#keyboard').getkeyboard();
  // if keyboard.enable = false, all keys & preview will be disabled
  keyboard.enable = !keyboard.enable;
  keyboard.toggle();
});
```

***
Wiki Pages: [[Home]] | [[FAQ]] | [[Setup]] | [[Usage]] | [[Options]] ( [[Layout]], [[Language]], [[Usability]], [[Actions]] ) | [[Methods]] | [[Theme]] | [[Log]]
