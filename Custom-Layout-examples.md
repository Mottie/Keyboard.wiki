Here are some custom layout examples. See the CustomLayout section on the [[Layout]] page on how to implement this.

Sections: <a href="#iPadStyle">iPad style</a>

## <a name="iPadStyle">**iPad style**</a>

A normal keyboard and a keyboard for email input fields based on the one from the iPad.

	display: {
		'bksp': '←',
		'accept': 'Klaar',
		'meta1': 'ABC',
		'meta2': '⇑',
		'meta3': '⇑',
		'meta4': '.?123',
		'meta5': '#+='
	},

	layout: 'custom',

	customLayout: {

		normal: {
			'default': [
				'q w e r t y u i o p {bksp}',
				'a s d f g h j k l',
				'{meta3} z x c v b n m , .',
				'{meta4} {space} {accept}'
			],
			'meta1': [
				'q w e r t y u i o p {bksp}',
				'a s d f g h j k l',
				'{meta3} z x c v b n m , .',
				'{meta4} {space} {accept}'
			],
			'meta2': [
				'q w e r t y u i o p {bksp}',
				'a s d f g h j k l',
				'{meta3} z x c v b n m , .',
				'{meta4} {space} {accept}'
			],
			'meta3': [
				'Q W E R T Y U I O P {bksp}',
				'A S D F G H J K L',
				'{meta2} Z X C V B N M ! ?',
				'{meta4} {space} {accept}'
			],
			'meta4': [
				'1 2 3 4 5 6 7 8 9 0 {bksp}',
				'- / : ; ( ) € & @',
				'{meta5} . , ? ! \' "',
				'{meta1} {space} {accept}'
			],
			'meta5': [
				'[ ] { } # % ^ * + = {bksp}',
				'_ \\ | ~ < > $ £ ¥',
				'{meta4} . , ? ! \' "',
				'{meta1} {space} {accept}'
			]
		},

		email: {
			'default': [
				'q w e r t y u i o p {bksp}',
				'a s d f g h j k l',
				'{meta3} z x c v b n m @ .',
				'{meta4} {space} _ - {accept}'
			],
			'meta1': [
				'q w e r t y u i o p {bksp}',
				'a s d f g h j k l',
				'{meta3} z x c v b n m @ .',
				'{meta4} {space} _ - {accept}'
			],
			'meta2': [
				'q w e r t y u i o p {bksp}',
				'a s d f g h j k l',
				'{meta3} z x c v b n m @ .',
				'{meta4} {space} _ - {accept}'
			],
			'meta3': [
				'Q W E R T Y U I O P {bksp}',
				'A S D F G H J K L',
				'{meta2} Z X C V B N M @ .',
				'{meta4} {space} _ - {accept}'
			],
			'meta4': [
				'1 2 3 4 5 6 7 8 9 0 {bksp}',
				'` | { } % ^ * / \'',
				'{meta5} $ & ~ # = + .',
				'{meta1} {space} ! ? {accept}'
			],
			'meta5': [
				'[ ] { } ‹ › ^ * " , {bksp}',
				'\\ | / < > $ £ ¥ •',
				'{meta4} € & ~ # = + .',
				'{meta1} {space} ! ? {accept}'
			]
		}

	}