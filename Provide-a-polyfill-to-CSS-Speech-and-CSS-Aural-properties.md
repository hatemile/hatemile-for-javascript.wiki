# Provide a polyfill to CSS Speech and CSS Aural properties

The intent of this resource is provide a polyfill to [CSS Speech](https://www.w3.org/TR/css3-speech/) and [CSS Aural](https://www.w3.org/TR/CSS21/aural.html) properties, because the most of browsers still not support them properties.

## How it works?

### [The `speak` property](https://www.w3.org/TR/css3-speech/#speaking-props-speak)

> The ‘speak’ property determines whether or not to render text aurally.

#### The `none` value of `speak` property

> This value causes an element (including pauses, cues, rests and actual content) to not be rendered (i.e., the element has no effect in the aural dimension).

To support this, the library hide the text from screen-reader, setting the attributes [`aria-hidden`](https://www.w3.org/TR/wai-aria/states_and_properties#aria-hidden) with `true` value and [`role`](https://www.w3.org/wiki/PF/XTech/HTML5/RoleAttribute) with [`presentation`](https://www.w3.org/TR/wai-aria/roles#presentation) value.

#### The `normal` value of `speak` property

> The element is rendered aurally (regardless of its ‘display’ value and the ‘display’ and ‘speak’ values of its ancestors).

To support this, the library remove the attributes `aria-hidden` and `role` with `presentation` value.

#### The `spell-out` value of `speak` property

> Spells the text one letter at a time (useful for acronyms and abbreviations).

To support this, the library add a _space_ between each letter, isolating all letter in [`span`](https://www.w3.org/wiki/HTML/Elements/span) and adding a `span` with _space_ after it. To not show the _spaces_ added by library in screen, load the stylesheet *css/hide_changes.css* in page.

### [The `speak-punctuation` property](https://www.w3.org/TR/CSS21/aural.html#propdef-speak-punctuation)

> This property specifies how punctuation is spoken.

#### The `code` value of `speak-punctuation` property

> Punctuation such as semicolons, braces, and so on are to be spoken literally.

To support this, the library add the name of punctuation symbol, isolating all punctuations symbols in `span`, hiding it setting the attributes `aria-hidden` with `true` value and `role` with `presentation` and adding a `span` with the name of punctuation symbol after it. To not show the name of punctuation symbol in screen, load the stylesheet *css/hide_changes.css* in page.

#### The `none` value of `speak-punctuation` property

> Punctuation is not to be spoken, but instead rendered naturally as various pauses.

To support this, the library hide the punctuation symbols from screen-reader, isolating all punctuations symbols in `span` and hiding it setting the attributes `aria-hidden` with `true` value and `role` with `presentation`.

### [The `speak-numeral` property](https://www.w3.org/TR/CSS21/aural.html#propdef-speak-numeral)

> This property controls how numerals are spoken.

#### The `digits` value of `speak-numeral` property

> Speak the numeral as individual digits. Thus, "237" is spoken "Two Three Seven".

To support this, the library add a _space_ between each digit, isolating all digits in `span` and adding a `span` with _space_ after it. To not show the _spaces_ added by library in screen, load the stylesheet *css/hide_changes.css* in page.

#### The `continuous` value of `speak-numeral` property

> Speak the numeral as a full number. Thus, "237" is spoken "Two hundred thirty seven". Word representations are language-dependent.

To support this, the library redo the changes of [the `digits` value](#the-digits-value-of-speak-numeral-property), removing all `span` between digits and joining all digits isolated in `span`.

### [The `speak-header` property](https://www.w3.org/TR/CSS21/aural.html#propdef-speak-header)

> This property specifies whether table headers are spoken before every cell, or only before a cell when that cell is associated with a different header than the previous cell.

#### The `always` value of `speak-header` property

> The header is spoken before every pertinent cell.

To support this, the library prepend the content of header cell in data cell, prepending in [`td`](https://www.w3.org/wiki/HTML/Elements/td) with `headers` attribute a `span` with the content of the elements of list of ids of `headers` atribute.

#### The `once` value of `speak-header` property

> The header is spoken one time, before a series of cells.

To supporte this, the library redo the changes of [the `always` value](#the-always-value-of-speak-header-property), removing all `span` with the content of it header cell.

### [The `speak-as` property](https://www.w3.org/TR/css3-speech/#speaking-props-speak-as)

> The speak-as property determines in what manner text gets rendered aurally, based upon a predefined list of possibilities. 

#### The `normal` value of `speak-as` property

> Uses language-dependent pronunciation rules for rendering the element's content. For example, punctuation is not spoken as-is, but instead rendered naturally as appropriate pauses.

To support this the library redo the changes of [the `spell-out` value](#the-spell-out-value-of-speak-as-property), [the `literal-punctuation` value](#the-literal-punctuation-value-of-speak-as-property), [the `no-punctuation` value](#the-no-punctuation-value-of-speak-as-property) and [the `digits` value](#the-digits-value-of-speak-as-property).

#### The `spell-out` value of `speak-as` property

> Spells the text one letter at a time (useful for acronyms and abbreviations). In languages where accented characters are rare, it is permitted to drop accents in favor of alternative unaccented spellings. As as example, in English, the word "rôle" can also be written as "role". A conforming implementation would thus be able to spell-out "rôle" as "R O L E".

To support this, the library add a _space_ between each letter, isolating all letter in [`span`](https://www.w3.org/wiki/HTML/Elements/span) and adding a `span` with _space_ after it. To not show the _spaces_ added by library in screen, load the stylesheet *css/hide_changes.css* in page.

#### The `literal-punctuation` value of `speak-as` property

> Punctuation such as semicolons, braces, and so on is named aloud (i.e. spoken literally) rather than rendered naturally as appropriate pauses.

To support this, the library add the name of punctuation symbol, isolating all punctuations symbols in `span`, hiding it setting the attributes `aria-hidden` with `true` value and `role` with `presentation` and adding a `span` with the name of punctuation symbol after it. To not show the name of punctuation symbol in screen, load the stylesheet *css/hide_changes.css* in page.

#### The `no-punctuation` value of `speak-as` property

> Punctuation is not rendered: neither spoken nor rendered as pauses.

To support this, the library hide the punctuation symbols from screen-reader, isolating all punctuations symbols in `span` and hiding it setting the attributes `aria-hidden` with `true` value and `role` with `presentation`.

#### The `digits` value of `speak-as` property

> Speak numbers one digit at a time, for instance, "twelve" would be spoken as "one two", and "31" as "three one".

To support this, the library add a _space_ between each digit, isolating all digits in `span` and adding a `span` with _space_ after it. To not show the _spaces_ added by library in screen, load the stylesheet *css/hide_changes.css* in page.

## How to use?

1. Add JavaScript files **js/common.js** and **js/eventlistener.js**, before any JavaScript code;
2. Add JavaScript files **_locales/en_US/js/symbols.js**, **js/hatemile/util/CommonFunctions.js**, **js/hatemile/util/html/vanilla/VanillaHTMLDOMParser.js** (or **js/hatemile/util/html/jquery/JQueryHTMLDOMParser.js**), **js/hatemile/util/html/vanilla/VanillaHTMLDOMTextNode.js**, **js/hatemile/util/html/vanilla/VanillaHTMLDOMElement.js**, **js/hatemile/util/css/jscssp/JSCSSPParser.js**, **js/hatemile/util/css/jscssp/JSCSSPRule.js**, **js/hatemile/util/css/jscssp/JSCSSPDeclaration.js** and **js/hatemile/implementation/AccessibleCSSImplementation.js**;
3. Add a JavaScript file or include the following code before the end of __body__(`</body>`):  
```javascript
// Instaciate the HTML Parser.
var htmlParser = new hatemile.util.html.vanilla.VanillaHTMLDOMParser(document);
// Instaciate the CSS Parser.
var cssParser = new hatemile.util.css.jscssp.JSCSSPParser(document, location.href);

// ...

// Instaciate the hatemile.implementation.AccessibleCSSImplementation class.
var accessibleCSS = new hatemile.implementation.AccessibleCSSImplementation(htmlParser, cssParser, hatemile_configuration_symbols);
// Provide a polyfill to CSS Speech and CSS Aural of speak, speak-as, speak-numeral, speak-punctuation, speak-header.
accessibleCSS.provideAllSpeakProperties();
```