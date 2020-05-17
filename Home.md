Welcome to the trivially wiki!

# Code Structure

# Design Principles
## MVVM Client Design
The design of the web client uses Model-View-Viewmodel.  The Model is responsible for containing the data about the game as well as syncronizing the game state via the WebSockets API.  The View is the UI for the game client.  The Viewmodel is responsible for controlling the display of the Model within the View.

The model is a JSON structure sent by the backend to the client.  It is represented in the client with an ES6 class which is also responsible for managing the websocket.  The View is templated HTML written with Pug.  The Viewmodel is React which will receive the Model via the websocket and render it using a compiled Pug template.

## Testing
We should probably do some unit testing.  Testing framework TBD.

# Client-Server API
The game client uses a WebSocket to communicate live data between the host and the players.  This includes all game interactions including editing the game, running the game, and players submitting answers.  This socket is associated with a specific game instance, so there is also an HTTP API which is used for creating and joining games.

The data flow for a Host might look like:

    1. Host creates a new game from the UI
    2. Client creates a new game using the HTTP API, client receives back a Game ID and Game Invite Code
    3. Client creates WebSocket
    4. Client sends the Game ID to join the game session
    5. Host interacts with UI to send commands via WebSocket to modify the game

The data flow for a Player might look like:

    1. Join a game using a Game Invite Code from the host
    2. Client uses the HTTP API to request the Game ID for the Game Invite Code
    3. Client creates WebSocket
    4. Client sends the Game ID to join the game session
    5. Player interacts with the UI to play the game

## HTTP API
The HTTP API for retrieving game session details is documented on [HTTP API](https://github.com/jreese42/trivially/wiki/HTTP-API).

## WebSockets API
The WebSockets API for game control is documented on [WebSockets API](https://github.com/jreese42/trivially/wiki/WebSockets-API).