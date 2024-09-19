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
Side effect is anything that change the state **outside** the `composable` function. The  ideal scenario is that the Composable function must free from side effect since it will trigger the recomposition.
```kotlin
var i = 0 // One thing, you should not set a exposed state variable like this
@Composable
fun ComposableCode() {
    i++ // Will caused some side effect since the changed of value
    Log.d(“Check”, “$i”)
    Button(onClick = {}){
        Text(text = "Click")
    }

}
```

## Effect Handler
**But**, sometimes you probably want to have some kind of Side effect in some scenario (like a one-off event). You can use the `Side Effect` API to work with that, this API can control such things.
- Switch Effect runs on a proper life cycle.
- selecting Effect is cleared when exiting Composition.
- reject Suspend Function is canceled when exiting Composition.
- Effects that depend on varying inputs are automatically cleared and run again when their values ​​change.

Here's some of that 
- **Laundhed Effect**, is a side effect that that run one time after initial recomposition and after some key state changed inside the parameter, to make things understand. Look at this code
``` kotlin
@Composable
fun MyCountdown() {
    var timer by remember { mutableStateOf(60) }
    Text("Countdown : $timer")
    LaunchedEffect(true) {
        while (timer > 0) {
            delay(1000)
            timer--
        }
    }
}
```
Look, since we defined the key to be a constant value (`true`), the inside code timer will be called once (so if you have some toggle mechanism to turn the value to be true / false), the code inside will be re-called again and again for each state-changed. One things example is when you create a splash screen where it only shows one time after an first initial launch of the app.

- **rememberUpdatedState**, this effects works well with `launchedEffect`, ensuring the value of a state won't be restarted after some key inside the `launchedEffect` are changed.

- **rememberCouroutineScope**, as for the `launchedEffect` that only works with Composable function, you can use this for creating a coroutine outside of a composable, like this on the samples of creating a snackbar
```kotlin
@Composable
fun MoviesScreen(snackbarHostState: SnackbarHostState) {

    // Creates a CoroutineScope bound to the MoviesScreen's lifecycle
    val scope = rememberCoroutineScope()

    Scaffold(
        snackbarHost = {
            SnackbarHost(hostState = snackbarHostState)
        }
    ) { contentPadding ->
        Column(Modifier.padding(contentPadding)) {
            Button(
                onClick = {
                    // Create a new coroutine in the event handler to show a snackbar
                    scope.launch {
                        snackbarHostState.showSnackbar("Something happened!")
                    }
                }
            ) {
                Text("Press me")
            }
        }
    }
}
```

There are more about this Side Effect API, but I will covered them later. Btw here's the ref to the [docs](https://developer.android.com/develop/ui/compose/side-effects)

## State Holder and State Management
In compose, there are kind of State management, but in summary, here's some of that 
- Composable: untuk manajemen state elemen UI yang simpel.
- State Holder: untuk manajemen state elemen UI yang kompleks. Berisi state elemen UI dan UI logic. 
- Architecture Component ViewModel: untuk dapat mengakses business logic sekaligus state UI atau Screen untuk menyiapkan data yang ditampilkan.

**ViewModel** on the other hand part of the Architecture Component, have two jobs, to take the data from data layer (repository) and set that data into the screen.

Also in some cases, ViewModel needs to handle for the state also to take care for configuration changes, integrate with the Hilt DI component, and etc..

Google also recommend you to store the ViewModel state on the `Screen` (not component) level of the app.
```kotlin
data class ExampleUiState(
    val dataToDisplayOnScreen: List<Example> = emptyList(),
    val errorMessages: String = “”,
    val loading: Boolean = false
)
 
class ExampleViewModel(
    private val repository: MyRepository,
    private val savedState: SavedStateHandle
) : ViewModel() {
 
    var uiState by mutableStateOf(ExampleUiState())
        private set
 
    val data: Flow<List<Data>> = repository.data
 
    // Business logic
    fun somethingRelatedToBusinessLogic() { /* ... */ }
}
 
@Composable
fun ExampleScreen(viewModel: ExampleViewModel = viewModel()) {
 
    val uiState = viewModel.uiState
    val data = viewModel.data.collectAsState
    /* ... */
 
    ExampleReusableComponent(
        someData = uiState.dataToDisplayOnScreen,
        onDoSomething = { viewModel.somethingRelatedToBusinessLogic() }
    )
}
 
@Composable
fun ExampleReusableComponent(someData: Any, onDoSomething: () -> Unit) {
    /* ... */
    Button(onClick = onDoSomething) {
        Text("Do something")
    }
}
```
Here's compose state guidelines about [state](https://medium.com/@takahirom/jetpack-compose-state-guideline-494d467b6e76)
