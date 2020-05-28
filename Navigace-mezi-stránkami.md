# Navigace mezi stránkami 

Celá aplikace je obalena v komponentě [`HashRouter`](https://reacttraining.com/react-router/web/api/HashRouter) z balíčku [`react-router`](https://reacttraining.com/react-router/). Hlavní stránka je rozcestníkem, zobrazování komponent se řídí URL (`Switch` podle [`Route`](https://reacttraining.com/react-router/web/api/Route)), defaultní route (`/` nebo jakákoli nedefinovaná) vede na [úvodní stránku](Úvodní-stránka). 

V záhlaví se zobrazuje tlačítko zpět na některých definovaných stránkách. Návrat na předchozí stránku využívá [History API](https://developer.mozilla.org/en-US/docs/Web/API/History_API). 

## Definované stránky 
- úvodní stránka 
- About 
- Multiplayer
- Singleplayer