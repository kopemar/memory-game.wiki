# Wiki pro Memory Game 

## Zadání

**Pexeso**

Jednoduchá implementace klasické karetní hry pexeso. 
- Bude použita knihovna React. 
- Bude implementováno ukládání rozehrané hry (LocalStorage) 
- Hra bude mít mód pro jednoho i pro více hráčů. 

## Úvodní stránka 

Po prvním přístupu na úvodní stránku se zobrazuje uvítání, po kliknutí na Next se do LocalStorage zapíše, že uvítání již proběhlo. 

## Načtení hry

V případě, že žádná hra není uložena v LocalStorage, je tlačítko Load Game _disabled_.

- **Načtení hry** - Hra se načítá z LocalStorage, kde je serializována v JSONu. Třídy modelu mají metody pro deserializaci, které hází výjimky v případě, že nedostane správně serializovanou hru. 

### Načtení hry pro jednoho hráče 
- **Export hry** - v případě, že je hra uložena v LocalStorage, se jeho obsah (v JSONu) zapíše do souboru, který se stáhne (použita je knihovna [file-saver](https://github.com/eligrey/FileSaver.js)). 
- **Import hry** - po kliknutí na tlačítko Import vytvoří neviditelný `<input type="file" />` a otevře se klasický dialog pro výběr souboru. Pak se deserializuje úplně stejně jako v případě načtení hry. 