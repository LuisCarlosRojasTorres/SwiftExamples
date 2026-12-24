## 1 Create the scoreboard
- Designing types that are independent from your views makes it easy to unit test your code.

``` swift
import Foundation

struct Scoreboard {
    var players: [Player] = [
        Player(name: "Elisha", score: 0),
        Player(name: "Andre", score: 0),
        Player(name: "Jasmine", score: 0),
    ]
}
```

- Now we can remove the list of players

``` swift
import SwiftUI


struct ContentView: View {
    @State private var scoreboard = Scoreboard()
 


    var body: some View {
        VStack(alignment: .leading) {
            Text("Score Keeper")
                .font(.title)
                .bold()
                .padding(.bottom)


            Grid {
                GridRow {
                    Text("Player")
                        .gridColumnAlignment(.leading)
                    Text("Score")
                }
                .font(.headline)

                // scoreboard iteration
                ForEach($scoreboard.players) { $player in
                    GridRow {
                        TextField("Name", text: $player.name)
                        Text("\(player.score)")
                        Stepper("\(player.score)", value: $player.score)
                            .labelsHidden()
                    }
                }
            }
            .padding(.vertical)


            Button("Add Player", systemImage: "plus") {
                scoreboard.players.append(Player(name: "", score: 0))
            }


            Spacer()
        }
        .padding()
    }
}


#Preview {
    ContentView()
}
```

## 2 Advance and reset the game state
- Introduce your first testable method to Scoreboard that resets players scores. Model the state of the game by creating your own `GameState` enumeration, then add a button that lets people cycle through the setup, playing, and game-over states in your app. Finally, reset the scores when the setup is complete.

``` swift
import Foundation

enum GameState {
    case setup
    case playing
    case gameOver
}
```

- `switch`

``` swift
import SwiftUI


struct ContentView: View {
    @State private var scoreboard = Scoreboard()


    var body: some View {
        VStack(alignment: .leading) {
            Text("Score Keeper")
                .font(.title)
                .bold()
                .padding(.bottom)


            Grid {
                GridRow {
                    Text("Player")
                        .gridColumnAlignment(.leading)
                    Text("Score")
                }
                .font(.headline)


                ForEach($scoreboard.players) { $player in
                    GridRow {
                        TextField("Name", text: $player.name)
                        Text("\(player.score)")
                        Stepper("\(player.score)", value: $player.score)
                            .labelsHidden()
                    }
                }
            }
            .padding(.vertical)


            Button("Add Player", systemImage: "plus") {
                scoreboard.players.append(Player(name: "", score: 0))
            }


            Spacer()


            switch scoreboard.state {
            case .setup:
                Button("Start Game", systemImage: "play.fill") {
                    scoreboard.state = .playing
                }
            case .playing:
                Button("End Game", systemImage: "stop.fill") {
                    scoreboard.state = .gameOver
                }
            case .gameOver:
                Button("Reset Game", systemImage: "arrow.counterclockwise") {
                    scoreboard.state = .setup
                }
            default:
                EmptyView()
            }
        }
        .padding()
    }
}


#Preview {
    ContentView()
}
```

- In Scoreboard, add a mutating method to reset all the players’ scores. 
  - For struct types, you mark any methods that might change the properties of that struct with the mutating keyword.

``` swift
import Foundation

struct Scoreboard {
    var players: [Player] = [
        Player(name: "Elisha", score: 0),
        Player(name: "Andre", score: 0),
        Player(name: "Jasmine", score: 0),
    ]

    var state = GameState.setup

    mutating func resetScores(to newValue: Int) {
        for index in 0..<players.count {
            players[index].score = newValue
        }
    }
}
```

``` swift
import SwiftUI


struct ContentView: View {
    @State private var scoreboard = Scoreboard()
    private var startingPoints = 0


    var body: some View {
        VStack(alignment: .leading) {
            Text("Score Keeper")
                .font(.title)
                .bold()
                .padding(.bottom)


            Grid {
                GridRow {
                    Text("Player")
                        .gridColumnAlignment(.leading)
                    Text("Score")
                }
                .font(.headline)


                ForEach($scoreboard.players) { $player in
                    GridRow {
                        TextField("Name", text: $player.name)
                        Text("\(player.score)")
                        Stepper("\(player.score)", value: $player.score)
                            .labelsHidden()
                    }
                }
            }
            .padding(.vertical)


            Button("Add Player", systemImage: "plus") {
                scoreboard.players.append(Player(name: "", score: 0))
            }


            Spacer()


            switch scoreboard.state {
            case .setup:
                Button("Start Game", systemImage: "play.fill") {
                    scoreboard.state = .playing
                    scoreboard.resetScores(to: startingPoints) //resetScores call
                }
            case .playing:
                Button("End Game", systemImage: "stop.fill") {
                    scoreboard.state = .gameOver
                }
            case .gameOver:
                Button("Reset Game", systemImage: "arrow.counterclockwise") {
                    scoreboard.state = .setup
                }
            }
        }
        .padding()
    }
}


#Preview {
    ContentView()
}
```

## 3 Create a unit test target
1. `+` `Unit Testing Bundle`
2. Name: `<FileToBeTested>Tests`

## 4 Test and implement your method

``` swift
//ScoreKeeperTests.swift
import Testing
@testable import ScoreKeeper

struct ScoreKeeperTests {

    @Test("Reset player scores", arguments: [0, 10, 20])
    func resetScores(to newValue: Int) async throws {
        var scoreboard = Scoreboard(players: [
            Player(name: "Elisha", score: 0),
            Player(name: "Andre", score: 5),
        ])
        scoreboard.resetScores(to: newValue)


        for player in scoreboard.players {
            #expect(player.score == newValue)
        }
    }
}
```

- Run: `Product > Test`. 