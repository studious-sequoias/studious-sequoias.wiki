The front end is composed with Angular. All front end files reside in the "client" folder. CSS lives in the "client/styles" folder. All Angular files are inside the "client/app" folder. 

There are two primary views, the "game" view and the "scores" view. Each of these views lives in their own folders with their accompanying controller. The logic for the game itself is within the services folder, under the name server.js.

Controllers:
- GameController
  * Controls the game view for starting a new game, ending a game on game over, submitting score, and rendering the page.

- ClickController
  * Handles the keystroke inputs by the player with function "onKeydown".

Directives:
- onKeydown
  * creates a callback function that takes in the keycode entered by the user. This gives access to the "onKeydown" function inside the ClickController as the argument passed in.