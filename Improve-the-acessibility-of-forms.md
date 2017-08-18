# Improve the acessibility of forms

## How its work?

### Mark invalid fields

> The objective of this technique is to provide assistance in correcting input errors where the information supplied by the user is not accepted. When users enter data input that is validated, and input errors are detected, information about the nature and location of the input error is provided in text to enable the users to identify the problem. One approach is to use client-side validation and provide an alert dialog box that describes the error immediately when users enter invalid data in field. Another approach, using server-side validation, is to re-display the form (including any previously entered data), and a text description at the top of the page that indicates the fact that there was an error, describes the nature of the problem, and provides ways to easily locate the field(s) with a problem.  
Retrieved from [G85: Providing a text description when user input falls outside the required format or values - Techniques for WCAG 2.0](https://www.w3.org/TR/WCAG-TECHS/G85.html)

### Mark required field

> The objective of this technique is to provide a clear indication that a specific form control in a Web application or form is required for successful data submission. A symbol or text indicating that the control is required is programmatically associated with the field by using the label element, or the legend for groups of controls associated via fieldset. If a symbol is used, the user is advised of its meaning before the first use.  
Retrieved from [H90: Indicating required form controls using label or legend - Techniques for WCAG 2.0](https://www.w3.org/TR/WCAG-TECHS/H90.html)

### Mark the range of fields

> The objective of this technique is to help the user avoid input errors by informing them ahead of time about restrictions on the format of data that they must enter. Instructions on such restrictions are provided at the top of forms. This technique works best for forms that have a small number of fields or those where many form fields require data in the same format. In these cases, it is more efficient to describe the format once in instructions at the top of the form rather than repeating the same information for each field that has the same restricted format requirement.  
Retrieved from [G184: Providing text instructions at the beginning of a form or set of fields that describes the necessary input - Techniques for WCAG 2.0](https://www.w3.org/TR/WCAG-TECHS/G184.html)

### Mark autocomplete fields