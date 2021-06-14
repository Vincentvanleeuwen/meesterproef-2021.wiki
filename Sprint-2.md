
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