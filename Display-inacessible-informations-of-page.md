# Display inacessible informations of page

The intent of this resource is force the screen reader display informations of page that the browser and screen reader may be not display for user nativelly.

## How its work?

### Display keyboard shortcuts of page

The most of browsers has support for keyboard shortcuts, using the [`acesskey` attribute](https://developer.mozilla.org/pt-BR/docs/Web/HTML/Global_attributes/accesskey), but the most of browser that has support for keyboard shortcuts not display by default the keyboard shorcuts for user.

The library create a list of keyboard shortcuts of page with the required modifier key of browser and the description of element, the location of this list can be defined by developer or if not defined will be the final of page. The final of page has chosen to not display the list of keyboarch shortcut to user for every resquest, because this can disrupt user navigation. To define the location of the list with keyboard shortcuts of page create a element with the [`id` attribute](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/id) with `container-shortcuts` value.

### Display the `title` attribute of element

The most of screen readers not display by default the [`title` attribute](https://developer.mozilla.org/pt-BR/docs/Web/HTML/Global_attributes/title) for element.

> A few weeks ago I spent some time using screenreaders like a blind person would. I used the most popular commercial screenreader JAWS and the most popular free alternative NVDA. It was an incredibly enlightening experience and I learned a lot ([here’s a list of what I learned](https://silktide.com/things-i-learned-by-pretending-to-be-blind-for-a-week/)). One of the main things I noticed is that the title attribute isn’t read aloud, AT ALL.  
Retrieved from [Silktide](https://silktide.com/i-thought-title-text-improved-accessibility-i-was-wrong/)

The library add a [`span`](https://www.w3.org/wiki/HTML/Elements/span) with the content of `title` attribute of element and hide it.

### Display the cell header of data cell

The library makes table headers be spoken before every cell, adding a `span` with the content of cell header in data cell when it has `headers` attribute.

### Display the language of page

The library add a `span`, with the name of language, after and before the element, but it can't force the screen reader to change the speech language.

### Display the attributes of link

### Display the role of element

### Display the state of element

### Display the drag-and-drop attributes of element