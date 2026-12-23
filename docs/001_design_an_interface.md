
## 2 Inspect the size of your views using borders

- `RoundedRectangle(cornerRadius: 30)`: Shapes stretches horizontally and vertically to fill all available space because shapes in SwiftUI don’t have an ideal size. In turn, the enclosing VStack increases its size to contain the shape. Only the stack’s padding prevents the shape from extending to the edges of the screen.

``` swift
import SwiftUI


struct WelcomePage: View {
    var body: some View {
        VStack {
            RoundedRectangle(cornerRadius: 30)
                .frame(width: 150, height: 150)
                .foregroundStyle(.tint)
            
            Text("Welcome to My App")
                .font(.title)
                .fontWeight(.semibold)
                .border(.black, width: 1.5)
            
            Text("Description text")
                .font(.title2)
                .border(.black, width: 1.5)
        }
        .border(.orange, width: 1.5)
        .padding()
        .border(.purple, width: 1.5)
    }
}


#Preview {
    WelcomePage()
}
```

![alt text](001_001.png)

## 3 Use padding within stacks

``` swift
import SwiftUI


struct WelcomePage: View {
    var body: some View {
        VStack {
            RoundedRectangle(cornerRadius: 30)
                .frame(width: 150, height: 150)
                .foregroundStyle(.tint)
            
            Text("Welcome to My App")
                .font(.title)
                .fontWeight(.semibold)
                .padding(.top)
                .border(.black, width: 1.5)
            
            Text("Description text")
                .font(.title2)
                .border(.black, width: 1.5)
        }
        .border(.orange, width: 1.5)
        .padding()
        .border(.purple, width: 1.5)
    }
}


#Preview {
    WelcomePage()
}
```

![alt text](001_002.png)

## 4 Use a ZStack to embellish your graphic

``` swift
import SwiftUI


struct WelcomePage: View {
    var body: some View {
        VStack {
            ZStack {
                RoundedRectangle(cornerRadius: 30)
                    .frame(width: 150, height: 150)
                    .foregroundStyle(.tint)
                
                Image(systemName: "figure.2.and.child.holdinghands")
                    .font(.system(size: 70))
                    .foregroundStyle(.white)
            }
            
            Text("Welcome to My App")
                .font(.title)
                .fontWeight(.semibold)
                .padding(.top)
                .border(.black, width: 1.5)
            
            Text("Description text")
                .font(.title2)
                .border(.black, width: 1.5)
        }
        .border(.orange, width: 1.5)
        .padding()
        .border(.purple, width: 1.5)
    }
}


#Preview {
    WelcomePage()
}
```

![alt text](001_003.png)

### 5 Create the features page

- Create `FeaturesPage`
- Create `FeaturesCard`

``` swift
// FeatureCard.swift
import SwiftUI


struct FeatureCard: View {
    let iconName: String
    let description: String
    
    var body: some View {
        HStack {
            Image(systemName: iconName)
                .font(.largeTitle)
            
            Text(description)
        }
        .padding()
        .background(.tint, in: RoundedRectangle(cornerRadius: 12))
        .foregroundStyle(.white)
    }
}


#Preview {
    FeatureCard(iconName: "person.2.crop.square.stack.fill",
                description: "A multiline description about a feature paired with the image on the left.")
}
```

![alt text](001_004.png)

``` swift
//FeaturePage.swift
import SwiftUI


struct FeaturesPage: View {
    var body: some View {
        VStack {
            Text("Features")
                .font(.title)
                .fontWeight(.semibold)
                .padding(.bottom)
            
            FeatureCard(iconName: "person.2.crop.square.stack.fill",
                        description: "A multiline description about a feature paired with the image on the left.")
            
            FeatureCard(iconName: "quote.bubble.fill", description: "Short summary")
        }
        .padding()
    }
}


#Preview {
    FeaturesPage()
}
```

![alt text](001_005.png)

- To solve the width problem add a `Spacer`.
  - `Spacers` expand as much as possible to fill empty space in the direction of their containing stack.

``` swift
import SwiftUI


struct FeatureCard: View {
    let iconName: String
    let description: String
    
    var body: some View {
        HStack {
            Image(systemName: iconName)
                .font(.largeTitle)
                .frame(width: 50) // Para alinhar os icones
                .padding(.trailing, 10)
            
            Text(description)
            
            Spacer() // THIS!
        }
        .padding()
        .background(.tint, in: RoundedRectangle(cornerRadius: 12))
        .foregroundStyle(.white)
    }
}


#Preview {
    FeatureCard(iconName: "person.2.crop.square.stack.fill",
                description: "A multiline description about a feature paired with the image on the left.")
}
```

![alt text](001_006.png)

## 6 Combine screens with TabView

``` swift
import SwiftUI


struct ContentView: View {
    var body: some View {
        TabView {
            WelcomePage()
            FeaturesPage()
        }
        .tabViewStyle(.page) // lets you swipe left and right to change views
    }
}


#Preview {
    ContentView()
}
```

# 7 Define colors in the asset catalog
- Define colors in the `asset catalog`
- Use the + button at the bottom of the assets list to create a color set.
  - `GradientTop.`: `Red 0.852, Green 0.646, Blue 0.847`
    - View > Inspectors > Show Inspector.
    - click and choose None to use the same color for both light and dark appearance.
  - `GradientBottom`: `Red 0.954, Green 0.529, Blue 0.385.`


``` swift
import SwiftUI


let gradientColors: [Color] = [
    .gradientTop,
    .gradientBottom
]


struct ContentView: View {
    var body: some View {
        TabView {
            WelcomePage()
            FeaturesPage()
        }
        .tabViewStyle(.page)
    }
}


#Preview {
    ContentView()
}
```

## 8 Improve your app design

``` swift
import SwiftUI


let gradientColors: [Color] = [
    .gradientTop,
    .gradientBottom
]


struct ContentView: View {
    var body: some View {
        TabView {
            WelcomePage()
            FeaturesPage()
        }
        .background(Gradient(colors: gradientColors))
        .tabViewStyle(.page)
        .foregroundStyle(.white)
    }
}


#Preview {
    ContentView()
}
```
