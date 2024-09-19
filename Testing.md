UI Testing in compose is fun, until I don't know how to test that.

## ComposeRule
There are two option to make an compose rule
- **createComposeRule()** : to make a special rule for composable function such as the ComposeContentTestRule()
- **createComposeAndroidRule()** : to create a rule that can access into the Android framework such as Activity.

## Mnemonics in UI Testing
There are 3 rule that use must use within the UI testing with compose
- **Finder** : Find the element node that will be accessed.
- **Action** : Give some event on some action like click or text input
- **Assertion** : Doing some checks based on condition and state that tested.

Here's some basic UI testing of a button, we use the createComposeRule() since we don't use the Android framework yet.
```kotlin
class MyComposeTest {
 
    @get:Rule
    val composeTestRule = createComposeRule()
 
    @Before
    fun setUp() {
        composeTestRule.setContent {
            MyAppTheme {
                MainScreen(uiState = fakeUiState, /*...*/)
            }
        }
    }
 
    @Test
    fun myTest() {
        composeTestRule.onNodeWithText("Continue").performClick()
        composeTestRule.onNodeWithText("Welcome").assertIsDisplayed()
    }
}
```

## UI-Testing cheat sheet
Here's the list in Finder-Action-Assertion tools that you can use
| Category                     | Function                                    | Description                                                                                      |
|------------------------------|---------------------------------------------|--------------------------------------------------------------------------------------------------|
| **Finder**                    | `onNodeWithText`                            | Mencari elemen berdasarkan teks.                                                                 |
|                              | `onNodeWithContentDescription`              | Mencari elemen berdasarkan contentDescription yang ditambahkan pada Image atau Icon.             |
|                              | `onNodeWithTag`                             | Mencari elemen berdasarkan tag. Anda bisa menambahkan tag menggunakan modifier `testTag`.         |
|                              | `onNode(Matcher)`                           | Mencari elemen berdasarkan Matcher.                                                              |
| **Action**                    | `performTextInput`                         | Melakukan aksi untuk memasukkan input pada TextField.                                             |
|                              | `performClick`                             | Melakukan aksi untuk menekan elemen yang dipilih.                                                 |
|                              | `performScrollToIndex`                     | Untuk men-scroll tampilan ke index tertentu.                                                      |
| **Assertion**                 | `assertIs[Not]Displayed`                    | Memastikan suatu elemen terlihat di layar.                                                        |
|                              | `assert[DoesNot]Exists`                     | Memastikan suatu elemen eksis atau ada.                                                           |
|                              | `assertHas[No]ClickAction`                  | Memastikan suatu elemen memiliki aksi klik atau tidak.                                            |
|                              | `assertIs[Not]Enabled`                      | Memastikan suatu elemen dalam keadaan aktif atau tidak.                                           |
|                              | `assertEquals`                             | Memastikan apakah kedua nilai yang dimasukkan sama. Parameter pertama adalah nilai yang diharapkan (expected) dan parameter kedua adalah nilai yang sebenarnya (actual). |
|                              | `assert(Matcher)`                          | Memastikan sesuai dengan kondisi Matcher.                                                        |

Here's the docs of that [cheat sheet](https://developer.android.com/jetpack/compose/testing-cheatsheet)