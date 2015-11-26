
## **Q: Is there an easy way to change the size of the keyboard?**

### A: Yes! Change the css. In the keyboard.css file look for these lines:

```css
.ui-keyboard div { font-size: 1.1em; }
.ui-keyboard-button { height: 2em; width: 2em; margin: .1em; cursor: pointer; }
```

* The default font-size of 1.1em (110% of the set font size on the page) will also adjust the overall size of the keyboard. If the font size isn't the problem, then you can adjust the button size in the second line of css to change that size.

## **Q: How can I contribute a keyboard layout?**

### A: I'm glad you asked! Details can be found on the [[Contributing]] page.

## **Q: Why do key presses lay (get delayed) while typing on my mobile device?

### A: The mousewheel plugin interferes somehow and behaves as if a mousewheel were available. Completely remove the mousewheel plugin to fix this problem (ref: [#379](https://github.com/Mottie/Keyboard/issues/379) & [#411](https://github.com/Mottie/Keyboard/issues/411)).

***
Wiki Pages: [[Home]] | [[FAQ]] | [[Setup]] | [[Usage]] | [[Options]] ( [[Layout]], [[Language]], [[Usability]], [[Actions]] ) | [[Methods]] | [[Theme]] | [[Log]]
