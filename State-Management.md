State Management is Compose is also similar in concept with the Flutter one, but there's some kind of mechanism here.

## UDF (Undirectional Data Flow)
The way how the UI is being refreshed is based on this concept. It consist of this steps
- Event (a quick time button click or edit text)
- SetState (set the state either from the mutableState or viewModel)
- ShowState (show the state) -> repeat

One example is on how we using the TextField composable
```kotlin
@Composable
fun FormInput(modifier: Modifier = Modifier()) {
    var name = "" // state
    OutlinedTextField(
        value = name, // display state
        onValueChange = { newName -> // event
            name = newName //update state
        },
        label = { Text("Nama") },
        modifier = Modifier.padding(8.dp)
    )
}
```

## State Properties
Earlier code looks fine, but it won't be show the ui since there's no recomposition. To solve that we must use some special properties to hold of the value of a state using these several tools
- `mutableStateof`
- `remember`
- `rememberSaveable`
```kotlin
fun FormInput() {
    var name by remember { mutableStateOf("") } //state
    OutlinedTextField(...)
```
You can use the `rememberSaveable` to make sure the state survives the configuration changes.

## State Hoisting
The State Hoisting is also pretty similar with the Stateful and Stateless Widget in Flutter. But in general, Stateful is when we store the 
State value (that mark with a `rememeber` variable), on constrast stateless doesn't have any state inside of the composable function (it only display the UI).

The way of State Hoisting work is also work the same, by passing some Composable function and state from the parent screen to the child element, the child can perform some operation based on those function and the state value itself. Here's the formula
```log
value: T, nilai state yang ditampilkan.
onEvent: (T) -> Unit, lambda yang menunjukkan event yang terjadi.
```
```kotlin
@Composable
fun StatefulCounter(modifier: Modifier = Modifier) {
    var count by rememberSaveable { mutableStateOf(0) }
    StatelessCounter(
        count = count,
        onClick = { count++ },
        modifier = modifier,
    )
}
 
@Composable
fun StatelessCounter(
    count: Int,           //state
    onClick : () -> Unit  //event,
    modifier: Modifier = Modifier,
) {
```

## Side Effect
