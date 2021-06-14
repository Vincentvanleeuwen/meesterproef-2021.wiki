Inhoudsopgave

## Sprint 0

In de eerste week wil Yuri graag weten hoe het zit met de privacy omgang van de verschillende spraakherkenningssoftware. Er zijn twee upcoming spraakherkenningssoftwares, Web Speech API en Mozilla Deep Speech.

Web Speech API maakt gebruik van Google Cloud's Speech-To-Text. Het is gemaakt door Mozilla, maar omdat hun eigen STT nog in de beta zit, maken zij voor nu gebruik van Google Cloud's STT.

[Privacy Research](https://www.notion.so/Privacy-Research-33e2cc99c34c4328a041630d4c927506)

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

## Sprint 1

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

## Sprint 2

Nu we in de eerste sprint de oefening hadden staan was het tijd om een eindscherm te tonen aan het kind als diegene de opdracht heeft voltooid.

Het leek mij verstandig om te laten zien hoeveel oefeningen er nog gemaakt moeten worden en hoeveel je er al hebt gemaakt.

Ik heb vervolgens het volgende ontwerp omgezet in code. 

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1029ff57-33ab-4836-b8eb-1574bf5f0d9e/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1029ff57-33ab-4836-b8eb-1574bf5f0d9e/Untitled.png)

Het leek mij het beste idee om dit in een aparte pagina te zetten.

```jsx
if (this.counter === this.prapla.length) {
    this.progressValue = 100
    setTimeout(() => {
      this.$router.push('/Complete')
    }, 1000)
    document.body.style.background = '#F8F8FF'
    return
}
```

Later kwamen we erachter dat als we een geluid willen laten afspelen dat er eerst een interactie op de pagina geweest moet zijn. Omdat we in dit code voorbeeld de gebruiker naar een nieuwe pagina toesturen, kunnen we geen geluidje afspelen. In de volgende sprint moet er dus voor worden gezorgt dat het een modal is, geen pagina.

## Sprint 3

Yuri wilt dat wanneer een kind een opdracht fout heeft, hij/zij deze opdracht 1x opnieuw mag proberen. Zodra deze ook verkeerd is wordt de opdracht naar achteren gestuurd en krijgt het kind op het einde nog één kans om het te proberen.

Om dit bij te houden besloot ik om een extra stukje data toevoeg aan de oefening in de database; "false". Hiermee kunnen we bijhouden hoevaak een kind een woord verkeerd heeft uitgesproken, op basis hiervan kunnen we dan de oefening stoppen en achteraan plaatsen.

```jsx
setClickEvent() {
   return this.word.false > 1 || this.word.correct ? this.changeWord() : this.startSpeech()
},
```

Vervolgens wilden we de code wat modulairder maken. Het leek ons daarom slim om verschillende Mixins te maken voor de recognition en speech.

Een Mixin is een module waarin je functies kunt schrijven die je vervolgens overal in je componenten kunt gebruiken zonder deze te importeren.

```jsx
if (!Vue.recognition) {
  Vue.recognition = true
  Vue.mixin({
    data() {
      return {
        recognition: null,
        isRecording: false
      }
    },
    methods: {
      buildRecognition () {
        ...
      },
      onUserSpeechEnd() {
        ...
      },
      startSpeech() {
        ...
      },
      onResult(event) {
        ...
      }
    }
  })
}
```

### Resultaatscherm

Ook heb ik in deze sprint het resultaatscherm aangepast. Roeland had hiervoor een design gemaakt.

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e6c37dd2-7a4a-4c95-a2ae-a896a71f806d/Result_Screen__10.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e6c37dd2-7a4a-4c95-a2ae-a896a71f806d/Result_Screen__10.png)

Deze heb ik vervolgens kunnen omzetten in een modaal. We vonden dat het positieve geluidje nog wel iets miste. We besloten daarom om een klapgeluid toe te voegen. Het klap geluid duurde een stuk langer dan het positieve geluid. Daarom moest er een stuk code geschreven die de klap eerder liet stoppen, ook niet abrupt.

```jsx
this.clap = new Audio('/sounds/feedback_clapping.mp3')

this.clap.volume = 0.5
this.clap.play()
setTimeout( () => {
  setInterval(() => {
    if(this.clap.volume > 0.06) {
      this.clap.volume -= 0.05
    } else {
      this.clap.volume = 0
      clearInterval()
    }
  }, 100)
}, 1300)
```

Met dit stukje code laat hij het klapgeluid steeds zachter worden met 0.05% tot deze op 0.01 staat.

### Closing Modal

Er moest ook een modaal gecreëerd worden die de oefening kon afsluiten. Dat heb ik op de volgende manier opgelost.

```jsx
<ExitModal v-if="exitModal" :closeModal="closeModal" :sendToHome="sendToHome"/>

onExit() {
      this.exitModal = true
      this.speak('Weet je zeker dat je wilt stoppen?')
},
closeModal() {
  this.exitModal = false
},
sendToHome() {
  this.counter = null
  this.targetPhrase = null
  this.exitModal = false
},
```

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7d5e1924-34e6-4755-bd0a-5f6d3c60115e/stoppen.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/7d5e1924-34e6-4755-bd0a-5f6d3c60115e/stoppen.png)

### Andere Oefening

Eerst hadden we bedacht om twee modellen te creëren, één voor de spraakopdrachten en één voor de visuele opdracht. Na deze modellen te hebben vergeleken kwamen we tot de conclusie dat dit makkelijk één model kan worden. We zorgden ervoor dat er in het parent-level een level property kwam, waarmee we kunnen aangeven welk niveau de oefening is.

Eerst stonden alle properties op required, nu hoeven de properties niet meer te bestaan, en gebruikt hij de juiste variabelen op basis van het level.

```jsx
import mongoose from 'mongoose'

const exerciseSchema = new mongoose.Schema({
  phrases: [{
    correct: Boolean,
    tries: Number,
    correctAnswer: String,
    word: String,
    images: Array,
    question: String
  }],
}, { collection: 'exercises' })

const Exercise = mongoose.model('exerciseModel', exerciseSchema)

export default Exercise
```

Voor de visuele oefening is een nieuw component gemaakt. Hierin staan vier radiobuttons met iconen van dieren. Als je op het juiste dier klikt ga je door naar de volgende oefening.

```jsx
<template>
  <section>
    <div class="option-buttons">
      <div 
        v-for="image in images" 
        :key="image"
        @click="getAnswer()">
        <input
          :id="image"
          type="radio"
          name="images"
          :value="image"
        />
        <label :for="image"> 
          <img :src="baseUrl + image + '.svg'" :alt="image"/>
        </label>
      </div>
    </div>
    <p>{{ question }}</p>
  </section>
</template>
```

Om het antwoord te checken heb ik een nieuwe functie geschreven. Zodra er een antwoord is gegeven. Zorg ik dat de gebruiker de radiobuttons niet meer kan gebruiken. Ook haal ik de checked property weg zodra de gebruiker naar de volgende oefening gaat.

```jsx
checkMultipleAnswer(answer) {
  this.counter++
  this.progressValue = (this.counter / this.phrases.length) * 100

  if(this.targetPhrase.correctAnswer === answer) {
    this.targetPhrase.correct = true;
    this.targetPhrase.tries++
    this.audio = new Audio('/sounds/feedback_positive.mp3')
    document.body.classList.add('correct')
    setTimeout(() => this.giveFeedback(), 1000)

  } else {
    this.targetPhrase.tries++
    this.audio = new Audio('/sounds/feedback_fart.mp3')
    document.body.classList.add('incorrect')
  }

  var inputFields = document.getElementsByName("images")
  for(var i=0;i<inputFields.length;i++) inputFields[i].disabled = true

  this.audio.play()       
},
nextQuestion() {
	this.targetPhrase = this.phrases[this.counter]
	document.body.classList.remove('correct', 'incorrect')
	
	var inputFields = document.getElementsByName("images")
	for(var i=0;i<inputFields.length;i++) {
	  inputFields[i].checked = false
	  inputFields[i].disabled = false
	}
},
```

### Iconen van de knop

Om het icoon neer te zetten van de button hebben we een functie geschreven. Het probleem met deze functie is dat de if else statement steeds langer en onoverzichtelijker werd. Het leek ons daarom verstandig om dit wat duidelijker neer te zetten.

```jsx
if (!this.word.correct && !this.isRecording) {
    this.buttonIcon = '/icons/Microphone.svg'
} else if (!this.word.correct && this.isRecording) {
    this.buttonIcon = '/icons/Listen.svg'
} else {
    this.buttonIcon = '/icons/Next.svg'
}
```

Het leek mij handig om een array aan te maken met alle iconen. Achter elk icoon zetten we een functie die true of false kan zijn. De value die niet false is, returnen we naar de button.

```jsx
setButtonIcon() {
      const icons = {
        '/icons/Ear.svg': this.isRecording,
        '/icons/Next.svg': this.targetPhrase.tries === 1 && this.targetPhrase.correctAnswer || this.targetPhrase.correct || this.targetPhrase.tries === 2,
        '/icons/Microphone.svg': this.targetPhrase.word && !this.targetPhrase.correct,
        '/icons/Check.svg': this.targetPhrase.correctAnswer
      }
      
      for(const [key, value] of Object.entries(icons)) {
        if (value !== false && value && value !== undefined) return key;
      }
    },
```