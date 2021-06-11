# Getting Started With SCSS
![css code](https://images.unsplash.com/photo-1610986603166-f78428624e76?ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&ixlib=rb-1.2.1&auto=format&fit=crop&w=1340&h=550&q=80)
_**Article by** Lars Ruijs  • **Image by** Ferenc Almasi via [Unsplash](https://unsplash.com/photos/NzERTNpnaDw)_

<br>

We are probably all familiar with the use of CSS to make our websites a lot prettier than the styling that comes from the browser by default. The simplicity of CSS has always been an important and welcome feature. CSS stylesheets are basically just long lists consisting of selectors and properties to give the perfect styling to a particular element. However, as the website you create gets bigger and more complex, your stylesheet will also get a lot longer. Although the functionality of CSS continues to improve continuously and new features are added, there are still things that are not possible with normal CSS. Even if new features were implemented, it may take years before all browsers support the new techniques. So that means that if you were to apply a new technique, some users with somewhat older browsers would see a completely different website.  

A few years ago, some clever developers proposed a better way to create stylesheets for the browser: SCSS (also known as SASS). It is a new way of writing CSS with a syntax similar to the existing form of CSS, but with additional features that should make it easier to work with more complex files. For example, SCSS comes with the ability to write functions, variables, conditional logic and loops. Because SCSS has a similar syntax to normal CSS, all valid traditional CSS code is also valid SCSS code. The SCSS you write is however not sent directly to the browser. It is first run through a preprocessor that converts your SCSS code to the traditional syntax of CSS so that as many browsers as possible understand it. You can use this preprocessor in your code editor. For example, there is an extension available for Visual Studio Code called "Live Sass compiler" that converts your SCSS to normal CSS as soon as you save the file. This is one of the easiest ways to start working with SCSS. 

_In this article I will show you some basic SCSS features that will hopefully get you excited to start trying SCSS for yourself._

<br>

## Partials
One of the features of SCSS is the ability to divide your CSS code into multiple pieces. This can prevent the stylesheet you are working with from becoming incredibly long as you are styling more and more elements. In SCSS, these are called partials. You create a partial by creating an extra file that starts with an underscore and then you give it an easily recognizable name. For example `_header.scss`. In it you collect all the styling you want to use for that particular element. Then when you want to use this element in your main file, you can import it with an @import. For example, to import the header element use: 

```scss
@import './header';
```

Of course you can come up with your own structure for organizing your elements. For example, one way is to use Atomic Web Design. If you want to know more about that, I encourage you to read my first article. 

<br>

## Nesting
When you learn to program you are also taught to work according to the DRY principle as much as possible. DRY stands for: Do not Repeat Yourself. You should try to avoid writing code that you have written before. This not only saves time, but also makes your final code file shorter. In traditional CSS, you still repeat yourself quite often. For example, with nested elements or when creating hover states. One of the finest features of SCSS that solves this problem is nested styling rules. Nesting in SCSS allows you to write elements that are nested in another element into the same selector. This makes your code less redundant and easier to follow. See the example below, the first is written in traditional CSS and the other in SCSS. 

```css
article.featured .top-article {
  background-color: hotpink;
}
article.featured .top-article section {
  border-left: 1px solid green;
}
article.featured .top-article section h1 {
  font-size: 1.5em;
}
```

```scss
article.featured {
  .top-article {
      background-color: hotpink;
    section {
       border-left: 1px solid green;
      h1 {
        font-size: 1.5em;
      }
    }
  }
}
```

<br> 

You can also use SCSS to nest media queries in the selector of an element that has different styling on a different screen size.

```scss
p {
  font-size: 1em;
  @media screen and (min-width:940px) {
    font-size: 0.9em;
  }
}
``` 

<br>

If you want to add a hover state to an element, this can also be easily nested. You use an ampersand sign for this purpose. 

```scss
a {
  color: black;
  &:hover {
    color: blue;
  }
}
```
 
<br>

## Mixins
Mixins are reusable sets of properties or rules that you mix in other rules. You define them with the @mixin keyword, and include them with the @include keyword. This is useful when you find that you keep passing some styling properties to different elements. For example, in the case of applying flexbox. These are often the same set of rules. Below is a code example where I create a mixin for centering something using flex. 

```scss
@mixin flexCenter {
   display: flex;
   justify-content: center;
   align-items: center;
}
```

<br>

When you want to use the properties of this mixin in an element, use @include as you see below. 

```scss
section {
  @include flexCenter();
  color: blue;
  padding: 1em;
}
```

<br>

Similar to functions in JavaScript, it is also possible for a mixin to pass parameters. This way you can make a mixin even more flexible and it can be used in more places. Below you can see how I define a parameter and how I send it along in an element. 

```scss
@mixin flexCenter($direction) {
   display: flex;
   justify-content: center;
   align-items: center;
   flex-direction: $direction
}
```

```scss
section {
  @include flexCenter(column);
  color: blue;
  padding: 1em;
}
```

<br>

## Conditions
Within mixins, you can also use conditional rendering. Similar to the if/else logic as you know it in JavaScript, you can specify conditions that something must meet before certain lines are returned. Below is an example where true is given as a parameter when something should get a light background and a "false" parameter value will return a black background. 

```scss
@mixin theme-colors($light-theme: true) {
  @if $light-theme {
    background-color: white;
    color: black;
  } @else {
    background-color: black;
    color: white;
  }
}

.banner {
  @include theme-colors($light-theme: true);
   .dark & {
    @include theme-colors($light-theme: false);
  }
}
```

<br>

## Variables 
In the example above, I am actually already using a variable. It is passed as a parameter to a mixin in this case, but you can also declare variables globally. You do this by using the dollar sign ($) and then the name of the variable. You can then use this variable anywhere in your code. You do not have to search for the place where you use this color, but you can change the color code in one place and then the color is changed in all the places where it is used. 

```scss
$textColor: hotpink;

h1 {
  color: $textColor
}
```

<br>

Meanwhile, it is also possible to declare variables in normal CSS syntax, but this was not added to CSS until a later version. Therefore, there will still be some browsers that may not support this. If it is important that your website works on as many browsers as possible, you better use the variables in SCSS. 

<br>

## Learn more
With this, I hope to have given you a little more knowledge about the basics of SCSS. But there is much more to learn! Below are some great resources I used for this article that will surely help you along:

- [Official SASS documentation](https://sass-lang.com/documentation) written by the SASS development team. 
- [How To Get Started With Sass Or SCSS — Part I](https://zeeshan-elahi.medium.com/how-to-get-started-with-sass-or-scss-part-i-dfc7faccf7e2). An article written by Zeeshan Elahi via Medium.
- [Getting Started with Sass](https://alistapart.com/article/getting-started-with-sass/) by David Demaree via A List Apart
- [Getting Started with SASS (with Interactive Examples)](https://scotch.io/tutorials/getting-started-with-sass) by Ken Wheeler via Scotch
