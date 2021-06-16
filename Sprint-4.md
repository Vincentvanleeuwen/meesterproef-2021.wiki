Sprint 4 is een korte sprint, vandaar dat we deze tijd gebruiken om puntjes op de i te zetten.

### Global Button

De login en start oefening knoppen zijn niet in de stijl van PraPla. Daarom wil ik de knoppen in style aanpassen om over een te komen met het ontwerp.
Hiervoor moet de Global Button aangepast worden, er moet namelijk in plaats van een icoon, tekst getoont worden.

```jsx
  <button @click="clickEvent">
    <img v-if="buttonIcon"
      :src="buttonIcon"
      alt=" "
      aria-hidden="true"
    >
    <span v-else>{{buttonText}}</span>
  </button>
```

Als er nu geen buttonIcon wordt meegegeven dan wordt de buttonTekst getoont.
Via de pagina kunnen we nu de GlobalButton component gebruiken.

```jsx
      <GlobalButton
        class="start-button"
        v-if="counter === null"
        :clickEvent="startExercise"
        :buttonText="'Start oefening'"
      />
```

### Resultaat scherm

Op dit moment staan de variabelen hard-coded ingesteld in de ProgressCircle.vue component. Dit willen we dynamisch inladen.

In Complete.vue (de modal) filteren we de lengte van alle oefeningen die afgerond zijn. Deze binden we aan de property "amount". Ook kijken we naar hoeveel opdrachten de gebruikers hebben in totaal, deze binden we aan de property "total". Door het amount van het total af te halen krijgen we het getal terug van hoeveel opdrachten de gebruiker nog kan doen.

```jsx
<template>
  <div class="progress-circles">
    <div class="progression-circle"
      v-for="exercise in exercises"
      :key="exercise.level"
      :class="exercise.completed ? 'completed' : null"
    >
      {{ exercise.level}}
    </div>
  </div>
</template>
```
Nu wordt alle data dynamisch geplaatst. We geven de exercise mee, daarmee kunnen we vervolgens de verschillende oefeningen ophalen en kijken of deze compleet of niet is.
