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

| Attributes begin with | Has prefixes and suffixes? | The content |
|-----------------------|----------------------------|-------------|
| `attribute-title-` | Yes | The content of `title` attribute. |


### Display the cell header of data cell

| Attributes begin with | Has prefixes and suffixes? | The content |
|-----------------------|----------------------------|-------------|
| `attribute-headers-` | Yes | The content of elements with it `id` attribute in [`headers` attribute](https://developer.mozilla.org/pt-BR/docs/Web/HTML/Element/th#attr-headers). |

### Display the language of page

> Identifying the language of the document is important for a number of reasons:
> * It allows braille translation software to substitute control codes for accented characters, and insert control codes necessary to prevent erroneous creation of Grade 2 braille contractions.
> * Speech synthesizers that support multiple languages will be able to orient and adapt to the pronunciation and syntax that are specific to the language of the page, speaking the text in the appropriate accent with proper pronunciation.
> * Marking the language can benefit future developments in technology, for example users who are unable to translate between languages themselves will be able to use machines to translate unfamiliar languages.
> * Marking the language can also assist user agents in providing definitions using a dictionary.
>
> Retrieved from [Techniques for WCAG 2.0](https://www.w3.org/TR/WCAG20-TECHS/H57.html)

The most of screen readers not change the speech language and the library can't force the screen reader to change the speech language, but the library try help the user to identify the language and to translate it.

| Attributes begin with | Has prefixes and suffixes? | The content |
|-----------------------|----------------------------|-------------|
| `attribute-language-` | Yes | The content is the value of attribute that begin with `language-` and end with the value of [`lang` attribute](https://developer.mozilla.org/pt-BR/docs/Web/HTML/Global_attributes/lang). |

### Display the attributes of link

#### Display when the link open a new window or tab

> The objective of this technique is to provide a warning before automatically opening a new window or tab. Opening new windows automatically when a link is activated can be disorienting for people who have difficulty perceiving visual content, and for some people with cognitive disabilities, if they are not warned in advance. Providing a warning allows the user to decide it they want to leave the current window, and the warning will help them find their way back, if they do decide they would like to go to the new window. It will help them understand that the "back" button will not work and that they have to return to the last window they had open, in order to find their previous location.  
Retrieved from [G201: Giving users advanced warning when opening a new window - Techniques for WCAG 2.0](https://www.w3.org/TR/WCAG20-TECHS/G201.html)

| Attributes begin with | Has prefixes and suffixes? | The content |
|-----------------------|----------------------------|-------------|
| `attribute-target-` | No | The content is the value of configuration attribute. |

#### Display when the link is to download a file

| Attributes begin with | Has prefixes and suffixes? | The content |
|-----------------------|----------------------------|-------------|
| `attribute-download-` | No | The content is the value of configuration attribute. |

#### Display the URL of link

| Attributes begin with | Has prefixes and suffixes? | The content |
|-----------------------|----------------------------|-------------|
| `attribute-href-` | Yes | The content is the value of [`href` attribute](https://developer.mozilla.org/pt-BR/docs/Web/HTML/Element/a#attr-href). |

### Display the role of element

| Attributes begin with | Has prefixes and suffixes? | The content |
|-----------------------|----------------------------|-------------|
| `attribute-role-` | Yes | The content is the value of attribute that begin with `role-` and end with the value of [`role` attribute](https://www.w3.org/wiki/PF/XTech/HTML5/RoleAttribute). |

### Display the state of element

### Display the drag-and-drop attributes of element