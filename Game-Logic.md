
#Game Logic
The logic for the game is housed inside of an Angular service named 'logic'.

##Components
The game makes use of three components to represent the state of the game:
* Field
* Anchor
* Piece

###Field
The field is a two dimensional matrix that represents the entire game space.  The outer array is an array of rows thus represents the vertical ('Y') axis.  Each inner array represents one row in the board, where the first row is the top of the field, and the first index of the row is the leftmost column.  The inner arrays represent the horizontal ('X') axis.

The field contains all pieces which have landed already (not the active piece).  A static piece is drawn on the field by inserting a color code in the array at each coordinate occupied by the piece.

The field should not be accessed or modified directly, but rather through methods such as `getValAtCoords` and `setValAtCoords`

TODO: more about color codes

For example: 
The following field represents a 4x4 field with a blue 'L' shaped piece in the bottom left corner. 

    [[0, 0, 0, 0],
    ['b',0, 0, 0],
    ['b',0, 0, 0],
    ['b','b', 0, 0]]

###Anchor
Pieces do not get placed on the field until they land (are finished moving).  Instead, the position of the active piece is represented by an anchor.  The anchor is a tuple which represents a Cartesian coordinate pair of the form [X, Y].

See 'Tuples and the Coordinate System'.

###Piece
####Movement
Instead of placing an active piece on the board and manipulating it directly, pieces are represented by an array of coordinates relative to an anchor point.  The piece does not move with respect to the anchor point, but since the anchor point moves with respect to the board, the piece can also be considered to be moving with respect to the board.  A square will look like `[[0, 0], [0, 1], [1, 0], [1, 1]]` no matter where it exists on the board.

####Rotation
Rather than creating an algorithm to mathematically rotate a piece, each possible rotation is defined as a new array of coordinates.  Each shape exists as an array containing all possible rotations of that shape, and that array is stored as an element within another array, `Pieces`.    

`Pieces` looks something like `[Square, Line, L, ...]` which can be further broken down as `[[S1], [Line1, Line2, Line3, Line4], [L1, L2, L3, L4], ...]`.
Note that square only has one rotation, because all rotations are identical.

When a piece needs to be rotated, it is simply replace with the next pattern in its sequence, or the first if there is no further pattern.  This is accomplished by invoking `rotatePiece`


#Usage
##Rendering content
Due to a bug described [here](https://github.com/studious-sequoias/studious-sequoias/wiki/Front-End#important-note-about-rendering), `logic.renderCB` must be assigned a callback within the game controller before a game is started.  If the `renderCB` is undefined, the game will not work.  The main field and queue to be rendered are passed as arguments to the function each time it is invoked, but this could probably be refactored.  See the [link](https://github.com/studious-sequoias/studious-sequoias/wiki/Front-End#important-note-about-rendering) for more information.

##Start game
To start a game, invoke `logic.start()`

##Game state data
The following properties are available as an interface to the state of the game:
* `logic.data.score`
* `logic.data.level`
* `logic.data.rowsCleared`
* `logic.data.active`
 * `true` when user is playing a game
 * `false` when demo is playing and when game is over
* `logic.data.paused`
* `logic.data.ended`
 * `true` when user's game has ended
 * `false` before user has started a game (demo games are active) and during user games

##User interaction
The following functions can be mapped to keyboard shortcuts and/or buttons to control the game:

* `logic.moveLeft()`
* `logic.moveRight()`
* `logic.moveDown()` (soft drop) moves piece down one row immediately
* `logic.rotatePiece()` rotates piece 90 degrees clockwise
* `logic.swapPiece()` swaps the currently falling piece with the one on hold, or the next piece if hold is empty
* `logic.dropPiece()` (hard drop) moves piece down as far as it will go and locks it into place immediately
* `logic.togglePause()`


#Configuration
At the top of `services.js` is a configuration section which provides access to some settings which might need to be tuned, such as the dimensions of the field, time settings, and whether ghost is enabled.  Note that changing the size of the field will probably distort the page and require an update to `styles.css`.  

#Internal Functions
##Initialization
In addition to [configuration](https://github.com/studious-sequoias/studious-sequoias/wiki/Game-Logic#Configuration) and other initial property assignments, the following methods exist for resetting parts of the game:

###`logic.resetField()`
Creates a blank field and stores it as `logic.field`
This is the field described [here](https://github.com/studious-sequoias/studious-sequoias/wiki/Game-Logic#Field).
It makes `logic.boardHeight` copies `logic.row` - both of which are defined in [configuration](https://github.com/studious-sequoias/studious-sequoias/wiki/Game-Logic#Configuration) - and stores them in an array.
The row MUST be sliced, otherwise a change in one cell of the field will appear in every row of the table.  Lesson learned...

###`logic.resetAnchor()`
Changes [`logic.anchor`](https://github.com/studious-sequoias/studious-sequoias/wiki/Game-Logic#Anchor) to point to the top of the field.

###`logic.piece([pieceObject])`
Accepts optional piece reference.
Returns an array of coordinates representing the [piece](https://github.com/studious-sequoias/studious-sequoias/wiki/Game-Logic#Piece) passed in or `logic.currentPiece` if `pieceObject` is not supplied.

###`logic.pieceColor([pieceObject])`
Accepts optional piece reference.
Returns the color code (string) of the [piece](https://github.com/studious-sequoias/studious-sequoias/wiki/Game-Logic#Piece) passed in or `logic.currentPiece` if `pieceObject` is not supplied.

###`logic.randomPiece()`
Returns a pieceObject that points to a randomly selected shape in its initial rotation state.

###`logic.nextPiece()`
Replaces `this.currentPiece` with the next pieceObject in `this.pieceQueue`, then inserts a new random piece into the end of the queue.

###`logic.setValAtCoords(matrix, x, y, val)`
Changes the value of `matrix` at (`x`, `y`) (`matrix[y][x]`) equal to `val`. 

###`logic.getValAtCoords(matrix, x, y)`
Returns the value of `matrix` at (`x`, `y`).

###`logic.mapPieceToAnchor(pieceDef, anchor)`
Returns an array of coordinates occupied by the piece when drawn on the field. 

###`logic.renderField()`
TODO

###`logic.renderQueue()`
TODO

###`logic.checkVerticalConflicts(pieceObj, anchor)`
Returns `true` if the specified piece will encounter any conflicts with another piece or a vertical boundary if it is drawn at `anchor`.
Returns `false` otherwise.




//OLD
#Initialization
A blank field is initialized at the start of the service.
It makes use of an array of length x to define the width of the table.
The array is copied and pushed to the field y times to form the height of the table.  The row MUST be sliced, otherwise a change in one cell of the field will appear in every row of the table.  Lesson learned...

To start a game from within the game controller:

    logic.start()        //Generate an anchor at the top of the field.
    logic.randomPiece()  //Select and initialize a random piece
    logic.tick()         //Start the game


