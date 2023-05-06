Interaction between classes

The application is based on MVC and follows SOLID design principles. The key part of the program structure is the way, classes interact with each other. To make classes loosely coupled, Publisher/Subscriber pattern was implemented. This pattern is based on 3 Interfaces: IMessageBroker, IPublisher, and ISubscriber. Classes, implementing IPublisher store a reference to IMessageBroker and when they need to publish, they send messages to it. The message broker is responsible for data flow. It provides functionality for classes, which implement ISubscriber, to subscribe and unsubscribe to different kinds of messages. When a message broker receives a message, it resends the message to all instances, which are interested in it. Messages are represented by the MessageType enum, which stores all kinds of messages, to which you may subscribe. Apart from MessageType, publish method also takes Object as a parameter, as some messages also require data transfers. To encapsulate publisher's message-sending logic, ConcretePublisher class was created. It keeps reference to message broker. If another class wants to become a publisher, it gets reference to a Concrete publisher in constructor as a dependency injection. When such a class wants to publish, it calls ConcretePublisher.publish. This mechanism ensures that classes only have one responsibility as they delegate message-sending logic to ConcretePublisher. You may find list of all publishers and subscribers below with the messages they publish/receive. 

Views

Interface is made with Swing. Menus mostly use BoxLayout and more complex windows, like the window with the game and replay window use GridBagLayout for better flexibility in terms of components placement and space distribution.

View managers

There is a bunch of classes, which come with the views. These classes (MenuManager, GameViewManager, GameCreator, etc.) create components, which a particular view needs, and manage messaging. This approach ensures that the view is not responsible for deciding, what actions it needs to take. Views only provide an interface to perform the actions.

Game saving and replays

When a game starts, a text file for the recording is created. The file is updated at the end of each move and at the end of the game. The name of the file is the number of milliseconds passed from the beginning of computer time (01.01.1970). This ensures, that each file has a unique name. The record strictly follows Arimaa notation. First two lines represent the initial positions of pieces and all the rest represent moves (http://arimaa.com/arimaa/learn/notation.html).

Game logic

Game logic is mostly represented by classes MoveHandler and MoveEnder. MoveHandler implements IMoveHandler interface with 3 methods: isLegalMove(), tryMovePiece() and checkTraps(). isLegalMoves() gets move information, number of moves the player has, and the player's color. Returns true if a player can make this move. tryMovePiece gets the same parameters. This method makes a move, if it is possible. Returns true if the move was made. checkTraps() method pieces from 4 trap squares if there are no pieces of the same color on adjacent tiles.
MoveEnder class is responsible for actions, which occur at the end of the move. It has public methods only from interfaces IPublisher and ISubscriber. When EndMove message is published, this class receives it. When notified, MoveEnder checks if a player can end the move (you can't do it by pressing "End move" button if you haven't moved yet). Then it calls checkTraps() from MoveHandler, checks all winning conditions and changes current player if needed.

Input

Input classes are divided into 2 groups: button controllers and mouse controllers. Basically, each button has its own listener so each button can generate different types of messages. There is an interface ButtonActionListener, which extends ActionListener and IPublisher. AbstractButtonListener implements this interface and all other button listeners extend AbstractButtonListener to reduce code repetitions.
MouseControllers also have 2 types: publishers and handlers. Classes like BoardMouseListener and PieceDeploymentMouseListener are actual ActionListeners. They implement both MouseListener and MouseMotionListener. They are responsible for observing all user's mouse input. When something vital happens (clicking on field, dragging a piece, etc.) these controllers might publish to their handlers (MouseActionHandler and PieceDeploymentManager respectively). These classes decide what exactly should be done based on the type of message and data they received.

Piece creation

There is an interface IPieceCreator. It has 2 methods: checkPieceSets(), which returns true if both players have a correct number of pieces of each type (8 rabbits, 2 cats ,...) and false otherwise, and createPieceSet(), which returns void and fills the board with pieces. This interface is implemented by the abstract class BasePieceCreator, as every other piece creator must be capable of ensuring, whether the piece set is correct. So, it implements checkPieceSets(). RandomPieceCreator extends BasePieceCreator. It creates sets with all pieces positioned at 2 back ranks of the board at random. This approach provides opportunities to change the logic behind piece creation without affecting other parts of the program as other classes may work with IPieceCreator interface and know nothing about the exact implementation.

Player controllers

Player controllers implement interface IPlayer with methods getColor(), getMovesLeft() - simple getters and startMove() is a method called at the end of players turn. Used to for example start human player's timer. Also it has endMove(), which has logic, used at the end of a turn, like stopping the timer. BasePlayer is an abstract class, that implements IPlayer and stores properties, which have both AI player and human player. Player is a class, representing a human player. Its public method move() is called by MouseActionHandler to make a move. AIPlayer moves when startMove() is called. When moving it makes a list of all possible moves and chooses one at random.

![UmlNoMessaging](uploads/2b1fdbd1a2744c4fe2e45e8ebbc47dea/UmlNoMessaging.jpg)

| Publisher                     | Types of published messages                 |
|-------------------------------|---------------------------------------------|
| MoveEnder                     | EndGame, GameStateNotification              |
| MoveHandler                   | GameStateNotification                       |
| BeginGameButtonListener       | BeginGame                                   |
| EndMoveButtonListener         | EndMove                                     |
| GameRecordsButtonListener     | OpenRecords                                 |
| NextMoveButtonListener        | NextMoveOfRecord                            |
| ReplayButtonListener          | PlayRecord                                  |
| ReturnToMenuButtonListener    | ReturnToMenu                                |
| ReturnToRecordsButtonListener | ReturnToRecords                             |
| StartGameButtonListener       | CreateGame                                  |
| BoardMouseListener            | PieceDragged, PieceMoved                    |
| PieceDeploymentMouseListener  | ChangePiece                                 |
| BasePieceCreator              | GameStateNotification, DisableStartButton   |
| AIPlayer                      | EndMove, DisableEndMoveButton               |
| Player                        | EndMove, DisableEndMoveButton               |
| BoardField                    | FieldColorChanged                           |
| Piece                         | PieceDragged,  PiecePosChanged, RecordMove  |
| ArimaaTimer                   | EndGame, TimerFired                         |



| Subscriber             | Received messages                                                                                                                                            |
|------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| GameCreator            | ReturnToMenu, EndGame, BeginGame                                                                                                                             |
| GameRecorder           | RecordMove, EndMove, EndGame                                                                                                                                 |
| GameViewManager        | TimerFired, PiecePosChanged, PieceDragged, FieldColorChanged, ChangePiece, GameStateNotification, EndGame, EndMove, DisableEndMoveButton, DisableStartButton |
| MenuManager            | CreateGame, ReturnToMenu, OpenRecords                                                                                                                        |
| MouseActionHandler     | PieceMoved                                                                                                                                                   |
| MoveEnder              | EndMove                                                                                                                                                      |
| PieceDeploymentManager | ChangePiece                                                                                                                                                  |
| RecordingsMenuManager  | ReturnToMenu, ReturnToRecords, PlayRecord                                                                                                                    |
| ReplayManager          | NextMoveOfRecord, ReturnToRecords   