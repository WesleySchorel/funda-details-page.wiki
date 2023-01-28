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



```html
      <div class="wrapper">
        <div class="item"><img class="display_gallery_house" src="assets/Sar1.jpg" alt="" /></div>
        <div class="item"><img class="display_gallery_house" src="assets/Sar2.jpg" alt="" /></div>
        <div class="item"><img class="display_gallery_house" src="assets/Sar3.jpg" alt="" /></div>
        <div class="item"><img class="display_gallery_house" src="assets/Sar4.jpg" alt="" /></div>
        <div class="item"><img class="display_gallery_house" src="assets/Sar5.jpg" alt="" /></div>
        <div class="item"><img class="display_gallery_house" src="assets/Sar6.jpg" alt="" /></div>
        <div class="item"><img class="display_gallery_house" src="assets/Sar7.jpg" alt="" /></div>
      </div>
```

```css
.wrapper {
  height: 100%;
  display: flex;
  overflow-x: auto;
}

.wrapper::-webkit-scrollbar {
  width: 0;
}

.wrapper .item {
  min-width: 90%;
  margin: 5px;
}

.display_gallery_house {
  width: 100%;
}
```
Deze code zorgt ervoor dat je kan scrollen door de afbeeldingen. 