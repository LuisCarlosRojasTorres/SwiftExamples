
## Create a list

![alt text](003_000.png)

``` swift
import SwiftUI


struct ContentView: View {
    @State private var names: [String] = ["Elisha", "Andre", "Jasmine", "Po-Chun"]


    var body: some View {
        VStack {
            List {
                ForEach(names, id: \.description) { name in
                    Text(name)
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

## Using a text field
- Create a TextField beneath the list and pass it a binding to the `nameToAdd` property. When someone types into the TextField, it changes the value of `nameToAdd`, and SwiftUI knows to update your view.
- A binding is a way for you to give one view access to state that another view owns. To create a binding to a state property, prefix the property name with $.
- Autocorrection doesn’t always recognize names, so it makes sense to disable it for the app. 

``` swift
import SwiftUI


struct ContentView: View {
    @State private var names: [String] = ["Elisha", "Andre", "Jasmine", "Po-Chun"]
    @State private var nameToAdd = ""


    var body: some View {
        VStack {
            List {
                ForEach(names, id: \.description) { name in
                    Text(name)
                }
            }


            TextField("Add Name", text: $nameToAdd)
                .autocorrectionDisabled()
                .onSubmit {
                    if !nameToAdd.isEmpty {
                        names.append(nameToAdd)
                        nameToAdd = ""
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

## 3 Pick a random element from an array
- Add a button below the text field that picks a random name from the list. You’ll display the picked name in a text view at the top of the app using a ternary conditional operator.

![alt text](003_001.png)

``` swift
import SwiftUI


struct ContentView: View {
    @State private var names: [String] = ["Elisha", "Andre", "Jasmine", "Po-Chun"]
    @State private var nameToAdd = ""
    @State private var pickedName = ""


    var body: some View {
        VStack {
            Text(pickedName.isEmpty ? " " : pickedName)


            List {
                ForEach(names, id: \.description) { name in
                    Text(name)
                }
            }


            TextField("Add Name", text: $nameToAdd)
                .autocorrectionDisabled()
                .onSubmit {
                    if !nameToAdd.isEmpty {
                        names.append(nameToAdd)
                        nameToAdd = ""
                    }
                }


            Divider()


            Button("Pick Random Name") {
                if let randomName = names.randomElement() {
                    pickedName = randomName
                } else {
                    pickedName = ""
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

## 4 Use a toggle to customize behavior

``` swift
import SwiftUI


struct ContentView: View {
    @State private var names: [String] = ["Elisha", "Andre", "Jasmine", "Po-Chun"]
    @State private var nameToAdd = ""
    @State private var pickedName = ""
    @State private var shouldRemovePickedName = false


    var body: some View {
        VStack {
            Text(pickedName.isEmpty ? " " : pickedName)


            List {
                ForEach(names, id: \.description) { name in
                    Text(name)
                }
            }


            TextField("Add Name", text: $nameToAdd)
                .autocorrectionDisabled()
                .onSubmit {
                    if !nameToAdd.isEmpty {
                        names.append(nameToAdd)
                        nameToAdd = ""
                    }
                }


            Divider()


            Toggle("Remove when picked", isOn: $shouldRemovePickedName)


            Button("Pick Random Name") {
                if let randomName = names.randomElement() {
                    pickedName = randomName


                    if shouldRemovePickedName {
                        names.removeAll { name in
                            return (name == randomName)
                        }
                    }
                } else {
                    pickedName = ""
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

## 5 Use a custom button label
- Customize the size of the button’s label by using a new initializer that takes two closures: one for the action and one for the label.

``` swift
import SwiftUI


struct ContentView: View {
    @State private var names: [String] = ["Elisha", "Andre", "Jasmine", "Po-Chun"]
    @State private var nameToAdd = ""
    @State private var pickedName = ""
    @State private var shouldRemovePickedName = false


    var body: some View {
        VStack {
            Text(pickedName.isEmpty ? " " : pickedName)


            List {
                ForEach(names, id: \.description) { name in
                    Text(name)
                }
            }


            TextField("Add Name", text: $nameToAdd)
                .autocorrectionDisabled()
                .onSubmit {
                    if !nameToAdd.isEmpty {
                        names.append(nameToAdd)
                        nameToAdd = ""
                    }
                }


            Divider()


            Toggle("Remove when picked", isOn: $shouldRemovePickedName)


            Button {
                if let randomName = names.randomElement() {
                    pickedName = randomName


                    if shouldRemovePickedName {
                        names.removeAll { name in
                            return (name == randomName)
                        }
                    }
                } else {
                    pickedName = ""
                }
            } label: {
                Text("Pick Random Name")
                    .padding(.vertical, 8)
                    .padding(.horizontal, 16)
            }
            .buttonStyle(.borderedProminent)
            .font(.title2)
        }
        .padding()
    }
}


#Preview {
    ContentView()
}
```

![alt text](003_002.png)