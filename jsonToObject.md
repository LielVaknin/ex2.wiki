This class receives data from the server (jar file) on which the game is performed
and loads the information from it which based on strings represented as JSON.

#### jsonToObject methods:

* *public static void loadGraph(String json, directed_weighted_graph graph)* - Loads the information from the given JSON String to the given new empty graph.
* *public static List<CL_Agent> loadAgents(String json)* - Loads the information from the given JSON String to a new empty list of agents and returns the list.
* *public static List<CL_Pokemon> loadPokemon(String json, directed_weighted_graph graph)* - Loads the information from the given JSON String to a new empty list of pokemons and returns the list.
* *public static int numOfAgentsByLevel(String jsonGame)* - Loads from the given JSON String the number of agents in the game.
* *public static int score(String jsonGame)* - Loads from the given JSON String the score in the game.
* *public static int moves(String jsonGame)* - Loads from the given JSON String the number of moves in the game.


