Compose, a new way to create android with Declarative UI paradigm. Let's dive that 

## Composable Function
`@Composable` is a way of the Jetpack Compose work, where we built some kind of Widget-ish screen to display some UI. one thing you also can take note at that, the `Composable` function is must be called from another Composable function, just like when we are using the another suspend function operator.
```kotlin
// function declaration
@Composable fun MyFun() { … }
 
// lambda declaration
val myLambda = @Composable { … }
 
// function type
fun MyFun(myParam: @Composable () -> Unit) { … }
```
You can look more about how does the Composable work in here, [Compose From First Principles | Intelligible Babble](http://intelligiblebabble.com/compose-from-first-principles/).

## Recomposition
The way the compose work is also more or less similar with the Flutter one, where each time there's some change it state, it recompiled and rebuild so fast, contrast with the previous way of making an XML and set the view manually. 

It also have some similar effect with Const in flutter where it won't rebuild the UI that won't be changed, this can save a lot of time when building, one example is this
```dart
@Composable
fun NameList(
    header: String,
    names: List<String>,
) {
    Column {
        // this will recompose when [header] changes, but not when [names] changes
        Text(header, style = MaterialTheme.typography.h5)
        Divider()
        LazyColumn {
            items(names) { name ->
                // When an item's [name] updates, the adapter for that item
                // will recompose. This will not recompose when [header] changes
                Text(name)
            }
        }
    }
}
```
Here's some ref about how to build in Compose, [Ref.](https://developer.android.com/jetpack/compose/mental-model)