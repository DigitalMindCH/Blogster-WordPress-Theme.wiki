# Customization

Blogster was written to make your digital life easier. Simplicity is what we aimed for and full control over every feature is what makes Blogster so unique. 

So we added `Theme Options` and created a kit with which you will be able to customize everything by just changing some variables.

Also, because we know that some people will want even more control, we threw our whole Sass folder into this theme. So you get literally everything we have and if you don't know Sass yet, you'll even learn some nifty new skills.

This should satisfy all skill level cravings for individualism, right? (If you find anything we could do better let us know at [blogster@digitalmind.ch](mailto:blogster@digitalmind.ch))

## Theme Cerebellum
This is our options panel that gives you the full control over the Blogster theme. It is the theme's control cockpit, like the cerebellum of your brain (see what we did there?)

### General
The `General Tab` is the place to start your customization adventure. Start off by choosing one of our color schemes, upload your favicon and all of these apple icon thingies, a modern site should provide.

In the head markup section, you can easily place things like Google Webfonts links or whatever needs to be placed within the head-tags of your site.

The body markup section is good if you want to add things like AddThis to your blog that require you to add some code within the body.

Custom CSS and JS are pretty self-explanatory, right? If not you probably should look at them as big blobs of nothingness, that you don't understand thus ignore and leave blank.

### Header
The `Header Tab` is what brings life to your site. And personality.

You can choose if you want to use our search icon within the top menu.

Then you can choose to upload a header image. This will replace the title display that will be added by default.

Also there is an option to upload a logo.

### Social Media
This panel is all about your social media activity. If your preferred social media icon does not appear in our options panel you're probably part of some weird underground community or you may just have forgotten to scroll down. (If you're really part of that underground community and we should add it to the options panel &#8594; drop us an [email](mailto:blogster@digitalmind.ch))

Paste your URLs and the icon will appear. Wizardry!

### Article Settings

Control what meta information should be displayed and make all kinds of decisions about the featured image display here.

Also choose what the featured category should be for the home page and there is also some space for the addThis code on the page, if you want to include it.

### Footer
Blogster comes with three footers. 

The first footer is widgetized and lets you add most anything you can find as Plugin. Also you can choose a layout for the first footer.

The second footer showcases a "one level menu" as well as a "back to top link" that you can choose to show or hide.

In the third footer you can add any text information you would like. Some prefer their copyright infos, whilst others may want to display their current relationship status. It also showcases your social media icons.

## Styling

Changing the style is very easy. We included a custom CSS section where you can add any CSS you want. It also supports Sass, for all of you preprocessor-users out there (you are awesome!). Also this enables you to use our Overwrite Kit.

For any changes you do, use the custom section within the Theme Options (or create a child theme, read [that part of the wiki first though](https://github.com/DigitalMindCH/Blogster-WordPress-Theme/wiki/4-Child-Theme).

Do not place any CSS within the `style.css` file, because it will not be applied.

If that is not enough, feel free to check out our Sass folder, we did include it.

### Minimal Changes

Here we'll show you how you would go about doing a minimal change.

In the example we changed the post titles from [Lato](https://www.google.com/fonts/specimen/Lato) (the sans-serif font used) to [Playfair Display](http://www.google.com/fonts/specimen/Playfair+Display) (the serif font used). In case you want to change the fonts, we recommend the Font Overwrite kit.

**Check out the [video](https://www.youtube.com/watch?v=FRnc-Ur4xTA) on how minimal changes are done**

The overwrite you'll read about next, should also be placed within the custom (S)CSS section as well.

### Overwrite Kits

Because we know a lot of people are uncomfortable with CSS, we've created _Sass Overwrite Kits_. Sass? Yes.

It may sound crazy to talk to all you guys who are afraid of CSS about Sass, but fear not. Sass is here to save the day, not give you nightmares (it is hauntingly awesome though).

Sass is a CSS preprocessor. What this means for you is, that you can change a few variables and have the same effect as if you rewrote our complete stylesheet. You'll be done within minutes and feel like a total Sass pro. That's what Blogster does. It boosts your self-confidence.

You absolutely want to feel like a stylesheet genius and personalize your theme even more? Then read on, you are about to uncover the secret of the Sass overwrite kits.

You find the color and font overwrite kits within this repo. Just copy their content, change the variables and paste them within the custom CSS section of the Theme Cerebellum.

#### Colors
The Color overwrite is what most of you will want. Even though we did create three different color schemes, we are aware, that not every taste can be satisfied with just three choices. So this overwrite opens up an infinity of choices. How’s that?

Our overwrite kit offers two ways of customizing colors.

The first is the palette overwrite, which is what we used for our three color schemes. The other is a more in-depth color overwrite, where you can work on the specific elements of the template.

In the following sections we'll explain a little more. It may be hard to grasp at first as it's a little dry but we've created a little video showing you how a palette overwrite would be done.
So first read through the following text, and then watch the video to see how it would work in practice.

##### Color Variables

When you look at the Overwrite Kit (open it with the editor of your choice. if you are opening it with the default though, you might not have nice syntax highlighting) you see it does start with color variables.

We created our color variables according to the HEX color code (e.g. #C7C6C5 = mediumgray). Therefore we don't have to look it up every time.

For the overwrite you might not necessarily need to create a new variable, but if you like you can create new ones.

You'd do it like this:

```` scss
// Rule:
$VARIABLENAME: COLOR;

// Example:
$magenta: #A81EA8;
````

VARIABLENAME can be anything except numbers, we recommend using color names. There are sites helping you with naming (check out [name that color](http://chir.ag/projects/name-that-color/) for accuracy and [BADA55](http://bada55.io/) if you are badass enough). 

For the color you can use any kind of color code you want. HEX, RGB, RGBA. And because it is Sass you can also use the [color functions](http://jackiebalzer.com/color). And to get color codes, check out [color picker](http://www.colorpicker.com/).

##### Palette Overwrite

For a simple complete overwrite replace the nine colors with colors to create a new color scheme. For best results try using colors of similar lightness. Or complete opposite. Which is what we did for our dark palette. Dark actually looks like this:

```` scss
$one:   invert($mediumgray);
$two:   invert(#FAFAFA);
$three: invert($darkgray);
$four:  invert($vulcan);
$five:  invert($blackrussian);
$six:   invert($lightgray);
$seven: invert($alabaster);
$eight: invert($white);
$nine:  invert($black);
````

##### Single Color Overwrite

You can go here and change every color variable on it's own. By default every variable has a color from the palette. So this could be useful if you create a palette overwrite but find that the menu absolutely needs to be red and go ahead and change it up (but please don't use true red here, we do not take responsibility for any eye cancer causes).

The variable names should be pretty straight-forward, if you have a problem figuring out what a variable means, feel free to open an issue or send us an email.

##### Video
There are a few tools that will make customization easier.

One of these being inspiration to create palettes. The best place we've found in the World Wide Web was [design seeds](http://design-seeds.com/). And to get those color codes really quickly, you might want to use a small [Add-On](https://addons.mozilla.org/en-US/firefox/addon/rainbow-color-tools/?src=search)(Firefox only - no bummer at all, since you all should be using it anyway)
And to visualize the palettes a little bit better, we created a [CodePen](http://codepen.io/mynimi/pen/oXJyVm?editors=010). You can mix your colors there and also see the defaults for the other two color schemes.

**[Video](https://www.youtube.com/watch?v=wIQAY-xFHts) on how the overwrite works**

#### Fonts

The theme uses two different fonts. One of them is a serif font the other a sans-serif font. Also there are a few different weights used. If you want to replace the fonts, try to find a font that uses different weights because it will create nicer typography.

Also provide some fallback standard typeface as well as a more generic fallback, if the second font fails as well.

When using another font, you want to make sure, that you actually link the Webfont. For that you want to use the custom head markup section within the theme cerebellum. (You can of course also do the whole @font-face stuff if you know how (this requires some work within the template folders), but this method just saves a lot of time, and the selection offered by Google is  quite vast.)

The following [video](https://www.youtube.com/watch?v=GWr3J76a5rQ) will show you how to go about changing fonts with the overwrite kit.

### Sass

So, if that is not enough for you, we're afraid to tell that we won't help you out any longer. Just grab our Sass folder and explore the stylesheets. We tried to split them up and organized them in a way that should be understandable.

Use Autoprefixer to help you with all of the prefixes and LibSass for fastest compiling.

And that is all we have to say about Blogster.

Oh wait, we forgot somethin':

<br>
**Have fun with it. And if you got any feedback for us, [drop us a line](mailto:blogster@digitalmind.ch). We'd appreciate it.**