### Job Stories

Yuri vond het belangrijk om nog even wat aandacht te geven aan de Job Stories en deze op grootte te beoordelen. Daarom hield ik mij in het begin van de eerste sprint bezig met de Job Stories.

1. Wanneer ik op de app kom wil ik mijn naam zien zodat ik weet dat ik op het goede account zit **(M)**
2. Wanneer ik op de app kom wil ik de juiste oefening kunnen starten zodat ik kan beginnen met oefenen. **(M)**
3. Wanneer ik PraPla gebruik wil ik mijn app kunnen personaliseren zodat ik het leuk kan houden voor mezelf **(C)**
4. Wanneer ik een woord zie wil ik een afbeelding zien zodat het duidelijk is waar het woord om draait. **(M)**
5. Wanneer ik bezig ben met een oefening op PraPla, wil ik horen hoe het woord uitgesproken moet worden, zodat ik het woord zelf goed kan uitspreken. **(M)**
6. Wanneer ik een woord goed heb uitgesproken, wil ik dat weten, zodat ik door kan gaan met een nieuw woord. **(M)**
7. Wanneer ik een woord goed heb uitgesproken wil ik weten hoeveel woorden ik nog moet zodat ik gemotiveerd word om door te gaan. **(S)**
8. Wanneer ik een woord goed heb uitgesproken, wil ik positieve feedback krijgen, zodat ik gemotiveerd blijf. **(S)**
9. Wanneer ik een woord verkeerd uitspreek, wil ik weten dat ik deze verkeerd heb uitgesproken, zodat ik het opnieuw kan proberen. **(M)**
10. Wanneer ik een reeks aan woorden heb uitgesproken, wil ik een score zien van hoeveel woorden ik goed heb uitgesproken zodat mijn docenten en ik mijn progressie kunnen zien. **(S)**
11. Wanneer ik een reeks aan woorden heb uitgesproken, wil ik een beloning (bijv. een sticker) uitkiezen voor het goed uitspreken van elk woord, zodat ik gemotiveerd word om door te gaan. **(S)**
12. Wanneer ik met een oefening bezig ben wil ik later terug kunnen komen zodat ik weer verder kan gaan waar ik was gebleven. **(M)**

### Microsoft Azure

Om nog wat meer informatie te krijgen over verschillende text-to-speech AI's heb ik nog een onderzoek gedaan naar Microsoft Azure.

Als je een text-to-speech AI wilt die niet klinkt als een robot kun je het beste Microsoft Azure gebruiken. 

Microsoft Azure biedt AI services aan waarmee je net als met de web speech API spraak kan opnemen en uitspreken.

Andere talen dan Engels bevinden zich in preview-fase. Hierdoor kunnen er af en toe nog wel eens complicaties voortkomen bij het gebruik van de Nederlandse AI.

De gratis versie van Azure's Text to Speech geeft toegang tot 5 million miljoen tekens per maand. Bij deze versie is er 1 neuraal model gratis inbegrepen.

Het is ook mogelijk om gebruik te maken van S0. Dit is een server van Microsoft Azure die menselijke stemmen aanbied. 

Om gebruik te maken van standaard S0 stemmen kost dit **€3,37** per 1 miljoen tekens.

Wil je gebruik maken van een neurale S0 stem dan kost dit **€13,49** per 1 miljoen tekens.

Als je gebruik wilt maken van een custom S0 stem dan kost dit **€5,06** per 1 miljoen tekens.

Mocht de Web Speech API niet goed genoeg werken, is het mogelijk om over te stappen naar Azure.

### Design

Zodra het onderzoek van Microsoft Azure klaar was kon ik beginnen met het bedenken van een ontwerp voor Prapla.

Ik ben begonnen door eerst wat schetsen te maken.

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/9af8733a-0766-4062-ab70-d24aca593d4c/20210614_105905.jpg](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/9af8733a-0766-4062-ab70-d24aca593d4c/20210614_105905.jpg)

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1f1b4b9f-fa8a-48af-9594-030d1f260f96/20210614_105921.jpg](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1f1b4b9f-fa8a-48af-9594-030d1f260f96/20210614_105921.jpg)

Deze schetsen heb ik toen omgezet in een klein prototype via Adobe XD.

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e540bc63-b0b9-41ad-9bd4-859dcd40544c/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e540bc63-b0b9-41ad-9bd4-859dcd40544c/Untitled.png)

### Sound design

Toen het design stond was het tijd om alvast te kijken naar sound design. Ik vond een erg handige website (zapsplat.com) die heel veel gratis te gebruiken geluiden aanbiedde. Hier ben ik door circa 200 geluidjes heen gegaan om een positief en negatief geluid te vinden.

Ik heb mij gefocust op een heel positief en kinderlijk geluid. Ik vond een category genaamd game sounds en vond hier veel opties voor een positieve feedback. Samen met Roeland en Marvin hebben we het beste geluidje uitgekozen. Deze willen we gaan testen bij de kinderen zodra we een prototype hebben.