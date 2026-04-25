## Multiplayer Chess Game using Socket Programming

### Overview

This project is a network-based multiplayer chess game built using socket programming. It follows a client-server architecture where multiple clients (players or spectators) connect to a central server. The server manages game sessions, validates moves, and ensures synchronization between all connected users.

The system allows two players to compete in real time while additional users can join as spectators and watch the game live. A chat feature is also included to enable communication between participants.

---

### Key Features

* Real-time multiplayer chess gameplay
* Client-server architecture using sockets
* Lobby system for matchmaking
* Move validation based on chess rules
* Turn-based gameplay with synchronization
* Spectator mode for live game viewing
* Chat system for players and spectators
* Handling of multiple game sessions

---

### Technologies Used

* Programming Language: Python
* Networking: Socket Programming (TCP)
* Data Format: JSON (for structured communication)
* Chess Logic: Python chess library (or custom implementation if applicable)
* Development Tools: VS Code / PyCharm

---

### System Architecture

#### Client

The client represents a player or spectator. It is responsible for:

* Connecting to the server
* Sending moves to the server
* Receiving updated game state
* Displaying the chessboard
* Sending and receiving chat messages
* Joining lobby and waiting for matchmaking

#### Server

The server acts as the central controller of the system. It is responsible for:

* Accepting multiple client connections
* Creating and managing game sessions
* Matching players from the lobby
* Assigning roles (White / Black)
* Validating moves
* Updating and broadcasting game state
* Managing spectators
* Handling chat communication
* Enforcing turn order

---

### Project Flow

1. **Client Connection**
   Each client connects to the server using a socket connection.

2. **Lobby System**

   * Clients enter a lobby after connecting.
   * The server waits until at least two players are available.
   * Once two players are found, a game session is created.
   * Additional users can join as spectators.

3. **Game Initialization**

   * Server assigns one player as White and the other as Black.
   * Initial chessboard state is created and shared with all participants.

4. **Gameplay Loop**

   * Player sends a move (e.g., e2e4) to the server.
   * Server validates the move using chess rules.
   * If valid:

     * The board state is updated
     * The move is broadcasted to both players and spectators
   * If invalid:

     * Server rejects the move and notifies the player

5. **Turn Management**

   * Server ensures only the correct player can move.
   * Turns alternate between players.

6. **Real-Time Updates**

   * All connected clients receive updated board state instantly.
   * Spectators view the same live game.

7. **Chat System**

   * Players and spectators can send messages.
   * Messages are routed through the server and broadcasted.

8. **Game End Conditions**

   * Checkmate
   * Stalemate
   * Player disconnect

9. **Session Handling**

   * Server can manage multiple games simultaneously.
   * Each game session is isolated.

---

### Implementation Details

#### Server Implementation

* Created a TCP socket using `AF_INET` and `SOCK_STREAM`
* Bound server to a specific IP and port
* Implemented multi-client handling using threading or concurrency
* Maintained data structures for:

  * Active players
  * Game sessions
  * Spectators
* Implemented move validation using chess logic
* Broadcasted updates to all relevant clients

#### Client Implementation

* Established connection with server
* Implemented input system for moves
* Displayed board updates received from server
* Handled incoming messages (moves, chat, errors)
* Provided interface (CLI or GUI) for interaction

#### Data Communication

* Used structured messages (JSON or encoded strings)
* Defined message types such as:

  * MOVE
  * STATE_UPDATE
  * CHAT
  * ERROR
* Ensured synchronization between server and all clients

---

### How to Run the Project

#### Step 1: Start the Server

```bash
python server.py
```

#### Step 2: Start Clients

```bash
python client.py
```

#### Step 3: Connect Players

* Clients connect to server IP and port
* Join lobby automatically
* Wait for matchmaking

---

### Expected Output

* Two players are matched and start a chess game
* Moves are reflected in real time
* Spectators can watch the game
* Chat messages are exchanged live
* Game ends correctly based on rules

---

### Challenges Faced

* Maintaining synchronization between multiple clients
* Handling invalid moves and ensuring game consistency
* Managing multiple game sessions simultaneously
* Preventing race conditions in turn handling
* Handling client disconnections gracefully

---

### Possible Improvements

* Add graphical user interface (GUI)
* Implement player authentication system
* Add timers for each move (chess clock)
* Store match history in a database
* Improve scalability using async programming
* Deploy server on cloud for global access

---

### Conclusion

This project demonstrates practical implementation of networking concepts through socket programming. It combines real-time communication, synchronization, and game logic into a complete system. The project strengthens understanding of client-server architecture, concurrency, and protocol design while solving a real-world problem in an interactive way.
