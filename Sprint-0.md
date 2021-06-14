## Sprint 0

In de eerste week wil Yuri graag weten hoe het zit met de privacy omgang van de verschillende spraakherkenningssoftware. Er zijn twee upcoming spraakherkenningssoftwares, Web Speech API en Mozilla Deep Speech.

Web Speech API maakt gebruik van Google Cloud's Speech-To-Text. Het is gemaakt door Mozilla, maar omdat hun eigen STT nog in de beta zit, maken zij voor nu gebruik van Google Cloud's STT.

[Privacy Research](https://github.com/Vincentvanleeuwen/meesterproef-2021/wiki/Privacy-Research)

Na dit research ben ik gelijk gaan kijken naar de Deep Speech API. Het viel mij op dat de documentatie erg ingewikkeld is. Deep Speech wordt vooral gebruikt in Python. Het leek mij daarom nodig om toch even te testen of de Deep Speech wel goed werkt.

Bij Deep Speech hoor je een model te trainen vanaf nul. In de volgende afbeelding kun je zien hoe accuraat dit is wanneer een model nog niet getraint is.

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/cac8bf67-8dc5-426c-a3b3-927273b2ea3f/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/cac8bf67-8dc5-426c-a3b3-927273b2ea3f/Untitled.png)

De eerste vier keer zeg ik "Hello, how are you?" in de microfoon. de laatste vier keer zeg ik "I am good, and you?". Je ziet dat er geen een correct is gehoord. Dit komt omdat ik met verschillende stemhoogtes deze tekst heb ingesproken.

Toen ik vervolgens probeerde om een Nederlands model eraan te koppelen liep ik vast. Ik had een grote Nederlandse dataset gedownload en deze omgezet met Python naar een vorm die Deep Speech zou moeten kunnen lezen. Helaas kwam ik niet verder dan het omzetten naar een andere vorm. Het is mij onduidelijk hoe ik het Nederlandse model kan koppelen.

De conclusie hiervan is dat Deep Speech nog te ingewikkeld is op dit moment. Met de Web Speech API lukt het ons gemakkelijk om een stem op te nemen en te checken of dit gelijk is aan het woord dat gevraagd wordt.

Gelukkig gaat Mozilla ook goed met de data om, omdat er geen persoonlijke gegevens worden gedeelt met Google.

Vervolgens heb ik tien job stories bedacht

- Wanneer ik op de app kom wil ik de oefening kunnen starten zodat ik kan beginnen met leren
- Wanneer ik bezig ben met een oefening op PraPla, wil ik horen hoe het woord uitgesproken moet worden, zodat ik het woord kan proberen uit te spreken
- Wanneer ik een woord uitspreek, wil ik dat mijn stem opgenomen wordt zodat ik kan kijken of ik dit woord goed uitspreek.
- Wanneer ik een woord goed heb uitgesproken, wil ik dat weten, zodat ik door kan gaan met een nieuw woord.
- Wanneer ik een woord fout uitspreek, wil ik weten dat ik deze fout heb uitgesproken, zodat ik het opnieuw kan proberen.
- Wanneer ik een reeks aan woorden heb uitgesproken, wil ik een score zien van hoeveel woorden ik goed heb uitgesproken zodat ik mijn progressie kan zien.
- Wanneer ik een reeks aan woorden heb uitgesproken, wil ik een beloning (bijv. een sticker) krijgen voor het goed uitspreken van elk woord, zodat ik gemotiveerd woord om door te gaan.
- Wanneer ik een woord zie wil ik een afbeelding zien zodat het duidelijk is waar het woord om draait
- Wanneer ik PraPla gebruik wil ik mijn app kunnen personaliseren zodat ik het leuk kan houden voor mezelf
- Wanneer ik met een oefening bezig ben wil ik later terug kunnen komen zodat ik weer verder kan gaan waar ik was gebleven.

Als laatste deze week heb ik alvast een Nuxt project opgezet. Nuxt bied SSR en SSG aan en je kunt er ook gemakkelijk een progressieve web app van maken. Dit zou een goed framework kunnen zijn voor PraPla.