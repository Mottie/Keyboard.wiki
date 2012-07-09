Wiki Pages: [[Home]] | [[FAQ]] | [[Setup]] | [[Usage]] | [[Options]] ( [[Layout]], [[Language]], [[Useability]], [[Actions]] ) | [[Methods]] | [[Theme]] | [[Log]]

## **display** - [Object]

* Button language / symbol options
* Change the displayed button text by modifying the value, in the 'key':'value' pair, with the text or symbol you want to use.
* The value portion can have another colon ":" inside (e.g. `'\u21e5:Tab'`). Anything left of the colon will appear on the virtual keyboard button. Anything to the right will be added to the title and appear while hovering over the button.
* The default values are shown in the following list. The abbreviated names contain only a symbol so as to fit the layout style as desired:

    * `'a'      : '\u2714:Accept (Shift-Enter)'` - Alternate accept button - unicode for check mark symbol
    * `'accept' : 'Accept:Accept (Shift-Enter)'` - Accept button text
    * `'alt'    : 'AltGr:Alternate Graphemes'` - Alt button text (AltGr is for international key sets)
    * `'b'      : '\u2190:Backspace'` - Alternate backspace button - unicode for left arrow. Same as &larr;
    * `'bksp'   : 'Bksp:Backspace'` - Backspace button text
    * `'c'      : '\u2716:Cancel (Esc)'` - Alternate cancel button - unicode for big X
    * `'cancel' : 'Cancel:Cancel (Esc)` - Cancel button text
    * `'clear'  : 'C:Clear'` - Clear window content (used in num pad)
    * `'combo'  : '\u00f6:Toggle Combo Keys'` - Toggle combo (diacritic) key
    * `'dec'    : '.:Decimal'` - Decimal point for num pad (optional), change '.' to ',' for European format
    * `'e'      : '\u21b5:Enter'` - Alternate enter button - unicode for down, then left arrow (enter symbol)
    * `'enter'  : 'Enter:Enter'` - Enter button text
    * `'lock'   : '\u21ea Lock:Caps Lock'` - Caps lock button - unicode for double lined up arrow
    * `'s'      : '\u21e7:Shift'` - Alternate shift button - unicode for a thick up arrow
    * `'shift'  : 'Shift:Shift'` - Shift button text
    * `'sign'   : '\u00b1:Change Sign'` - Change sign (used in num pad) - unicode for a +- symbol
    * `'space'  : '&nbsp;:Space'` - Space button text
    * `'t'      : '\u21e5:Tab'` - Alternate tab button - unicode for right arrow to bar (used since only one directional tabs available)
    * `'tab'    : '\u21e5 Tab:Tab'` - Tab button text (Note: \u21b9 is the true tab symbol (left & right arrows) but not used here)

## **wheelMessage** - [String]

* Message to tell users about the hidden feature.
* This message is only added when a key on the keyboard is hovered over.
* The text is added to the title attribute of the key, so if you want to have a tooltip attached to it. You will probably need a 'live' tooltip that targets the 'ui-keyboard-button' class.
* Default message is `'Use mousewheel to see other keys'`.

Wiki Pages: [[Home]] | [[FAQ]] | [[Setup]] | [[Usage]] | [[Options]] ( [[Layout]], [[Language]], [[Useability]], [[Actions]] ) | [[Methods]] | [[Theme]] | [[Log]]