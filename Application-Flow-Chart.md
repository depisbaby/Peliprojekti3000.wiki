<img width="1335" height="567" alt="dsfghdfhgdsf" src="https://github.com/user-attachments/assets/ca6060af-2840-49f9-8ecb-b227fb6ff815" />

1. The application first enters in main menu. There the user can set the username etc. The user can either host a game or join an existing one.

2. The Relay Manager acts as an interface between the main menu and the lobby. Using the Unity's Relay service a new session is created or the user is connected to an existing one using a session code.

3. As a new player is connected to the server, a player prefab is spawned. The Start() method inside the Player.cs is then called in which the needed operations such as adding the player in the lobby, requesting the username from the client, etc. are performed. 

4. The players wait inside a lobby until each connected player has pressed the ready button. If the game is already running, handle the reconnection.

5. The game starts.

