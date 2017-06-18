If you refresh your HTML page, you would see no change in appearance despite linking your `style.css` to your `index.html`. That's because you need to add code to your `style.css`. We have a hyperlink (anchor tag) in our html file, the output of which looks rather boring:

![output](http://i.imgur.com/HurOpRG.png)

I need to make my blue colored link to be more beautiful. For that I open up `style.css`. Now, CSS code is like:

```css
something {
    property: value;
}
```

* Note the curly brackets `{` and `}`, colon `:` and the semicolon `;`.
* Instead of `something` you'll put the name of that you want to beautify (we'll put `a` because we want to modify anchor tag).
* `property` tells what aspect of the tag you want to modify, for example fonts, text color, background color, etc.
* Lastly, `value` specifies what should the property be, for example, if the property is text color, the value can be blue, yellow, green or a hex code.

## Customizing the `<a>` tag using CSS

To begin with, type this in `style.css`:

```css
a {

}
```

Next, type in a property you want to modify, let's start with text color. The property to do that is simply `color`. The code should now look like:

```css
a {
    color: 
}
```

Remember the [ColorPicker](https://github.com/AnshSharma/html/wiki/Setting-up-advanced-features-in-Sublime-Text#installing-colorpicker) package we installed? Time to use it. Press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> to bring up Command Palette and then type `cp`. Press <kbd>Enter</kbd>. Choose the color you want as the text color, press OK.

> 💡 **Remember** to put a semicolon after the hex-code.

The final code should look similar to:

```css
a {
    color: #ff0000; 
}
```
> 💡 `#ff0000` is the same as `#FF0000`, **hex-codes aren't case sensitive**.