# **ShareableGameState **

### public int turnNumber
turn number. relevant later

### public BoardTile[,] map
tiles of the map. See \Peliprojekti3000\Documentation\tiling_diagram.png for visualisation of their arrangement

## methods:

### public void createMap(int Xsize, int Ysize) 
create a map of size Xsize, Ysize

### public List<BoardTile> GetAdjacentTiles(Vector2Int position)
   retruns adjacent tiles to the tile at given pos. Only returns existing tiles \Peliprojekti3000\Documentation\tiling_diagram.png for tiling reference

### public void debugDrawMap()
   draw the maps connections as a set of lines for debug purposes

### Vector2 MapToWorldPos(Vector2Int mapPos)
   convert from an integer position on the map to a corresponding vector2 position according to \Peliprojekti3000\Documentation\tiling_diagram.png

# **BoardTile**

### public int type;
   tile type of this type. relevant later

### public int positionX
   x position of this tile. position is like this because vector2int is not serializable

public int positionY
   x position of this tile. position is like this because vector2int is not serializable