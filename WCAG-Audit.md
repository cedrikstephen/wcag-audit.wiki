# Atmosphere Studio WCAG Audit
Ik heb https://atmospherestudio-amsterdam.com/v2/ getest op de toegankelijkheid. Dit heb ik gedaan doormiddel van een Lighthouse test, maar ik heb ook handmatige testen uitgevoerd.

Atmosphere Studio is een Japanse kapperszaak in Amsterdam.

## Lighthouse Test
![image](https://github.com/user-attachments/assets/ec3ff770-3f64-4433-9058-6ec4def852b8)
<br>
![image](https://github.com/user-attachments/assets/d8eaec99-bda5-44d0-bc79-c7182a4bcc63)


### Problemen:<br>
**Elements use prohibited ARIA attributes**<br>
Aria-label hoort normaal gesproken bij interactieve elementen, zoals knoppen of links, om ze beter begrijpbaar te maken voor schermlezers. Als deze div-elementen niet interactief zijn (ze hebben geen knop- of link en doen niets als je erop klikt), is het gebruik van aria-label niet nodig en kan het verwarrend zijn. Schermlezers zouden denken dat deze elementen klikbaar zijn, terwijl dat niet het geval is.

_Je kan dit oplossen door de aria-label gewoon weg te halen._ <br>FOUT: `<div id="sb_cart" class="nav-item cart-header-module" aria-label="Cart menu">`<br>
GOED: `<div id="sb_cart" class="nav-item cart-header-module">`

**Background and foreground colors do not have a sufficient contrast ratio.**<br>
![image](https://github.com/user-attachments/assets/7959e581-710f-4785-873a-bdb293dac472)

Dit houdt in dat de contrastwaarde tussen de tekst en de achtergrond op sommige plekken te laag is. Voor de meesten is dit niet een probleem. Maar voor kleurenblinden kan dit totaal onleesbaar zijn.<br><br>
_Je kan dit oplossen door andere kleuren gebruiken die wel een hoge contrastwaarde hebben._

### Goede uitkomsten:<br>
Ook al hebben we bij het stukje hiervoor de aria labels fout gekeurd, valt het me wel op dat de meeste aria attributes op de juiste manier zijn gebruikt en geschreven.<br>
![image](https://github.com/user-attachments/assets/735519d8-929d-49fb-8534-974c248c56f0)
## Handmatige Test
De Lighthouse test geeft aan dat de volgende punten nog met de hand moeten worden getest:<br>
![image](https://github.com/user-attachments/assets/a58669f4-f0fd-457b-9afa-5b5dbbce2bdb)

**Wat betekenen deze punten?**<br>
**Interactive controls are keyboard focusable:** <br>Het is mogelijk om met je toetenbord naar elementen te springen.<br><br>
**Interactive elements indicate their purpose and state:** <br>Interactieve elementen geven duidelijk aan wat voor elementen he zijn en waar ze voor staan.<br><br>
**The page has a logical tab order:** <br>De volgorde van de pagina is semantisch. (eerst h1, daarna h2 etc.)<br><br>
**Visual order on the page follows DOM order:** <br>De focus volgorde is consistent met de visuele volgorde.<br><br>
**User focus is not accidentally trapped in a region:** <br>De gebruiker kan vrij navigeren op de website zonder vast te zitten in een pop-up scherm bijvoorbeeld.<br><br>
**The user's focus is directed to new content added to the page:** <br><br>
**HTML5 landmark elements are used to improve navigation:** <br>HTML elementen zoals header, main en footer zijn op de juiste manier gebruikt zodat je er makkelijker doorheen kan met een screenreader.<br><br>
**Offscreen content is hidden from assistive technology:** <br>Dit betekent dat er geen elementen zijn die alleen toegankelijk zijn voor screenreaders.<br><br>
**Custom controls have associated labels:** <br>Customs controls hebben labels zodat je weet wat de custom control doet.<br><br>
**Custom controls have ARIA roles:** <br>Custom controls zijn volledig toegankelijk gemaakt voor screenreaders<br><br>

### Keyboard test<br>
Als ik op de website met mijn keyboard probeer te navigeren, springt hij naar beneden. Hij hoort op dit moment naar de navigatie te gaan. Ik merk ook dat ik niet kan zien waar hij naartoe springt. Dit betekent dat outline:none is gebruikt in de code.<br><br>

### Screenreader test
Ik heb NVDA gebruikt om de screenreader test uit te voeren. De gehele pagina heeft geen koppen waardoor ik de H-knop op mijn toetsenbord niet kan gebruiken. Als ik over afbeeldingen gaat, heeft hij niet aan wat er op de afbeelding staat. Dit betekent dat er geen ALT atribuut is toegevoegd aan de image. Op de pagina staat ook een kaart, op deze kaart kan je in- en uitzoomen. Dit werkt wel volledig met de screenreader. De screenreader geeft ook goed aan wat de in-en uitzoom knoppen doen.
![Screenshot 2024-12-05 105408](https://github.com/user-attachments/assets/7a2540b8-abeb-4445-820a-e8e1b81b8e9f)
<br>
Als we naar deze sectie kijken. Is de tekst verdeeld in verschillende paragrafen waar door de screenreader stopt met lezen in het midden van een zin. Alle informatie wordt daarnaast wel via de DOM voorgelezen en er zijn geen verborgen elementen die alleen de screenreader leest.<br>

### Headings & Landmarks
Zoals genoemd hierboven, heeft de pagina geen headings. Als de de toets "D" gebruik, om te springen naar de verschillende landmarks. Gebeurd er niks en springt hij nergens naartoe. Dit betekent dat de pagina totaal niet semantisch is geschreven eigenlijk en lastig is om te bedienen met een screenreader.
