This might be a little new to you, because you're going to download a font, install it in your PC, and then change a few lines of code in your Sublime Text source files.

If you don't have a software that can handle zip files you can download [7-zip](http://www.7-zip.org/).

## Downloading the font

I'm using Anonymous Pro as the default font in Sublime Text, which I've downloaded from [this website](https://www.marksimonson.com/fonts/view/anonymous-pro). You can use this, or download any other font of your choice. Generally, we use Monospace fonts (the old school typewriter type fonts) whenever we code something because they highly improve readability.

## Installing fonts

To install a font, simply open the `.ttf` files one by one (there may be `.otf` files if you've downloaded a different font) and click on the install button.

## Changing the font in Sublime Text

Open Sublime Text. Go to `Preferences menu > Settings`. A window with two panes opens up. It's very important to remember that you've to make changes only in the **right-hand side** pane.

A typical code would look like this:

```
{
    "something": "something",
    "some_more":
    [
    "something"
    ]
}
```

What you've to do is to add a comma (`,`) just after the last character of the second-last line (the line which is above `}`) so that your code looks like this:

```
{
    "something": "something",
    "some_more":
    [
    "something"
    ],
}
```
Press the <kbd>Enter</kbd> key and put in this: `"font_face": "Anonymous Pro",` (Or the name of whatever font you want). Press <kbd>Enter</kbd> again and in the next line put this `"font_size": 11`. Note that I didn't put a comma (`,`) after the last character of my second-last line now. Finally, my code looks like this:

```
{
    "something": "something",
    "some_more":
    [
    "something"
    ],
    "font_face": "Anonymous Pro",
    "font_size": 11
}
```

Hit <kbd>Ctrl</kbd>+<kbd>S</kbd>. Your fonts have been changed successfully. Congrats! You've conquered Sublime Text. More shortcuts as we go along learning other things.

### Read more:

[So, what's CSS? &rarr;](https://github.com/AnshSharma/html/wiki/So,-what's-CSS%3F)