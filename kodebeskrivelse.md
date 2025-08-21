# Link til FigJam!

[Du kan finde flowet --> her ](https://www.figma.com/board/Ruixhl9Tl7bliNFTFIptbT/To-Do-App-Flow?node-id=0-1&t=Ykub6IdiqOXaJBBb-1)

## Landing page
### userStartApp
    1. hent data fra localstorage fra (appens navn)
### Controller
    1. er der data?
### showLists
    ja: loop igennem det data på hvert element og append til DOM
### addFirstList
nej: er der ikke en liste så tilføjer vi en som en form for default ui addFirstList og append

## Hvilken handling vil du? - Switch

    switch start = addEventLisener for klik
    case 1 addNewList - hvis man trykker på opret liste eller + skal der appendes input felt i bunden af UI, hvor man kan indtaste sit <listname>, når den er oprettet så gem den i local storage
    case 2 chooseList - trykker man ind på listen bliver man ført videre ind på en anden side eller en modal hvor man kan se list Items
    case 3 slet liste - trykker man på skraldespanden kommer der en popup modal med en disclamer "er du sikker?", når det er gjort gem localstorage 
    case 4 rediger liste - når man trykker på et liste objekt skal det objekt highlightes og der skal appendes en input bar samt en overskrift med "rediger <listName> altså det highlightede navn på den specifikke liste. og gem localstorage
    case 5 darkModeToggle - og gem valget i localstorage


    














