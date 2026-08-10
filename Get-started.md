## GameManager
GameManager is the central body of the in-game logic.
### SharableGameState
Inside the GameManager.cs there is a SharableGameState struct. Server-side instance of this struct is THE game state and the progression and the state of the game is tracked directly on it. The SharableGameState is network serialized which means the whole game state can be broadcasted to the clients. Calling the SyncSharableGameState() method, will send the struct. Reasons for this implementation:
* The game is turn-based in nature so big packets are not an issue.
* The game is always synced.
* Reconnections are easier to handle.

Any state based thing that should be accessible by the clients (such as the position of units, their combat value , etc.) should be added to and tracked in the struct.

**Some types of variables are not supported by the serialization system. For example, vector2ints are stored as 2 separate integers. data structures marked and [System.Serializeable] can be serialized without issue**

### SendSimpleEventClientRpc(string tag)
Inside GameManager.cs there is a public method SendSimpleEventClientRpc(). This allows for server to send simple events to the clients using string tags. Feel free to use!
```C#
[ClientRpc] public void SendSimpleEventClientRpc(string tag)
{
    switch (tag)
    {
        case "gamestart"://sent when the game starts
            Lobby.Instance.CloseUI();
            return;
        default: return;
    }
}
```
