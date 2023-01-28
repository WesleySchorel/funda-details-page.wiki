# Bouwen
Tijdens het bouwen kwam ik de uitdaging tegen om een progressie bar te animeren die oploopt als je omlaag scrolt waardoor je weet hoe ver je op de pagina bent en hoeveel je nog moet scrollen. Ik heb dit uitgewerkt doormiddel van javascript.

```js
  window.onscroll = function() {scrollbarProgress()};
  
  function scrollbarProgress() {
    var winScroll = document.body.scrollTop || document.documentElement.scrollTop;
    var height = document.documentElement.scrollHeight - document.documentElement.clientHeight;
    var scrolled = (winScroll / height) * 100;
    document.getElementById("scroll-indicator").style.width = scrolled + "%";
  }
```

In de javascript wordt er een functie gemaakt namelijk: "scrollbarProgress" in de javascript wordt bepaald hoeveel procent je scrollt de scrolhoogte wwwordt berekent in procenten en als je omlaag scrolt zal de progressiebar oplopen.
