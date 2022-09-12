⚠️WORK IN PROGRESS⚠️

# Leertaak sprint 1

## Analyseren:
In fase 2 ontwerpen ga ik een aantal verschillende ontwerpen maken, en beslissen op basis van mijn skills welk van deze ontwerpen ik ga uitwerken.
In fase 3 bouwen ga ik de website bouwen en met behulp van het internet en docenten nieuwe technieken uitproberen.
In fase 4 integreren ga ik het visitekaartje uploaden en zorgen dat iedereen het kan zien.
In fase 5 testen vraag ik klasgenoten of docenten om het uiterlijk en de knoppen van mijn visitekaartje te testen.
Daarnaast heb ik een lijstje gemaakt met wat ik verwacht aan werk. Dit zijn de volgende punten:
* template invullen
* schetsen
* welke code/structuur ga ik gebruiken
* nieuw ontwerp bedenken
* css animatie ontdekken
De onderdelen die me bekend voorkomen zijn de html structuur, werken met een tabel
## Ontwerpfase:
Ik heb een inventarisatie gemaakt van wat ik over mezelf wil vertellen. Uiteindelijk ben ik uitgekomen op de kopjes: Wie ben ik, woonplaats, hobby's, ambities, woordgrappen en skills.
Samen met Ralph heb ik mijn definitieve design uitgekozen. Uiteindelijk heb ik in totaal 12 schetsen gemaakt.
## Bouwen:
Ik ben begonnen met de template en heb daar een aantal dingen in aangepast om te kijken hoe alles werkt. In mijn code heb ik HTML, CSS en javascript gebruikt. Javascript is uiteindelijk uit mijn code gegaan en vervangen door een stukje extra css.
Mijn oorspronkelijke idee was dat ik alles in een tabel zou zetten en het tabel zou invullen. Toen ben ik erachter gekomen dat je in een tabel geen divs kan zetten en aanpassen. Toen heb ik gekozen voor een grid omdat je hierin makkelijker divs kan aanpassen.
## Integreren:
Tijdens het integreren van mijn visitekaartje heb ik de website geüpload via Github. Het heeft even geduurd voordat ik alles kon vinden in Github, er staat namelijk veel informatie. Maar inmiddels weet ik hoe ik mijn website kan uploaden.
5 testen:
Testen heb ik niet alleen na het integreren gedaan maar ook tussendoor. Af en toe heb ik mijn klasgenoten gevraagd om feedback over het uiterlijk van mijn visitekaartje. Daarnaast heb ik ook de functies laten testen. Het kaartje is helaas nog niet responsive en verspringt wanneer het scherm groter en kleiner wordt.
##  CSS BASICS - CSS SELECTORS

##  CSS BASICS - CSS PROPERIES

Ik heb 1 pseudo element gebruikt dit is "::after". Dit pseudo element werkt als volgt: Er wordt een kleine overlay geplaatst onder de box.

> div:hover + span::after{
>   content: '';
>   position: absolute;
>   left: 42%;
>   top: 100%;
>   width: 0;
>   height: 0;
>   border-left: 20px solid transparent;
>   border-right: 20px solid transparent;
>   border-top: 20px solid blue;
>   clear: both;
> }

Ik heb de selector body gebruikt. In deze selector definieer ik het lettertype van de pagina. 

>  body{
>     font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;
>   }

#Visuele hiërarchie
 uitleg over kleur, witruimte, positie en grootte per schets
kleur gevoel toegepast.
In mijn ontwerp heb ik onderstaande kleuren gebruikt. Ik heb gekozen voor zachte pastel kleuren voor de homepagina omdat het een vriendelijke uitstraling geeft. Daarnaast heb ik gekeken naar welke kleuren welke emoties oproepen. Blauw is een vreedzame kleur en komt zakelijk over, ik heb twee verschillende kleuren blauw gekozen. Een zachte blauw voor de achtergrond zodat dit niet te afleidend is, en een diepere blauw voor de pop ups om het idee van een tekstbericht te recreëren. Mijn naam zelf is in het groen omdat het ontspanning en vertrouwen op kan roepen, dit zijn aspecten die ik ook graag over wil brengen naar de gebruiker. Ik heb de achtergrond van mijn website veranderd in de foto van mijn tafel zodat het lijkt alsof je naar je telefoon kijkt die op tafel ligt.
## Schetsen

Definitieve schets (onder) ->
Deze schets is de definitieve schets. Dit is ook de homepagina vanaf waar de gebruiker over de knoppen kan hoveren om meer informatie te krijgen. 
![WhatsApp Image 2022-09-12 at 9 08 15 AM](https://user-images.githubusercontent.com/112861166/189593675-bd53f3de-fcbe-4ebf-9db0-6febd2118272.jpeg)

Hier zie de schets wat er gebeurt als je een van de knoppen opent. Hierbij zie je de tekstbubbel en erboven het onderwerp.

![WhatsApp Image 2022-09-12 at 9 08 16 AM](https://user-images.githubusercontent.com/112861166/189593668-c71f443d-7290-4bf4-95f1-5f4f23926bfa.jpeg)


***

**Schets 1 (onder)->**
Dit was een van mijn eerste schetsen waarbij de visuele hiërarchie nog niet is toegepast. Het idee is dat ik een tabel ging maken waar ik in de vakken de afbeeldingen kon invullen.

![WhatsApp Image 2022-09-09 at 1 08 39 PM](https://user-images.githubusercontent.com/112861166/189345714-cdadb935-c9eb-4a84-b82e-e81cfe8573cc.jpeg)


**Schets 2 (onder)->**
Hier zie je de schets van wat er gebeurt als je op een van de knoppen klikt. De naam schuift hierbij naar onder zodat je deze nog steeds kan zien staan.
 
![WhatsApp Image 2022-09-09 at 1 08 40 PM (1)](https://user-images.githubusercontent.com/112861166/189345717-9604f14b-a64e-4700-875a-6606d1c3acd6.jpeg)


**Schets 3 (onder)->**
Pijl is hierbij naar het midden gezet en hier heb ik meer detail aan de schets gegeven. Ik heb de naam weggehaald naar boven geplaatst omdat volgens de visuele hiërarchie mensen van boven naar beneden lezen. Mijn naam wordt dus eerder gezien als het in een duidelijk lettertype boven aan de pagina zet.

![WhatsApp Image 2022-09-09 at 1 08 40 PM](https://user-images.githubusercontent.com/112861166/189345720-81b0b125-e0df-4814-a0ca-064de144cbc1.jpeg)

**Schets 4 (onder)->**
Bij de website met de bubbels heb ik visuele hiërarchie toegepast doordat je sneller geleid wordt om naar een specifieke plek te kijken. Hierdoor kan ik nog beter bepalen naar welk deel van de website de gebruiker als eerst kijkt.

![WhatsApp Image 2022-09-09 at 1 08 41 PM (1)](https://user-images.githubusercontent.com/112861166/189345721-fcc781d8-0f1b-4476-be2d-ae2184629f2b.jpeg)


***
**Schets 5 (onder) ->**
De schetsen hieronder zijn een paar idee schetsen. Hierbij is de visuele hiërarchie nog niet toegepast. De bovenste schets is een blok waar op elke kant informatie over  mezelf staat. Je kunt met je muis het blok laten draaien. Bij de middelste schets is ook de hiërarchie nog niet toepast. Het idee is dat je een cijfer kunt invullen om informatie te kunnen verkrijgen. De bovenste twee ideeën heb ik niet uitgekozen omdat ik op het moment nog niet de skills bezit om ze uit te werken.

![WhatsApp Image 2022-09-09 at 1 08 43 PM](https://user-images.githubusercontent.com/112861166/189345731-8253ec3c-5297-4697-b263-938d42734f64.jpeg)


**Schets 6 (onder) ->**
Bij deze schets is de visuele hiërarchie toegepast doordat je als eerst naar de foto van mij en mijn hond kijkt. Tussen de knoppen aan de onderkant zit meer witruimte zodat je snel nieuwsgierig wordt naar wat er achter de knoppen zit. Daarnaast wilde ik "verassingknop" in het rood neerzetten, zodat de gebruiker wordt uitgedaagd om erop te klikken.

![WhatsApp Image 2022-09-09 at 1 08 42 PM (1)](https://user-images.githubusercontent.com/112861166/189345726-bc8725db-1411-44ec-8dab-7d54430c7894.jpeg)

**Schets 7 (onder) ->**
Het idee was dat dit visitekaartje een rustige groene kleur zou krijgen. Mijn naam staat hierbij op het voorste blaadje zodat de gebruiker meteen weet over wie het gaat. Tussen de bladen zit wat witruimte zodat de gebruiker wordt uitgenodigd om de bladeren te bekijken.

![WhatsApp Image 2022-09-09 at 1 08 42 PM](https://user-images.githubusercontent.com/112861166/189345727-3ca82150-e573-4f29-b60c-326a276f019a.jpeg)

**Schets 8 (onder) ->**
Centraal staan de fotogalerij en informatie over mezelf. Bij deze schets heb ik geprobeerd mijn naam groter op een andere plek te zetten. Door de witruimte tussen de naam, tijd, knoppen en fotogalerij kijkt de gebruiker eerder naar de fotogalerij en knoppen.

![WhatsApp Image 2022-09-09 at 1 08 43 PM (1)](https://user-images.githubusercontent.com/112861166/189345729-63baafee-7df8-498a-839a-c22f3a6deeb1.jpeg)

***
**Schets 9 (onder) ->**
Bij deze schets wordt de gebruiker sneller nieuwsgierig naar de naam, omdat de positie van de woorden met een groter lettertype op verschillende plekken staan. In het midden van de schets staat een longboard wat op klik gaat rijden naar een volgende slide met informatie. Het beweegt zodat de gebruiker bezig wordt gehouden terwijl het longboard naar de volgende slide rijdt. 

![WhatsApp Image 2022-09-09 at 1 08 44 PM (1)](https://user-images.githubusercontent.com/112861166/189345733-a6a8cf71-13de-4ff9-8d62-ae6db54b3a87.jpeg)

**Schets 10 (onder) ->**
De foto en naam staan in een smalle strook in het midden, zodat dat het eerste is waar je naar kijkt. Aan de zijkant staan knoppen met mee informatie, ook staat er een tekst blok met gekleurde code om de gebruiker te motiveren om het kleine stukje code ook te lezen.

![WhatsApp Image 2022-09-09 at 1 08 44 PM](https://user-images.githubusercontent.com/112861166/189345734-a03770c2-3711-4a72-a394-abe3f94e91ff.jpeg)

**Schets 11 (onder) ->**
Dit is een ander idee met bubbels. Waarbij de format meer op een telefoon lijkt en je in het midden een foto met naam ziet. Op deze pagina zou ik de kleuren wit en blauw gebruiken om het rustig en overzichtelijk te houden.

![WhatsApp Image 2022-09-09 at 1 08 45 PM (1)](https://user-images.githubusercontent.com/112861166/189345735-73565e03-a3f5-46fe-b02c-f00e4a6f6f96.jpeg)

**Schets 12 (onder) ->**
Door de groottes van de blokken wordt de gebruiker sneller aangestuurd om in het middel te kijken en daarna eromheen. Hier wordt het effect van een blokkendoos nagebootst. Door te klikken verdwijnen de andere blokken zodat de gebruiker zich kan focussen op 1 blok om die door te lezen.

![WhatsApp Image 2022-09-09 at 1 08 45 PM](https://user-images.githubusercontent.com/112861166/189345736-0e5deaca-8b3b-41d2-86ee-e1e899bbc7a7.jpeg)

**Schets 13 (onder) ->**

Bij onderstaande schetsen is er weinig gebruik gemaakt van witruimtes. De naam staat centraal en de vakken zelf zouden tegenovergestelde kleuren hebben, zodat het toch nog aantrekkelijk is om op de andere knoppen te klikken.

![WhatsApp Image 2022-09-09 at 1 08 46 PM](https://user-images.githubusercontent.com/112861166/189345737-9b4dc092-7cb6-4f59-8f82-a1559be2a46e.jpeg)


***

