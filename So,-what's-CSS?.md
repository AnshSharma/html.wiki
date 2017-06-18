CSS is Cascading Style Sheets. Makes websites beautiful. As an example, and to see what exactly CSS can do, we'll work on HTML Links.

You know that things like `<a>`, `<p>`, etc. are called HTML tags. `<a>`, for example, is the anchor tag which is used to put in hyperlinks in our HTML document.

## Create a basic HTML document

Quickly create a bare-bones HTML file (the `index.html` you created while reading [the first article](https://github.com/AnshSharma/html/wiki/Getting-started-with-Sublime-Text) was a bare-bones HTML file) using your favorite text editor; alternatively you can use the same old file which you were using till now.

Add this to the body of the html document:

```html
<a href="www.superweirdwebsite.com">Click me to get teleported</a>
```

Look on the left hand side of the code editing window (in Sublime Text).

My left hand side panel looks like this:

```
▼ ansh
 index.html
```
💡 If you can't view the sidebar, do this: `View menu > Side Bar > Show Side Bar`. Alternatively, you can press <kbd>Ctrl</kbd>+<kbd>K</kbd> and then <kbd>Ctrl</kbd>+<kbd>B</kbd>.

Right click on `index.html` in the Side Bar, click on `Open Containing Folder...`. In the explorer window, open `index.html` with Google Chrome (or your favorite browser) and keep that browser open.

## Creating a CSS file

Create a new file by <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>N</kbd>. In the bar that appears at the bottom, type `style.css`. Press <kbd>Enter</kbd>.

## Linking this file to our HTML file

Before we start coding our CSS file, we need to tell our HTML file that it should check out `style.css` and follow the code that's written there to get beautiful. To do that, go to your `index.html` file.

In the `<head>` section of your html document, start typing `<link` and press <kbd>Tab</kbd>, Sublime Text should've auto-completed it to:

```html
<link rel="stylesheet" type="text/css" href="">
```

With a menu (thanks to us, we've already installed [AutoFileName](https://github.com/AnshSharma/html/wiki/Setting-up-advanced-features-in-Sublime-Text#installing-autofilename)). Click on `style.css` and you're done. Remember to save your work from time-to-time by pressing <kbd>Ctrl</kbd>+<kbd>S</kbd>.

### My code so far:

![code](http://i.imgur.com/sN7WcRG.png)
