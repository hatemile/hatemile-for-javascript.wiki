# Enable all functionality of page available from a keyboard

The intent of this resource of HaTeMiLe is provide all functionality of page available from a keyboard interface, to comply the [Guideline 2.1.1 Keyboard Accessible of Web Content Accessibility Guidelines (WCAG) 2.0](https://www.w3.org/TR/WCAG20/#keyboard-operation).

To understand the importance of this guideline, read its intention:

> When content can be operated through a keyboard or alternate keyboard, it is operable by people with no vision (who cannot use devices such as mice that require eye-hand coordination) as well as by people who must use alternate keyboards or input devices that act as keyboard emulators. Keyboard emulators include speech input software, sip-and-puff software, on-screen keyboards, scanning software and a variety of assistive technologies and alternate keyboards. Individuals with low vision also may have trouble tracking a pointer and find the use of software much easier (or only possible) if they can control it from the keyboard.  
_Retrieved from [Understanding Success Criterion 2.1.1 of WCAG 2.0](https://www.w3.org/TR/UNDERSTANDING-WCAG20/keyboard-operation-keyboard-operable.html)_

## How it works?

The library found a inacessible element when it has a mouse event and hasn't a like keyboard event, in JavaScript are two common styles to set a event in element: the [generalized addEventListener()](https://developer.mozilla.org/en-US/docs/Web/API/EventTarget/addEventListener) and a [set of specific on-event handlers](https://developer.mozilla.org/en-US/docs/Web/Guide/Events/Event_handlers). The DOM on-event handlers can be detected by attribute of [Document Object Model (DOM)](https://developer.mozilla.org/en-US/docs/Glossary/DOM) element like `element.onclick`, `element.onmouseover` or `element.ondrag`, but a event added by `addEventListener` method still not be detected natively, therefore you must add the JavaScript files **js/common.js** and **js/eventlistener.js** in page before any JavaScript code, to override the `addEventListener` method still detect events added.

The following table show the mouse events and your equivalent keyboard events.

| Mouse event                                                                  | Keyboard event                                                                 | Action of keyboard event                                                                                                                                                                                      |
|------------------------------------------------------------------------------|--------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [`mousedown`](https://developer.mozilla.org/en-US/docs/Web/Events/mousedown) | [`keydown`](https://developer.mozilla.org/en-US/docs/Web/Events/keydown)       | If the key downed is <kbd>Enter</kbd> then call the `mousedown` event.                                                                                                                                        |
| [`mouseup`](https://developer.mozilla.org/en-US/docs/Web/Events/mouseup)     | [`keyup`](https://developer.mozilla.org/en-US/docs/Web/Events/keyup)           | If the key upped is <kbd>Enter</kbd> then call the `mouseup` event.                                                                                                                                           |
| [`click`](https://developer.mozilla.org/en-US/docs/Web/Events/click)         | [`keypress`](https://developer.mozilla.org/en-US/docs/Web/Events/keypress)     | If the key pressed is <kbd>Enter</kbd> then call the `click` event.                                                                                                                                           |
| [`dblclick`](https://developer.mozilla.org/en-US/docs/Web/Events/dblclick)   | `keypress`                                                                     | If the key pressed is <kbd>Enter</kbd> then call the `dblclick` event.                                                                                                                                        |
| [`mouseover`](https://developer.mozilla.org/en-US/docs/Web/Events/mouseover) | [`focus`](https://developer.mozilla.org/en-US/docs/Web/Events/focus)           | Call the `mouseover` event.                                                                                                                                                                                   |
| [`mouseout`](https://developer.mozilla.org/en-US/docs/Web/Events/mouseout)   | [`blur`](https://developer.mozilla.org/en-US/docs/Web/Events/blur)             | Call the `mouseout` event.                                                                                                                                                                                    |
| [`drag`](https://developer.mozilla.org/en-US/docs/Web/Events/drag)           | `keydown` and `keyup`                                                          | If the key pressed is <kbd>Space</kbd> then call the `dragend` event of all dragged elements, unset all dragged elements has dragged, set the element has dragged and call the `drag` and `dragstart` events. |
| [`dragstart`](https://developer.mozilla.org/en-US/docs/Web/Events/dragstart) | `keydown` and `keyup`                                                          | If the key pressed is <kbd>Space</kbd> then call the `dragend` event of all dragged elements, unset all dragged elements has dragged, set the element has dragged and call the `drag` and `dragstart` events. |
| [`dragenter`](https://developer.mozilla.org/en-US/docs/Web/Events/dragenter) | `focus`                                                                        | If has a element dragged then call the `dragenter` event.                                                                                                                                                     |
| [`dragleave`](https://developer.mozilla.org/en-US/docs/Web/Events/dragleave) | `blur`                                                                         | If has a element dragged then call the `dragleave` event.                                                                                                                                                     |
| [`dragover`](https://developer.mozilla.org/en-US/docs/Web/Events/dragover)   | `focus`                                                                        | If has a element dragged then call the `dragenter` event.                                                                                                                                                     |
| [`dragend`](https://developer.mozilla.org/en-US/docs/Web/Events/dragend)     | `keypress`                                                                     | If the key pressed is <kbd>Esc</kbd> then call the `dragend` event and unset all dragged elements has dragged.                                                                                                |
| [`drop`](https://developer.mozilla.org/en-US/docs/Web/Events/drop)           | `keydown` and `keyup`                                                          | If the key pressed is <kbd>Enter</kbd> and has a element dragged then call the `dragend` event of all dragged elements, unset all dragged elements has dragged and call the `drop` event.                     |

## How to use?

1. Add JavaScript files **js/common.js** and **js/eventlistener.js**, before any JavaScript code;
2. Add JavaScript files **js/hatemile/util/CommonFunctions.js**, **js/hatemile/util/html/vanilla/VanillaHTMLDOMParser.js** (or **js/hatemile/util/html/jquery/JQueryHTMLDOMParser.js**), **js/hatemile/util/html/vanilla/VanillaHTMLDOMTextNode.js**, **js/hatemile/util/html/vanilla/VanillaHTMLDOMElement.js** and **js/hatemile/implementation/AccessibleEventImplementation.js**;
3. Add a JavaScript file or include the following code before the end of __body__(`</body>`):  
```javascript
// Instaciate the HTML Parser.
var htmlParser = new hatemile.util.html.vanilla.VanillaHTMLDOMParser(window.document);

// ...

// Instaciate the hatemile.implementation.AccessibleEventImplementation class to improve the accessibility, making elements events available from a keyboard.
var acessibleEvent = new hatemile.implementation.AccessibleEventImplementation(htmlParser);
// Make all mousedown, mouseup, click and dblclick events of page available from a keyboard.
acessibleEvent.makeAccessibleAllClickEvents();
// Make all mouseover and mouseout events of page available from a keyboard.
acessibleEvent.makeAccessibleAllHoverEvents();
// Make all drag, dragstart, dragenter, dragleave, dragover, dragend and dblclick events of page available from a keyboard.
acessibleEvent.makeAccessibleAllDragandDropEvents();
```