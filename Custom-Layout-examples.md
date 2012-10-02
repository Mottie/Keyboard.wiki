Here are some custom layout examples. See the CustomLayout section on the [[Layout]] page on how to implement this.

Sections: <a href="#iPadStyle">iPad style</a>

## <a name="iPadStyle">**iPad style**</a>

**Normal keyboard:**

	display: {
		'bksp': '←',
		'accept': 'return',
		'meta1': 'ABC',
		'meta2': '⇑',
		'meta3': '⇑',
		'meta4': '.?123',
		'meta5': '#+='
	},

	layout: 'custom',

	customLayout: {

		'default': [
			'q w e r t y u i o p {bksp}',
			'a s d f g h j k l {accept}',
			'{meta3} z x c v b n m , .',
			'{meta4} {space}'
		],
		'meta1': [
			'q w e r t y u i o p {bksp}',
			'a s d f g h j k l {accept}',
			'{meta3} z x c v b n m , .',
			'{meta4} {space}'
		],
		'meta2': [
			'q w e r t y u i o p {bksp}',
			'a s d f g h j k l {accept}',
			'{meta3} z x c v b n m , .',
			'{meta4} {space}'
		],
		'meta3': [
			'Q W E R T Y U I O P {bksp}',
			'A S D F G H J K L {accept}',
			'{meta2} Z X C V B N M ! ?',
			'{meta4} {space}'
		],
		'meta4': [
			'1 2 3 4 5 6 7 8 9 0 {bksp}',
			'- / : ; ( ) € & @ {accept}',
			'{meta5} . , ? ! \' "',
			'{meta1} {space}'
		],
		'meta5': [
			'[ ] { } # % ^ * + = {bksp}',
			'_ \\ | ~ < > $ £ ¥ {accept}',
			'{meta4} . , ? ! \' "',
			'{meta1} {space}'
		]
	}

**Email adres keyboard:**

	display: {
		'bksp': '←',
		'accept': 'return',
		'meta1': 'ABC',
		'meta2': '⇑',
		'meta3': '⇑',
		'meta4': '.?123',
		'meta5': '#+='
	},

	layout: 'custom',

	customLayout: {

		'default': [
			'q w e r t y u i o p {bksp}',
			'a s d f g h j k l {accept}',
			'{meta3} z x c v b n m @ .',
			'{meta4} {space} _ -'
		],
		'meta1': [
			'q w e r t y u i o p {bksp}',
			'a s d f g h j k l {accept}',
			'{meta3} z x c v b n m @ .',
			'{meta4} {space} _ -'
		],
		'meta2': [
			'q w e r t y u i o p {bksp}',
			'a s d f g h j k l {accept}',
			'{meta3} z x c v b n m @ .',
			'{meta4} {space} _ -'
		],
		'meta3': [
			'Q W E R T Y U I O P {bksp}',
			'A S D F G H J K L {accept}',
			'{meta2} Z X C V B N M @ .',
			'{meta4} {space} _ -'
		],
		'meta4': [
			'1 2 3 4 5 6 7 8 9 0 {bksp}',
			'` | { } % ^ * / \' {accept}',
			'{meta5} $ & ~ # = + .',
			'{meta1} {space} ! ?'
		],
		'meta5': [
			'[ ] { } ‹ › ^ * " , {bksp}',
			'\\ | / < > $ £ ¥ • {accept}',
			'{meta4} € & ~ # = + .',
			'{meta1} {space} ! ?'
		]

	}

