
## 1 Create an app with a list of players

``` swift
import SwiftUI


struct ContentView: View {
    @State private var players: [String] = ["Elisha", "Andre", "Jasmine"]


    var body: some View {
        VStack {
            ForEach(0..<players.count, id: \.description) { index in
                TextField("Name", text: $players[index])
            }
            Button("Add Player", systemImage: "plus") {
                players.append("")
            }
        }
        .padding()
    }
}


#Preview {
    ContentView()
}
```

![alt text](004a001.png)

## 2 Add scores

``` swift
import SwiftUI


struct ContentView: View {
    @State private var players: [String] = ["Elisha", "Andre", "Jasmine"]
    @State private var scores: [Int] = [0, 0, 0]


    var body: some View {
        VStack {
            ForEach(0..<players.count, id: \.description) { index in
                TextField("Name", text: $players[index])
                Stepper("\(scores[index])", value: $scores[index]) // + - ui
            }
            Button("Add Player", systemImage: "plus") {
                players.append("")
                scores.append(0)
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

![alt text](004a002.png)

## 3 Create your own player
- Create your own Player type to model all the data about a player instead. This approach makes it impossible for your data to become inconsistent.
  - Make the Player type adopt the `Identifiable` protocol. 
  - A `protocol` (similar to `interface`)defines a blueprint of methods, properties, and other requirements for a type. Meeting all those requirements is called conforming to that protocol.

- Make the Player type conform to the Identifiable protocol by defining an id property. 
  - The ID of a Player instance won’t change, even if the player’s name changes, and now multiple players can have the same name without SwiftUI getting confused.
  - SwiftUI uses this ID to tell the difference between a model changing and a completely new model. A UUID is a “universally unique identifier,” and using it guarantees that each instance of Player has a unique ID.

``` swift
import Foundation


struct Player: Identifiable {
    let id = UUID()

    var name: String
    var score: Int
}
```

- Update the code 

``` swift
import SwiftUI

struct ContentView: View {
    @State private var players: [Player] = [
        Player(name: "Elisha", score: 0),
        Player(name: "Andre", score: 0),
        Player(name: "Jasmine", score: 0),
    ]


    var body: some View {
        VStack {
            ForEach($players) { $player in
                TextField("Name", text: $player.name)
                Stepper("\(player.score)", value: $player.score)
            }
            Button("Add Player", systemImage: "plus") {
                players.append(Player(name: "", score: 0))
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

![alt text](004a003.png)


## 4 Improve your app design
- Tidy up your UI by using a Grid
- `Grid` and `GridRow` views are great for horizontally aligning views in multiple rows. These views work together to make sure each row of content is aligned in a perfect column.
- Add a GridRow above the ForEach to hold titles for the player and score columns. Use a .headline font to make the titles more prominent.
``` swift
import SwiftUI


struct ContentView: View {
    @State private var players: [Player] = [
        Player(name: "Elisha", score: 0),
        Player(name: "Andre", score: 0),
        Player(name: "Jasmine", score: 0),
    ]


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


                ForEach($players) { $player in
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
                players.append(Player(name: "", score: 0))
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