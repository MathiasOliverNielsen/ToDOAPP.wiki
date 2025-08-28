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
## Function Descriptions
### darkModeToggle

    This function switches the website theme between light mode and dark mode.
    When triggered, it applies or removes a special style class on the page elements, which changes the background and text colors.
    The user’s choice is saved in local storage so the selected theme is remembered the next time the page is loaded.

### chooseList

    This function is used when the user clicks on a list.
    It opens the selected list so the user can view its items, either in a modal window or on a separate page.
    If the chosen list has no items yet, the function instead shows a button that allows the user to create the first list item.

### addNewList

    This function creates a new list and stores it in local storage.
    It assigns a unique ID, saves the list name, and initializes it with an empty set of items.
    Once the new list is added, the display is updated so the user can immediately see the newly created list.

### editListName

    This function allows the user to rename an existing list.
    When the user clicks on the edit icon, an input field appears where the new name can be typed in.
    The currently selected list is highlighted, and once the new name is confirmed, the list in local storage is updated and the changes are reflected in the interface.

### deleteList

    This function removes an existing list permanently.
    When the user clicks the delete icon, a modal confirmation popup appears asking if they are sure about deleting the list.
    If the user confirms, the list is removed from local storage and the interface is updated. If the user cancels, nothing happens.

### saveLocalData

    This function is responsible for saving all list data to local storage.
    Whenever a list is created, updated, renamed, or deleted, the function is called to make sure the most recent state is stored.
    By using a single save function, the code stays cleaner, avoids duplication, and ensures that the data in local storage is always up to date.

### loadLocalData (Maybe)

    This function retrieves the list data from local storage when the application starts.
    If no data exists yet, it initializes with an empty collection.
    This ensures the app always starts with the most recent version of the user’s lists.

### toDoApp [] (datastructure)
    Der skal være et id så vi ved precis hvilken liste og listitems vi har med at gøre.
    Der skal være et name så selve navnet.
    Der skal være en isDone på listitems som skal vise true eller false fra en boolean.
    Der skal være en beingEdited som skal være en true eller false, som skal beskrive om noget er igang med at blive redigeret
    Der skal være en beingDeleted som skal være en true eller false, som skal bbeskrive om noget er i gang med at blive slettet
    Der skal være et array med listeitems der hører til det id

  



    














