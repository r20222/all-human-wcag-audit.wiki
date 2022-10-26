## Lighthouse test 9292.nl

Ik heb een lighthouse test gedaan op de website van 9292.nl en dit is de score:

![image](https://user-images.githubusercontent.com/101579892/197477438-06654530-2c7b-4191-a421-fec5bae496da.png)
![image](https://user-images.githubusercontent.com/101579892/197477517-4f4e7372-9e0e-4856-ac3a-7d5330ffcfa0.png)

### Dit zijn de problemen:

**[aria-*] attributes do not match their roles**

Zoals ik het nu bergijp wordt bij het icoontje van storingen niet aangegeven wat dit icoontje inhoud voor mensen die een screenreader gebruiken. Ik heb dit nu ook met een screenreader uitgeprobeerd en die leest daar 32 (en allemaal tab list etc). Het gaat hier om storingen in het OV dus zou fijn zijn als dat er dan ook bij vermeld wordt ipv alleen 32. Ik denk dat hier role="button" toegevoegd moet worden, en role="tab" weggehaald moet worden. 

**Background and foreground colors do not have a sufficient contrast ratio.**

De letters in kleuren met laag contrast zijn moeilijk of misschien zelfs niet te lezen voor veel mensen. Wel heb ik bovenin de website een klein icoontje gevonden waarmee je als je daar op drukt het contrast kan verhogen. 


### Dit zijn de dingen die goed uit de test zijn gekomen:

**[aria-hidden="true"] is not present on the document <body>**

Dit betekent dat er geen onderdelen worden verborgen voor de screenreader.

**[role]s have all required [aria-*] attributes**

de roles hebben allemaal de benodigde atributen.

**Elements with an ARIA [role] that require children to contain a specific [role] have all required children.**

de roles worden juist ingezet bij parents met children.

**[role]s are contained by their required parent element**

de roles staan in de juiste elementen.

**[role] values are valid**

de role waarden zijn geldig.

**[aria-*] attributes have valid values**

de aria atributen hebben waardige values.

**[aria-*] attributes are valid and not misspelled**

Er zijn geen spellingsfouten bij aria atributen.

**Buttons have an accessible name**

Ik begrijp hieruit dat de name attribute een duidelijke beschrijvende naam heeft die bij de button hoort.

**ARIA IDs are unique**

Elke ID die een aria heeft is uniek en word alleen gebruikt voor die specifieke aria.

**Image elements have [alt] attributes**

De img elementen hebben allemaal een alt attribute. Daar staat een beschrijving in voor de screen reader, of niet, dan slaat de screenreader die over.

**Form elements have associated labels**

De form elementen hebben allemaal een label die erbij hoort. Hier staat bijv. de opties die je kunt aandrukken. Bekijk de W3Schools voorbeeld over labels code hieronder: 

```HTML
<form action="/action_page.php">
  <input type="radio" id="html" name="fav_language" value="HTML">
  <label for="html">HTML</label><br>
  <input type="radio" id="css" name="fav_language" value="CSS">
  <label for="css">CSS</label><br>
  <input type="radio" id="javascript" name="fav_language" value="JavaScript">
  <label for="javascript">JavaScript</label><br><br>
  <input type="submit" value="Submit">
</form>
```

**[user-scalable="no"] is not used in the <meta name="viewport"> element and the [maximum-scale] attribute is not less than 5.**

Dit betekent dat de website wel responsive is.

**button, link, and menuitem elements have accessible names**

De namen van deze elementen zijn toegankelijk voor screenreaders.

**[aria-hidden="true"] elements do not contain focusable descendents**

Hierdoor mist iemand die tab gebruikt of screenreader niks.

**The page contains a heading, skip link, or landmark region**

er word een heading gebruikt, een skip link of een landmark region. landmark is nav of main of header of footer.

**Document has a <title> element**

Doordat het document een title element heeft kan je die naam makkelijk bovenin de browser zien.

**[id] attributes on active, focusable elements are unique**

De id's worden maar 1 keer gebruikt en zijn uniek.

**<html> element has a [lang] attribute**

Hierdoor weet de browser in welke taal het geschreven is.

**<html> element has a valid value for its [lang] attribute**

De waarde van lang klopt dus met een echte taal, bijv. nl.

**Links have a discernible name**

de links hebben een onderscheidende naam.

**Lists contain only <li> elements and script supporting elements (<script> and <template>).**

de lists kloppen.

**List items (``` <li>```) are contained within ``` <ul>``` or ``` <ol>``` parent elements**

Dit is fijn, want dan weet de browser of er bulletpoints moeten komen of dat de list genummerd moet worden.

**No element has a [tabindex] value greater than 0**

hierdoor word het eerste resultaat niet overgeslagen.

**[lang] attributes have a valid value**

Overal waar het lang element is toegevoegd heeft het een waardige waarde.

**Heading elements appear in a sequentially-descending order**

De headings lopen in goede volgorde.