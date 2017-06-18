A blessing, as you might call it, that comes with Sublime Text is the ability to install packages (they're nifty little things that'll highly speed up your work). Along with this, I'm also going to tell you how to customize your text editor to suit your tastes.

## Installing Package Control

Fire up Sublime Text. Go to `Preferences menu > Install Package Control`. Wait for the installation to complete.

## Installing your first package

Although there are hundreds of themes available (more on how to install themes in the next section), we're just going to install a basic theme (and that's the one I use). Now that you've Package Control installed, open up the Command Palette (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd>).

Type `pcip` (Stands for Package Control: Install Package), press <kbd>Enter</kbd>. Search and install `1337` color scheme.

## Changing the color scheme

Go to `Preferences menu > Color Scheme > 1337 Color Scheme > 1337` and you're done. Congratulations! You now have a beautiful color scheme! Earlier your HTML tags were pinkish in color while now they appear a bit reddish.

## Installing more packages

### Installing more themes

Once you start coding large documents, you might find a need for more themes, perhaps you don't like the dark background, you want something that's light. Sublime Text has its own set of themes that it comes with, they can be found at `Preferences menu > Color Scheme > Color Scheme - Default`. If none of them appeal to you, you can:

Bring up Command Palette, then `pcip`, then `ColorSublime`. Let it install (you can check the installation progress at the bottom of the window).

After `ColorSublime` has installed, bring up Command Palette (<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd>). Start typing `ColorSublime`.

![](http://i.imgur.com/tyzM0di.png)

Click on `Colorsublime: Install Theme` or navigate to that using your keyboard arrow keys and press <kbd>Enter</kbd>. The progress can be viewed at the bottom bar of the screen ("Getting Theme list" in this case).

![](http://i.imgur.com/CDwpPMB.png)

Once its done, you can preview lots of themes using the up and down keyboard arrow keys. Press <kbd>Enter</kbd> to install and apply. Themes can be changed from `Preferences menu > Color Scheme`.

### Installing AdvancedNewFile

Highly simplifies the task of creating new files using Sublime Text. Let's install and try it out! For installation: `Command Palette > pcip > AdvancedNewFile`.

After the installation, if I remember correctly, it'll ask you to restart Sublime Text. Once you're done, press <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>N</kbd> for a new file. The plus point of this is (if you glance at the bottom bar) it's creating the new file in the same folder you've loaded, so say bye-bye to creating a new file and saving it in the correct folder.

### Installing AutoFileName

Do you remember the time when you type `<img src=" ">` and look up folders just because you forgot the name of the image file? Time-wasting, isn't it? Do this: `Command Palette > pcip > AutoFileName`. Problem solved. Like a boss.

### Installing ColorPicker

My favorite! Suppose you want to put some background color in your webpage, and you do: `<body background=" ">`. Now what to fill in between the double apostrophe marks? Those weird combination of letters and numbers are called hex-codes, but you don't remember what's the code for blue (don't worry nobody does). So you've two options:

* Do a google search. "What's the hex-code for sky blue?"
* Install a Sublime Text Package! Woohoo! Do this: `Command Palette > pcip > ColorPicker`

To use it: `Command Palette > cp` (`cp` is short for `ColorPicker`)

### Read more:

[Changing the display font in Sublime Text &rarr;](https://github.com/AnshSharma/html/wiki/Changing-the-display-font-in-Sublime-Text)