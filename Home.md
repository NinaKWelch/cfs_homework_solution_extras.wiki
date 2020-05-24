# Step by step guide to completing Module 2 homework extra features

Before you start, check out the demo at at https://ninakwelch.github.io/homework_solution_extras/.

Take a minute to play around resizing the screen or use the Chrome Dev Tools to see how the layout looks on different screens. You can do this by clicking on the **Device Toolbar** icon on top left of the toolbar.

![](https://res.cloudinary.com/ninaw/image/upload/c_scale,w_700/v1588750022/devtools_2_vpboui.png)

Before you start, make sure you have completed the [homework](https://github.com/NinaKWelch/homework_solution/wiki) first. If you have, open it in your code editor (VSCode).

# HTML Document

Before we start adding features, let's go over the head section of our HTML document.

Every HTML page starts with the **document type declaration**. This lets the browser know you’re using HTML5.

```
<!DOCTYPE html>
```

The next element in HTML documents should always be `html`. This is the root element for web pages. 

The `html` element **must** contain the `head` and `body` elements.

```
<html lang="en">
<head>
  //...
</head>
<body>
  //...
</body>
</html>
```

The `lang` attribute tells the browser what language the **content** is written in. 

## Head

The `head` element contains information about the web page and it should always include a `title` element. This is what shows on the browser's title bar or on a page's tab.

You can also include a **meta description** that provides a brief summary of a web page. Search engines such as Google often display the meta description in search results.

```
<head>
  <title>Homework Extras</title>
  <meta name="description" content="Code First: Girls front-end developer course homework extra features.">
<head>
```

We must also specify what [character set](https://www.w3schools.com/html/html_charset.asp) we are using. By using UTF-8 (Unicode), we can include characters from just about any human language on our page.

Another important thing we need to do is to [set the viewport](https://www.w3schools.com/css/css_rwd_viewport.asp). This is essential for the correct scaling of our responsive web pages on mobile screens. 

You can also allow a choice as to which version of Internet Explorer to use, but this is no longer recommended.

```
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="ie=edge"> /* optional */
  //...
<head>
```

## Default styles

You may have noticed that even if you do not add any styles to your HTML document, the different elements will have some basic styles - the text inside the `h1` element is larger that the text inside the `p` element, or your `li` elements in a list will have numbers or bullet points.

The reason why this is so has to do with the fact that each browser (Chrome, Safari, Firefox, Opera, IE, Edge and so on) has some [default styles](https://www.w3schools.com/cssref/css_default_values.asp). 

If you were to look at an HTML page without any styles on different browsers, the page would look slightly different depending on the browser you use. 

The easiest way to make your page look exactly the same on all of the most popular browsers is to add a link to a stylesheet called [normalize.css](https://necolas.github.io/normalize.css/8.0.1/normalize.css) before the link to your `main.css`.

```
<head>
  //...
  <!-- stylesheets -->
  <link rel="stylesheet" href="https://necolas.github.io/normalize.css/8.0.1/normalize.css">
  <link rel="stylesheet" href="./css/main.css">
<head>
```

Another option is to [download normalize.css](https://necolas.github.io/normalize.css/) and add it to your _css_ folder and then link it to your page.

```
<head>
  //...
  <!-- stylesheets -->
  <link rel="stylesheet" href="./css/normalize.css">
  <link rel="stylesheet" href="./css/main.css">
<head>
```

Now that you are using _normalize.css_, you can remove `margin: 0;` from your `body` selector in `main.css` as that declaration is already included in _normalize.css_.

## Google Fonts

You are not limited to using only [web safe fonts](https://www.w3schools.com/cssref/css_websafe_fonts.asp) for you `font-family` property. One good option is to use Google Fonts.

You can select the font/s you want to use either from the [list of Google Fonts at w3schools](https://www.w3schools.com/howto/howto_google_fonts.asp) or from [Google Fonts homepage](https://fonts.google.com/).

The benefit of using Google Fonts homepage is, you can select how many styles of each font you want to import and you also get suggestions about good combos - two fonts that go well together.

### How to import fonts form Google Fonts homepage

1. Go to [Google Fonts homepage](https://fonts.google.com/)

2. Select **Roboto** by clicking on the red plus button

3. Click on the **Family Selected** tab that appears at the bottom

4. Select **Customize**

5. Add two styles: **regular 400** and **bold 700**

Try adding more styles - you will notice the **Load Time** indicator will change form **fast** to **moderate** and finally to **slow**. This indicates that it will take your page longer to load and this can be an issue on mobile browsers.

![](https://res.cloudinary.com/ninaw/image/upload/c_scale,w_700/v1588757651/googlefonts_1_gpyaio.png)
***

6. Select **Embed**

7. Copy the link and add it to the `head` of your document before the link to your `main.css`.

```
<head>
  //...
  <link rel="stylesheet" href="https://fonts.googleapis.com/css?family=Roboto:400,700&display=swap">
  <link rel="stylesheet" href="./css/main.css">
<head>
```

8. Change your `font-family` property in `main.css`

```
font-family: 'Roboto', Arial, Helvetica, sans-serif;
```

Notice that the Google Fonts have **quotation marks**.

You can also use `font` shorthand for `font-family` and `font-size`:

```
font: 16px 'Roboto', Arial, Helvetica, sans-serif;
```

### How to import more fonts

1. Click on **Roboto** title on the Google Fonts homepage or go to https://fonts.google.com/specimen/Roboto

2. Scroll to **Popular Pairings with Roboto**

3. Select **Open Sans** by clicking on the red plus button

4. Click on the **Family Selected** tab at the bottom

5. Select **Customize**

6. Add one style: **bold 700**

7. Select **Embed**

8. Copy the link and use it to replace the previous link

```
<link rel="stylesheet" href="https://fonts.googleapis.com/css?family=Open+Sans:700|Roboto:400,700&display=swap">
```

Now, **Open Sans** bold lettering is also available for us to use. We will use it for the branding.

There is one issue with imported fonts. When the page loads the text may flicker. This is because the imported font is not immediately available when the page loads, so the web safe font is shown instead. 

There are different ways to [optimise Google Fonts performance](https://www.smashingmagazine.com/2019/06/optimizing-google-fonts-performance/) for example with caching or hosting the font locally. 

We won't get into that for now, but let's add one bit of code to the `head` element (above the link to Google Fonts) that can improve performance.

```
<!-- start loading Google fonts with the initial request -->
<link rel="preconnect" href="https://fonts.gstatic.com/" crossorigin>
```

In any case, common fonts like Roboto and Open Sans are most likely already cached by your browser, so there will be no flicker once the website is live.

## Font Awesome

The other common feature of modern websites is icons. For example, social links are often best displayed as icon buttons.

A good resource for icons is [Font Awesome](https://www.w3schools.com/icons/fontawesome_icons_intro.asp).

1. Add a link to the `head` of your document before _main.css_, just like we did with Google Fonts.

```
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.13.0/css/all.min.css">
```

2. Go to [Font Awesome website](https://fontawesome.com/icons?d=gallery)

3. Select **Free** form the menu on the left

4. Write 'Facebook' to the search bar

5. Click on the first Facebook icon you see

6. Copy the HTML snippet above the icon 

![](https://res.cloudinary.com/ninaw/image/upload/v1588805793/fontawesome._1_lzex4j.png)

You can use this HTML snippet anywhere on you page and style it just like you would style your text. 

For example you could place is inside a link like so:

```
<a href="https://en-gb.facebook.com/"><i class="fab fa-facebook-f"></i></a>
```
***

### Before you continue, make sure to copy all the links we have added to the `head` of _page2.html_ as well.

# We're all set. Let's add some new features!

## Header

A website needs a name and usually you find it in the top bar. 

1. Open _index.html_ 

2. Add a link with a class of `brand` to the `header` element 

3. Place the name of your website inside the link enclosed in an `h1` element

```
<header class="topbar">
  <a href="./index.html" class="brand"><h1>Homework</h1></a>
  <nav class="main-navigation">
     //...
  </nav>
</header>
```

4. Remember to add the website name to _page2.html_ as well (notice the additional period mark)

```
<a href="../index.html" class="brand"><h1>Homework</h1></a>
```

5. Save _index.html_ and _page2.html_

6. Open _main.css_

7. Add new properties and values to `.topbar` CSS selector

```
/* HEADER */
.topbar {
    //...
    border-bottom: 1px solid #ff4000; /* adds a bottom border - optional */
    display: flex;
    justify-content: space-between; 
    align-items: baseline;
}
```

The topbar is now a **flex container** and the **flex items** within the container are spaced apart and aligned so that their baselines (the imaginary line upon which a line of text rests) match.

8. Add these CSS selectors, properties and values:

```
a.brand {
    margin-left: 30px; 
    color: rgb(255, 64, 0); /* same as #ff4000 */
}

a.brand:hover,
a.brand:active {
    opacity: 0.7; /* same as rgba(255, 64, 0, 0.7) */
}

a.brand h1 {
    text-transform: uppercase;
    font-family: 'Open Sans', Arial, Helvetica, sans-serif;
    font-weight: 700; /* same as bold */
    font-size: 1.2em;
}
```

9. Save your document and refresh the browser window

Your topbar should look like this:

![](https://res.cloudinary.com/ninaw/image/upload/c_scale,w_700/v1588815479/web_10_xdat7l.png)
***

## Hero

**Call-to-action** (CTA) buttons are often used on websites and landing pages to prompt users. 

Let's add one to our homepage, but first, let's replace the `h1` element in the homepage hero with `h2`.

```
<div class="hero flex-container">
  <div class="text-center">
     <h2>Welcome to my first HTML page!</h2>
     //...
  </div>
</div><!-- end of hero -->
```

This is important for the [semantic structure](https://www.w3schools.com/html/html5_semantic_elements.asp) of your page. You can always use the `font-size` property in your CSS to make the text bigger:

```
.hero div.text-center h2 {
    font-size: 2em;
}
```

1. Add a `button` element under the hero text on the homepage with a text `Click me!`

2. Add an `onclick` event to the `button` element with a value of `buttonAlert()`

```
<div class="hero flex-container">
  <div class="text-center">
     //...
     <button onclick="buttonAlert()">Click me!</button>
  </div>    
</div><!-- end of hero -->
```

`onclick` is an [HTML DOM event](https://www.w3schools.com/jsref/dom_obj_event.asp) and `buttonAlert()` is a [JavaScript function](https://www.w3schools.com/js/js_functions.asp). When the button is clicked, the function will be executed.

For the purposes of this exercise, we will use a very simple function that shows and alert with a "Thank you" text.

3. Add a `script` tag just above the closing tag for the `body` with this function:

```
<body>
  //...
  <script>
    function buttonAlert() {
      alert("Thank you");
    }
  </script>
</body>
```

4. Save your document

5. Open _main.css_

6. Add these CSS selectors, properties and values:

```
.hero button {
    background-color: #ff4000; 
    padding: 10px 15px;
    color: white;
}

.hero button:hover,
.hero button:active {
    background-color: #ff8000;
}
```

7. Save your document and refresh the browser window

Your hero should look like this:

![](https://res.cloudinary.com/ninaw/image/upload/c_scale,w_700/v1588827335/web_13_djjkbo.png)
***

## Footer

Let's add some social links to our footer element by using **Font Awesome icons**.

1. Open _index.html_

2. Wrap the `p` element inside the `footer` element with a `div`

3. Add another `div` above the `p` element (both should be inside the enclosing `div`) and give it a class of `flex-container`

4. Add links to Facebook and Instagram inside the inner `div`

```
<footer class="flex-container">
  <div>
    <div class="flex-container">
      <a href="https://www.facebook.com" class="social-link" aria-label="Facebook">
        <i class="fab fa-facebook-f"></i>
      </a>
      <a href="https://www.instagram.com" class="social-link" aria-label="Instagram">
        <i class="fab fa-instagram"></i>
      </a>
    </div>  
    <p>Made with <span class="heart">&hearts;</span> by Code First Girls &copy; 2019</p>
  </div>
</footer>
```

With [Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/), you can have flex containers within other flex containers as was done here.

The `aria-label` attribute for the `a` element has to do with [accessibility](https://www.w3schools.com/html/html_accessibility.asp). Our link contains **only icons** and no text, so we need to give some context about the link to people who use screen readers to navigate the web.

Accessibility is an important topic and should always be considered.

The other option is to add a tooltip for when user hovers over the link. We can do this by adding a `title` attribute:

```
<a href="https://www.facebook.com" class="social-link" title="Facebook">
  <i class="fab fa-facebook-f"></i>
</a>
```

5. Copy the footer form _index.html_ to _page2.html_

6. Save _index.html_ and _page2.html_

7. Open _main.css_

8. Add these CSS selectors, properties and values:

```
footer a.social-link {
    margin-right: 20px;
    width: 50px;
    height: 50px;
    border-radius: 50%;
    background-color: #fff;
    padding: 10px;
    text-align: center;
    font-size: 25px;
    text-decoration: none;
}

footer a.social-link:last-child {
    margin-right: 0;
}

footer a.social-link .fa-facebook-f {
    color: #3B5998; /* facebook brand color */
}

footer a.social-link .fa-instagram {
    color: #fb3958; /* instagram brand color */
}

footer a.social-link:hover,
footer a.social-link:active {
    background-color: #ccc;
}
```

Here, we are setting the values for `width`, `height`, `padding` and `font-size` properties in **pixels** as we want the social links to be absolutely square and non-responsive. This way we can make them appear perfectly round by using the [border-radius](https://www.w3schools.com/cssref/css3_pr_border-radius.asp) property value of `50%`. 

9. Save your document and refresh the browser window

Your footer should look like this:

![](https://res.cloudinary.com/ninaw/image/upload/c_scale,w_700/v1588820432/web_11_skp7ee.png)
***

## Media Gallery

Very often the videos you see on websites are first uploaded to YouTube or other video-sharing platforms and then embedded to the websites using [HTML iframe](https://www.w3schools.com/html/html_iframe.asp).

Let's embed a video to our media gallery on Page 2. 

1. Go to https://www.youtube.com/watch?v=_B8qiqeDrI0

2. Click on **Share** (below the video on the right)

3. Select **Embed**

4. Click **Copy** (bottom right)

![](https://res.cloudinary.com/ninaw/image/upload/c_scale,w_700/v1588822148/youtube_1_chavtn.png)
***

6. Open _page2.html_

7. Paste the link inside the `div` with an `id` of `media`

8. Remove the `width` and `height` attributes from the `iframe`

9. Add a `title` attribute ie. "Whale Shark - BBC Planet Earth" to the `iframe`

10. Wrap the `iframe` inside a `figure` element

11. Add a caption to both videos using the `figcaption` element with a class of `text-center` - `figcaption` can be the first or last child of a `figure` element

```
<div id="media" class="media-gallery">
  <figure>
    <iframe
      title="Whale Shark - BBC Planet Earth"
      src="https://www.youtube.com/embed/_B8qiqeDrI0"
      frameborder="0"
      allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture"
      allowfullscreen
    >
    </iframe>
    <figcaption class="text-center">Whale Shark documentary form BBC</figcaption>
  </figure>

  <figure>
    <video controls>
      <source src="../video/movie.mp4" type="video/mp4">
    </video>
    <figcaption class="text-center">Construction toy demo</figcaption>
  </figure>
</div><!-- end of media -->
```

Because the `iframe` has so many attributes, I have stacked them for better readability. This wont affect how the page displays.

11. Save your document

12. Open _main.css_

13. Add new properties and values to `.media-gallery` CSS selector

```
/* MEDIA GALLERY */
.media-gallery {
    margin: 50px 0;
    display: flex;
    flex-wrap: wrap;
    justify-content: space-evenly;
}
```

By using the `flex-wrap: wrap;` declaration for the flex container, the videos stack on top of each other if necessary.  

14. Add `.media-gallery iframe` CSS selector to `.media-gallery video` selector 

```
.media-gallery video,
.media-gallery iframe {
    width: 320px; 
    height: 180px; 
}
```

15. Add `.media-gallery iframe` to media queries

```
/* LARGER SCREENS */
@media only screen and (min-width: 700px) {
    //..
    .media-gallery video,
    .media-gallery iframe {
        width: 480px;
        height: 270px;
    }
}
```

16. Remove the space between the video and it's parent element caused by default styling

```
.media-gallery video {
    object-fit: none; 
}
```

17. Save your document and refresh the browser window

Your video gallery should look like this:

![](https://res.cloudinary.com/ninaw/image/upload/c_scale,w_450/v1588824824/web_12_uyrc0a.png) ![](https://res.cloudinary.com/ninaw/image/upload/c_scale,h_358/v1588824812/mobile_3_e4fk4j.png)
***

# All done!

## Demo

https://ninakwelch.github.io/homework_solution_extras/

## Links

- [completed index.html](https://github.com/NinaKWelch/homework_solution_extras/blob/master/index.html)
- [completed page2.html](https://github.com/NinaKWelch/homework_solution_extras/blob/master/pages/page2.html)
- [completed main.css](https://github.com/NinaKWelch/homework_solution_extras/blob/master/css/main.css)