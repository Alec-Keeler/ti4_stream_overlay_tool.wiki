## **Routes**

### `/`
* This route will display three forms
    * One form for loading game data to components, which takes the key supplied to the Tabletop Simulator command.
        * `GET /display_game/:gameKey`
    * The second form will allow a user to generate a new Game Collection, taking in a name for the collection, then generating and displaying a randomly generated key for the user to access the Game Collection Data page.
        * `POST /game_collection`
    * The third form will take in a Game Collection Key to redirect to the associated Game Collection Data page.
        * `GET /game_data/:collectionKey`

### `/display_game/:gameKey`
* This route will display the game state from the supplied key, and update every 60 seconds, updating each component.
    * `GET /api/display_game/:gameKey`
* This route will also have a form to add the game state to a game collection.
    * This form will require an existing Game Collection Key
        * `POST /game_data/:collectionKey`

### `/game_data/:collectionKey`
* This route will display the aggregate stats of every game added to this Game Collection.