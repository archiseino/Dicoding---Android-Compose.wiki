How do we navigate wihtin compose?

## Principle of Navigation within Compose
There are 5 principle of navigation within an app
- Every app required to have a fixed start destination route. 
- Stack must save the state when navigate back from previous screen.
- Up button (at the top of the topBar) and Back button (at the sytem) must match when navigation
- Up button should not make you close the app, the back button do.
- Deep link should have the backstack flow same as the normal navigation.

## Navigation 101
There are important part in the Navigation Component within compose
- `NavHost`, a container as a host that display the current screen, it will recomposite after navigation.
- `NavGraph`, mapping each navigation flow and the screen within the app, it consist of the `route` (the string URL path as the way to navigate to the screen) and the `destination` (screen page that can be accessed).
- `NavController`, to execute a navigation process.
```kotlin
val navController = rememberNavController()
NavHost(
    navController = navController,
    startDestination = "first"
) {
    composable(route = "first") {
        FirstScreen()
    }
    composable(route = "second")
        SecondScreen() 
    }
 }
```

For navigating itself, it pretty simple, just defined the route in the `navigate` method
```kotlin
navController.navigate("second") 
navController.navigateUp()
navController.popBackStack()
```

## Arguments in Navigation
To send and receive a data within a navigation. you can setup some route with `/` follows up with the data. By default the arguments that got send are in String types, you can pass other types with the `NavType` method (it support String, Integer, Float, Long, Boolean, Parcelable, Serializable, dan Enum)

And lastly, you receive that data with the `backStackEntry` to get the data that match with the type data.
```kotlin
fun MyApp() {
    val navController = rememberNavController()
    NavHost(
        navController = navController,
        startDestination = "first"
    ) {
        composable(route = "first") {
            FirstScreen { messageContent ->
                navController.navigate("second/$messageContent")
            }
        }
        composable(
            route = "second/{content}",
            arguments = listOf(
                navArgument("content") {
                    type = NavType.StringType
                },
            )
        ) { backStackEntry ->
            SecondScreen(
                content = backStackEntry.arguments?.getString("content"),
                navigateBack = { navController.navigateUp() },
            )
        }
    }
}
```
by default, the argument `content` value will make an uri in this format. 
```xml
android-app://androidx.navigation/second/{value}
```