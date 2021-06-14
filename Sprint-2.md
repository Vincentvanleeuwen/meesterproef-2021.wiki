### Eindscherm

Nu we in de eerste sprint de oefening hadden staan was het tijd om een eindscherm te tonen aan het kind als diegene de opdracht heeft voltooid.

Het leek mij verstandig om te laten zien hoeveel oefeningen er nog gemaakt moeten worden en hoeveel je er al hebt gemaakt.

Ik heb vervolgens het volgende ontwerp omgezet in code. 

![Progression](https://github.com/Vincentvanleeuwen/meesterproef-2021/blob/master/docs/img/progress.png?raw="true")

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

### Design Review

Deze week heb ik om feedback gevraagd aan Vasilis over ons sound design. Hij vond dat de geluiden die wij hebben gekozen goed passen in ons concept. Waar hij feedback op had te geven, was het inspreken van het woord. Het leek hem handig om een "countdown" in te stellen zodra je op de knop klikt om het woord in te spreken (3, 2, 1). Verder vond hij het leuk hoe de AI verschillende motiverende teksten uitsprak.