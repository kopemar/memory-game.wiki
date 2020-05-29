## Model 

V souboru [Game.js](https://github.com/kopemar/memory-game/blob/public/src/Game.js) jsou definovány třídy `Game` (s dětmi `MultiplayerGame` a `SinglePlayerGame`), `Card` a `Player`. V třídě `Game` je definována většina logiky pro párování karet.

## CardView 

S kartami je svázán [CardView](https://github.com/kopemar/memory-game/blob/public/src/component/game/CardView.js), komponenta, která zobrazuje karty a je zodpovědná za jejich animaci při otáčení. 

## Playground 

Všechny karty se zobrazují v mřížce [Playground](https://github.com/kopemar/memory-game/blob/public/src/component/game/Playground.js).

## PlayerBar
V multiplayeru se zobrazuje i [PlayerBar](https://github.com/kopemar/memory-game/blob/public/src/component/game/PlayerBar.js), kde je indikátor aktivního hráče. PlayerBar funguje i jako observer na změny některých vlastností hry (změna hráče či opětovná hra). 