Let's dive in to how to build some layout-ing in Compose

## Basic Building Blocks
There's some base for making layout in Compose, there's some of them.
- Column : Put the element horizontally
- Row : Put the element vertically
- Box : Put the item in front / back of the element (kind of like a stack)

Remember that these base building blocks are also have some argument (can be named or default constructor), but we will dive that later, but you should use this to layouting the children for this blocks.
```kotlin
@Composable
inline fun Row(
    modifier: Modifier = Modifier,
    horizontalArrangement: Arrangement.Horizontal = Arrangement.Start,
    verticalAlignment: Alignment.Vertical = Alignment.Top,
    content: @Composable RowScope.() -> Unit
)
```

## Arrangement
Arrangement is the way how arrange the items within one layout, it can be used for `Column` and `Row`, but here's some of them.
- Space Between: start and end elements attached to the side of the space, the rest of the space is flat.
- Space Around: the remaining space will be divided into distances on the left and right of each element.
- Space Evenly: the remaining space will be divided equally among all elements.
- End(LTR): all elements are arranged at the end.
- Center: all elements are arranged in the center.
- Start(LTR): all elements are arranged at the start.

## Alignment
Alignment Horizontal Determines how elements are positioned within their available horizontal space in the container.
- Alignment.Center: Centers the element horizontally within its container.
- Alignment.Start: Aligns the element to the left edge of its container.
- Alignment.End: Aligns the element to the right edge of its container.
- Alignment.CenterVertically: Vertically centers the element within its container.

Alignment Vertical Determines how elements are positioned within their available vertical space in the container.
- Alignment.Top: Aligns the element to the top edge of its container.
- Alignment.Bottom: Aligns the element to the bottom edge of its container.
- Alignment.CenterHorizontally: Horizontally centers the element within its container.

For box, you have this:

![image](https://github.com/user-attachments/assets/45bff565-0011-4cc0-818b-783f3a8a679f)


## Modifier
Modifier is a parameter to modify a composable function. One such example is change the TextSize, Adding some Padding / Margin, and etc. The way styling works in compose differ in many way with the XML ones. One such implementation is how we use the `Image()` composable with modifier
```kotlin
        Image(
            painter = painterResource(R.drawable.avatar1),
            contentDescription = "Avatar",
            modifier = Modifier
                .padding(4.dp)
                .border(2.dp, Color.Green, CircleShape)
                .clip(CircleShape)
                .size(60.dp)
        )
```
**Notes:** remember the order of the modifier are important because the styling are defined from top to the bottom, so this modifier would add the padding first, then create the circle border.

You also can set the element to have some actions in them, there's some of them
- clickable : add the click mechanism
- draggable : create a draggable mechanism
- selectable : make the content are selectable
- swipeable : give the action swipe

Lastly, for the padding and margin itself, there's no concept of margin in compose, but you can somehow make effect of with the padding modifier. The `Padding` modifier consist of these function
- padding(all = ) // all values
- padding(start=, top=, bottom=, end=) // 4-side margin
- padding(horizontal=, vertical=) // margin-padding able to set the margin between the content.

**Notes:** as for the best practice itself, you should use the named arguments for each composable function, so each elements have the same consistency of ui and not affected by the parent element, unless they are to.
```kotlin
@Composable
fun ButtonWithText(text: String, modifier: Modifier = Modifier) {
    Button(
        onClick = {},
        colors = ButtonDefaults.buttonColors(colorResource(R.color.purple_500)),
        modifier = modifier.padding(4.dp)
    ) {
        Text(text, textAlign = TextAlign.Center)
    }
}
```

Btw, here's the list of modifier in compose
[List of Compose modifiers - Jetpack](https://developer.android.com/jetpack/compose/modifiers-list)