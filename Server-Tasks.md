* accept connecting clients while clients_connected < MAX_CLIENTS
* load and process game data from raw JSON/CSV file
* game loop:

{
- send game board struct to all clients (info on which questions have been answered, which clients turn it is, whether game has ended)
- wait for client whose turn it was to respond with their question choice
- send data on the question, its theme, and point value to all the clients
- wait for buzz in response(s)
- send confirmation to the client that buzzed in first
- get question answer from client who buzzed first
- evaluate answer correctness and send to all clients
- update game data && client scores && determine if game is over

}
