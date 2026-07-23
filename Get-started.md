## GameManager
Inside the GameManager.cs there is a "SharableGameState" struct. Server-side instance of this struct is THE game state and the progression and the state of the game is tracked directly on it. The SharableGameState is network serialized which means the whole game state can be broadcasted to each client. Reasons for this implementation:
* The game is turn-based in nature so big packets are not an issue.
* The game is always synced.
* Reconnections are easier to handle.
Any state based thing that should be accessible by the clients (such as the position of units, their combat value , etc.) should be added to the struct.