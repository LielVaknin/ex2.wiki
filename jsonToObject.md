This class included in the gameClient package and receives data from the server (jar file) on which the game is performed
and loads the information from it which based on strings represented as JSON.

#### jsonToObject methods:

* *static void loadGraph(String json, directed_weighted_graph graph)* - Loads the information from the given JSON String which represents a directed weighted graph, to the given new empty graph.
* *static List<CL_Agent> loadAgents(String json)* - Loads the information from the given JSON String which represents a list of agents, to a new empty list of agents and returns the list.
* *static List<CL_Pokemon> loadPokemon(String json, directed_weighted_graph graph)* - Loads the information from the given JSON String which represents a list of pokemons, to a new empty list of pokemons and returns the list.
* *static int numOfAgentsByLevel(String jsonGame)* - Loads from the given JSON String the number of agents in the game.
* *static int score(String jsonGame)* - Loads from the given JSON String the score in the game.
* *static int moves(String jsonGame)* - Loads from the given JSON String the number of moves in the game.


