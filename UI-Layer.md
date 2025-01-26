# UI Layer
The purpose of UI layer is to:
1. Convert App data -> UI specific data (processing the data)
2. Update UI element to UI specific data (presenting the data)
3. Deal with UI events (e.g. clicks, scrolls) and update UI accordingly
4. Go to step 1

## UI Concepts
### UI States
### Production of UI States
### How to expose data (get access to data)
### How to implement a data that consumes data (interactions)

UI layer is made of 2 things:
- [UI elements](#UIElements)
- [State holders](#UIStateholders)

## <a name = "UIElements"></a> UI Elements

You can make UI elements using Vews or Jetpack Compose functions using Kotlin language.

## <a name = "#UIStateholders"></a> UI State holders
They hold data, make it available to UI and deal with logic of your data. You design this model by always considering [SoC](./Principles#seperation-of-concerns)
