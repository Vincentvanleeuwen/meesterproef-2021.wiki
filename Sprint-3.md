### Opnieuw Proberen

Yuri wilt dat wanneer een kind een opdracht fout heeft, hij/zij deze opdracht 1x opnieuw mag proberen. Zodra deze ook verkeerd is wordt de opdracht naar achteren gestuurd en krijgt het kind op het einde nog één kans om het te proberen.

Om dit bij te houden besloot ik om een extra stukje data toevoeg aan de oefening in de database; "false". Hiermee kunnen we bijhouden hoevaak een kind een woord verkeerd heeft uitgesproken, op basis hiervan kunnen we dan de oefening stoppen en achteraan plaatsen.

```jsx
setClickEvent() {
   return this.word.false > 1 || this.word.correct ? this.changeWord() : this.startSpeech()
},
```

We vonden de property false toch niet helemaal kloppen dus hebben er tries van gemaakt. Op basis van de tries laten we een opdracht overslaan of opnieuw proberen. 
```jsx
setClickEvent() {
  if(this.targetPhrase.tries === 2 || this.targetPhrase.correct ) {
    return this.changeWord()
  } else {
    return this.startSpeech()
  }
}
```

### Mixins 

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

![Result Screen](https://github.com/Vincentvanleeuwen/meesterproef-2021/blob/master/docs/img/Resultscreen.png?raw="true")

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

![Stop modal](https://github.com/Vincentvanleeuwen/meesterproef-2021/blob/master/docs/img/stoppen.png?raw="true")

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