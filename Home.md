## PB138/Mobilná aplikácia pre galériu/ZOO (skupina B)
**Zadávateľ projektu:** Mgr. Marek Grác, Ph.D.


**Vývoj:**
* Marek Zgabaj -  *GUI* *splash* *layout*
* Michal Ringer - *backend(javascript)*
* Erik Macej - *GUI*
* Matúš Sedlák - *wiki* *QR plugin* *icon*
+ dokumentácia

##  O aplikácii
Zadanie: Vašou úlohou bude implementovať mobilnú aplikáciu, ktorá umožní návštevníkom získať dodatočné informácie pre miesta záujmu (dodatočný text, obrázky, odkazy, ...). Vzhľadom na takmer nemožnú automatickú lokalizáciu využite QR-kódy, alebo podobnú technológiu.

Aplikácia je určená pre Zoologickú záhradu na získavanie dotatočných informácii o zvieratách. Je určená na to, aby  sa návštevník zoo, ktorý si stiahne túto aplikáciu, dozvedel o zvieratách , čo najviac informácii.

Aplikácia ma 2 režimy - for kids a for adults. Režimy sa líšia v náucných textoch a trošku v dizajne (farby). 
Súčasťou je mapka celej zoo.
Každé zviera ma pri svojej klietke unikátny QR-kód, ktorý si použivateľ oskenuje a otvorí sa mu tab s tým konkrétnym zvieraťom. 

Náučné texty sa daju prehliadať aj offline priamo v aplikácii. 


-

## Finálna verzia aplikácie :

* Na vývoj aplikácie sme použili Ionic framework. Aplikácia poskytuje jednoduché a intuitívne používateľské rozhranie, pomocou ktorého sa môže užívateľ dozvedieť zaujímavosti o jednotlivých zvieratách v zoo. Po zapnutí aplikácie a následnej  úvodnej obrazovke je používateľ presmerovaný na tab z ilustračnou mapou zoo. V další tab obsahuje texty o zvieratách, ktoré sú dostupne v dvoch verziách – pre deti a dospelých. Obsah sa da prepínať v tabe pre nastavenia, spolu z možnosťou vypnutia/zapnutia notifikácií. Okrem toho je k dispozícií skenovanie QR kódov, umiestnených pri klietkach, ktoré umožňuje pohodlné vyhľadávanie v dostupných zdrojoch.Backend je v javascripte a aplikácia je určená pre Android a IOS.