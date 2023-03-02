# Colors
In the `Color` class, there are a few preset colors such as:
- `Color.white`
- `Color.black`
- `Color.brand` - The color for #f8bd4f
- `Color.Backrooms.blue` - The color for #2736f2

# BetterText
Create Minecraft texts with hexadecimal colors:

```java
Text translated = new BetterText("demo.github.bettertext", TextType.TRANSLATION).withColor(Color.Backrooms.Blue);
Text literal = new BetterText("This is a demo", TextType.LITERAL).withColor(Color.brand)
```