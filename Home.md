# Step by step guide to completing Module 2 homework extra features

Before you start, check out the demo at at https://ninakwelch.github.io/homework_solution_extras/.

Take a minute to play around resizing the screen or use the Chrome Dev Tools to see how the layout looks on different screens. You can do this by clicking on the **Device Toolbar** icon on top left of the toolbar.

![](https://res.cloudinary.com/ninaw/image/upload/c_scale,w_700/v1588750022/devtools_2_vpboui.png)

Before you start, make sure you have completed the [homework](https://github.com/NinaKWelch/homework_solution/wiki) first. If you have, open it in your code editor (VSCode).

# HTML document

Before we start adding features, let's go over the head section of our HTML document.

Every HTML page starts with the **document type declaration**. This let's the browser know you’re using HTML5

```
<!DOCTYPE html>
```

The next element on and HTML documents should always be `html`. This is the root element for web pages. 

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

## Head element

The `head` element contains information about the web page and it should always include a `title` element. This is what shows on the browser's title bar or a page's tab.

You can also include a **meta description** that provides a brief summary of a web page. Search engines such as Google often display the meta description in search results.

```
<head>
  <title>Homework Extras</title>
  <meta name="description" content="Code First: Girls front-end developer course homework extra features.">
<head>
```

We must also specify what [character set](https://www.w3schools.com/html/html_charset.asp) we are using. UTF-8 (Unicode) enables us to use characters from just about any human language.

We also need to instruct the browser, how to display our responsive web page on mobile screens. We do this by [setting the viewport](https://www.w3schools.com/css/css_rwd_viewport.asp).

We can also allow a choice as to which version of Internet Explorer to use, but this is no longer recommended.


```
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="ie=edge"> /* optional */
  //...
<head>
```


```


# Let's add some new features to the Homepage!

## Header

