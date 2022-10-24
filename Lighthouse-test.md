## Lighthouse test 9292.nl

Ik heb een lighthouse test gedaan op de website van 9292.nl en dit is de score:

![image](https://user-images.githubusercontent.com/101579892/197477438-06654530-2c7b-4191-a421-fec5bae496da.png)
![image](https://user-images.githubusercontent.com/101579892/197477517-4f4e7372-9e0e-4856-ac3a-7d5330ffcfa0.png)

### Dit zijn de problemen:

**[aria-*] attributes do not match their roles**
Zoals ik het nu bergijp wordt bij het icoontje van storingen niet aangegeven wat dit icoontje inhoud voor mensen die een screenreader gebruiken.

**Background and foreground colors do not have a sufficient contrast ratio.**

De letters in kleuren met laag contrast zijn moeilijk of misschien zelfs niet te lezen voor veel mensen.


### Dit zijn de dingen die goed uit de test zijn gekomen:

[aria-hidden="true"] is not present on the document <body>

[role]s have all required [aria-*] attributes

Elements with an ARIA [role] that require children to contain a specific [role] have all required children.

[role]s are contained by their required parent element

[role] values are valid

[aria-*] attributes have valid values

[aria-*] attributes are valid and not misspelled

Buttons have an accessible name

ARIA IDs are unique

Image elements have [alt] attributes

Form elements have associated labels

[user-scalable="no"] is not used in the <meta name="viewport"> element and the [maximum-scale] attribute is not less than 5.

button, link, and menuitem elements have accessible names

[aria-hidden="true"] elements do not contain focusable descendents

The page contains a heading, skip link, or landmark region

Document has a <title> element

[id] attributes on active, focusable elements are unique

<html> element has a [lang] attribute

<html> element has a valid value for its [lang] attribute

Links have a discernible name

Lists contain only <li> elements and script supporting elements (<script> and <template>).

List items (<li>) are contained within <ul> or <ol> parent elements

No element has a [tabindex] value greater than 0

[lang] attributes have a valid value

Heading elements appear in a sequentially-descending order