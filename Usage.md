Wiki Pages: [[Home]] | [[FAQ]] | [[Setup]] | [[Usage]] | [[Options]] ( [[Layout]], [[Language]], [[Useability]], [[Actions]] ) | [[Methods]] | [[Theme]] | [[Log]]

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

## Open the keyboard

Open the keyboard by clicking on a button:

```javascpript
$('button.open').click(function(){
  $('#keyboard').getkeyboard().reveal();
});
```

## Open keyboard, then immediately add content

```javascpript
$('button.open').click(function(){
  var keyboard = $('#keyboard').getkeyboard();
  keyboard
    .reveal()
    .insertText('Hello, my name is Inigo Montoya. You killed my father, prepare to die!');
});
```

## Open keyboard, then simulate typing in content

This needs the typing extension loaded and initialized - see the [[Setup]] page for more details.

```javascpript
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