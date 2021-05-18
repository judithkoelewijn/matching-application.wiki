Responsive enhancement gaat om het maken van de beste ervaring (mogelijk) voor zoveel mogelijk gebruikers. Het bekijken en onderzoeken welke browsers en devices de gebruikers gebruiken en hoe deze ondersteund worden horen hierbij. Het is de lijn van simplicity naar complexity. Er is altijd een begin met een basis enhancing wat als fundament en fallback werkt. Vanaf hier kunnen developers verder bouwen en de best mogelijke applicaties bouwen voor gebruikers op devices en browsers. 

Wat belangrijk is is dat de basis versie content voor elke browser beschikbaar moet zijn, en hierbij ook de basis functionaliteiten. De enhanced layout wordt gemaakt met externe CSS bestanden


Je begint met een HTML doc met simpele CSS, zonder Javascript. Daarna maak je op het component level verschillende situaties, gebruikers kunnen onderweg zijn of niet op een vaste locatie. Het mis belangrijk dat de website blijft werken wanneer de verbinding verbroken is. Er moet dus altijd een fallback zijn. 



Voorbeeld Progressive Enhancement: In dit voorbeeld is het doel een website navigatie waarbij de volgorde door de gebruiker wordt opgeslagen. Het ultieme doel: drag an drop ervaring via AJAX. Progressive Enhancement: alle gebruikers moeten interactie kunnen hebben met de navigatie passend bij device/gebruiker. 

**Laag 1 : HTML**
```HTML
<form action="save_order.php" method="post">
<fieldset>
<legend>Order of Navigation</legend>
<ol>
<li id="homepage-12">Homepage <label for="menu-id-12">Change the order for Homepage</label><input type="text" name="homepage-12" id="menu-id-12" value="1" /></li>
<li id="contact-23">Contact Us <label for="menu-id-23">Change the order for Contact Us</label><input type="text" name="contact-23"  id="menu-id-23" value="2" /></li>
<li id="about-16">About Us <label for="menu-id-16">Change the order for About Us</label><input type="text" name="about-16"  id="menu-id-16" value="3" /></li>
<li id="latest-14">Latest News <label for="menu-id-14">Change the order for Latest News</label><input type="text" name="latest-14"  id="menu-id-14" value="4" /></li>
</ol>
</fieldset>
<p><input type="submit" value="Save new order" /></p>
</form>
```

Het navigatie formulier werkt, en wanneer de gebruiker de button klikt zal de POST request naar PHP pagina gaan en kan de data gekoppeld worden. Het ziet er visueel nog niet uit, zonder styling. Maar met de basics en alleen de eerste laag werkt de code en kan de gebruiker doen wat nodig is. 

**Laag 2: CSS**
```CSS
form { 

width: 50%; margin: 0 auto; 

 }
fieldset { 

background: #555555; padding: 1em;

 }
legend { 

border: 1px #513939 solid; background: #FAFAFA;

}
label { 

position: absolute; margin-left: -999em;

 }
ol { 

list-style: none; position: relative;

 }
```
Met de CSS styling op de code is de navigatie visueel sterker, en ziet de navigatie er mooi uit. De gebruiker heeft een betere gebruikerservaring. Maar... uiteindelijk is het doel en de handeling ook te behalen zonder de CSS. Met alleen laag 1 kan de gebruiker dus ook uit de voeten. 

**Laag 3: JavaScript**
```JavaScript
<script type=“text/javascript”> $(document).ready(function() { $(‘input’).hide(); $(‘ol’).sortable({items: ‘li’, update: function(event, ui) { var new_order = $(‘ol’).sortable(‘toArray’); $.each(new_order, function(i, element) { $(‘input[name=‘+element+’]‘).attr(‘value’, i+1); }); $.post(“save_order.php”, { ‘new_order’: $(‘form’).serialize() }) } }); }); </script>
```
Met het toevoegen van de JavaScript kan de gebruiker drag an drop gebruiken. De functionaliteit maakt het makkelijker in gebruik voor de gebruikers. Maar ook hier, de eerste laag alleen geeft de functionaliteit ook al beschikbaar. 

```
<script type=“text/javascript”>
        $(document).ready(function() {
            $(‘input’).hide();
            $(‘ol’).sortable({items: ‘li’,
                update: function(event, ui) {
                    var new_order = $(‘ol’).sortable(‘toArray’);
                    $.each(new_order, function(i, element) {
                        $(‘input[name=‘+element+’]‘).attr(‘value’, i+1);
                    });
                    $.post(“save_order.php”, {
                        ‘new_order’: $(‘form’).serialize()
                    })
                }
            });
        });
    </script>
```

```
<script type=“text/javascript”>
        $(document).ready(function() {
            $(‘input’).hide();
            $(‘ol’).sortable({items: ‘li’,
                update: function(event, ui) {
                    var new_order = $(‘ol’).sortable(‘toArray’);
                    $.each(new_order, function(i, element) {
                        $(‘input[name=‘+element+’]‘).attr(‘value’, i+1);
                    });
                    $.post(“save_order.php”, {
                        ‘new_order’: $(‘form’).serialize()
                    })
                }
            });
        });
    </script>
```

```
<script type=“text/javascript”>
        $(document).ready(function() {
            $(‘input’).hide();
            $(‘ol’).sortable({items: ‘li’,
                update: function(event, ui) {
                    var new_order = $(‘ol’).sortable(‘toArray’);
                    $.each(new_order, function(i, element) {
                        $(‘input[name=‘+element+’]‘).attr(‘value’, i+1);
                    });
                    $.post(“save_order.php”, {
                        ‘new_order’: $(‘form’).serialize()
                    })
                }
            });
        });
    </script>
```


Geraadpleegde bronnen:

MND Contributers. (2020, 21 April). Progressive Enhancement. Geraadpleegd van https://developer.mozilla.org/en-US/docs/Glossary/Progressive_Enhancement

Free Code Camp. (2018, 21 April). What is Progressive Enhancement, and why it matters. Geraadpleegd van https://www.freecodecamp.org/news/what-is-progressive-enhancement-and-why-it-matters-e80c7aaf834a/




	
