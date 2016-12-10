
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


##Initialization
A blank field is initialized at the start of the service.
It makes use of an array of length x to define the width of the table.
The array is copied and pushed to the field y times to form the height of the table.  The row MUST be sliced, otherwise a change in one cell of the field will appear in every row of the table.  Lesson learned...

To start a game from within the game controller:

    logic.start()        //Generate an anchor at the top of the field.
    logic.randomPiece()  //Select and initialize a random piece
    logic.tick()         //Start the game


