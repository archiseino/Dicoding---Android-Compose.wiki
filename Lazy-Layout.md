Displaying the List effectively in Compose mean that you probably load the data one by one, There are kinds of Lazy Layout and we're going to unwrap that one by one.

**Notes** here's the list that exist within the Compose
- LazyColumn : same as a column, but to put the list item vertically
- LazyRow : same as a row, but to put the list item horizontally.
- LazyVerticalGrid : to put grid in column vertically (top to bottom)
- LazyHorizontalGrid : to put grid view horizontally (left to right)

## Parameter in LazyLayout
The parameter in LazyLayout and LazyList are mostly the same (also the content of the items), we will wrap that. Here's some samples code with LazyVerticalGrid
```kotlin
@Composable
fun ColorBox() {
    val list = remember { mutableStateListOf<Contact>() }
    LazyVerticalGrid(
        columns = GridCells.Fixed(2),
        contentPadding = PaddingValues(horizontal = 16.dp, vertical = 8.dp),
        verticalArrangement = Arrangement.spacedBy(16.dp),
        horizontalArrangement = Arrangement.spacedBy(16.dp),
    ) {
        item(span = { GridItemSpan(2) }) {
            …
        }
        items(list) { item ->
            …
        }
    }

}
```
one things to notice is that we do have some parameter to set the space padding and arrangement within the Constructor of the LazyList and LazyLayout itself. especially the `contentPadding`, where it put some padding value without the item being crop when scrolled.

For the items content itself, there's some block that you can use 
```kotlin
        item {
            Text(text = "Header 1", fontWeight = FontWeight.ExtraBold)
        }
        items(names) { name ->
            Text(name)
        }
        itemsIndexed(names) { index, item ->
            Text("Item at index $index is $item")
        }
    }
```
The item will load only one `item`, the `items` will load bunch of items, and lastly with `itemsIndexed` you can pass the items with some index information.

By default, the state of an item depends on the position of the item in the list / grid. But you can use some unique key to identify for each items for the case of recomposition.
```kotlin
   items(list, key = { it.id }) { item ->
```