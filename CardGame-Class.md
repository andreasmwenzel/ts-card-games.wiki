# Card game

The card game abstract class handles 

## What is handled by base class

### addPlayer(player[, position])

adds player to to the game at specified position or first open one

### movePosition(player, position[, tradePosition]

moves player to specified position unless it is occupied. If it is occupied and tradePosition is true, it will swap positions of the two players in the game

### playerReady(player, ready)

set player's ready flag. When all players are ready, it will call startGame()

### removePlayer(player)

drops player from current game. If game is active, it will be put into player missing state. If all players have been removed, the game will go into the finished state

## What needs to be implemented in Child Class

### [gameData](https://github.com/andreasmwenzel/ts-card-games/wiki/GameData)

protected object that extends CardGameData that includes all data needed to bring the game back into its current state. Games can be started by passing an object to the constructor that matches up to everything in gameData. The child class constructor must also take additional gameData 

### gameInfo

public getter that return all information from gameData that is known to every player in the game. 

### startGame()

protected method that starts the game. This method must update GameState to the Active state. It will be called when every player in the game is ready.

### game actions

each game action needs to be a public function.

