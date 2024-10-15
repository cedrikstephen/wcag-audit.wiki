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

