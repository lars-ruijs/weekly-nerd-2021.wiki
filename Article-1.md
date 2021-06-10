# What Is Atomic Web Design and How Does It Work?
![molecule](https://images.unsplash.com/photo-1603126857599-f6e157fa2fe6?ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&h=550&q=80)
_**Article by** Lars Ruijs  • **Image by** Terry Vlisidis via [Unsplash](https://unsplash.com/photos/RflgrtzU3Cw)_

<br>

Not that long ago, Brad Frost introduced the term Atomic Web Design. Brad was interested in what web interfaces are composed of and how traditional design systems could be constructed in a more methodical way. An optimal UX is comprised of a lot more today than just the same letters, colors and layout. In his search for an appropriate term and metaphor, he saw similarities with chemistry. All matter in the universe, from water to steel, is composed of atoms. In a similar way, web interfaces are built out of smaller elements. This means that complete interfaces can be broken down into fundamental building blocks and from there they can be extended. This forms the basis of atomic design. When these atoms combine they form larger _molecules_, which in turn combine to form more complex _organisms_. 

<br>

> **We’re not designing pages, we’re designing systems of components.**<br>
> _— Stephen Hay_

<br>

In this article, I'll explain more about the elements that make up Atomic Web Design and tell you more about _how_ and _why_ you want to use it in your next project!

<br>

## Why should you use it?
1. **It's faster** <br> Working with a component library that is based on atomic design, will help to speed up the development process. It helps to avoid duplicated code because you use reusable components that in turn can be adapted to the location where the component is used. Just think about how many times you reuse an element on another page, albeit with minor modifications. When you've built a list of reusable components, it's also easier to quickly assemble prototypes that will look good too. This can help you test ideas quickly. And we all know that this allows you to quickly find out if it's actually a _good idea_.   

<br>

2. **It's more consistent** <br> When you work in a team, it is extra important that everyone works as consistently as possible. You don't want the button you create to look slightly different than the one someone else uses. In addition, you do not want to do the work that somebody else on the team has already done. 

<br>

3. **It's more flexible** <br> Atomic design components also make the development process more flexible. If your client wants you to make minor modifications to the buttons that you use, you will only have to change the buttons properties once. All the other elements that use this button, will automatically be updated with the new changes! _No more need to hunt for all the places where the same button is used._

<br>

## Get started
In the methodology of Atomic Design, there are five distinct stages, the first three of these are modeled after their equivalents in the world of chemistry. Each stage builds on the previous one. 

![image](https://user-images.githubusercontent.com/60745347/121573874-01a39d80-ca26-11eb-9067-7bc851a891f4.png)
### Atoms
Atoms are the smallest building blocks of our matter. When you apply this to interfaces, atoms are the smallest elements in your design. Think about elements that end up being an HTML tag, such as buttons, form inputs, and icons. Atoms can include more subtle elements that you would normally encounter in a traditional style guide as well. Think about colors, fonts, and certain illustrations. When you use atoms on their own they are often not very useful, but when you combine them with other atoms or other elements they can actually be one of the most important parts.

<br> 
 
![image](https://user-images.githubusercontent.com/60745347/121575304-8216ce00-ca27-11eb-96d5-ebec3de90684.png)
### Molecules
When atoms are combined they form molecules. Each independent atom brings its own properties and styling that combine to form something new and useful that you can consider the basis of your design system. As an example you see the image above, where the individual atoms label, input and button together form a usable whole. Molecules can be quite complex but the idea is not to make them too complex. Ultimately, the goal is to have a usable and reusable collection of atoms. 

<br>

![image](https://user-images.githubusercontent.com/60745347/121578063-88f31000-ca2a-11eb-9b42-64f339f66a18.png)
### Organisms
At this stage, a collection of atoms and molecules together form an organism. This stage is already a lot more complex than individual atoms or molecules. The example above shows a navigation bar of a website. It consists of 3 molecules which in turn are composed of several atoms. 
With this, the interface of your product starts to become more and more concrete. Because it consists of all sorts of elements, it is still very easy to make changes in one place that will modify an element in all the places where it is used.

An organism can also consist of a collection of the same molecules. For example, if you created a molecule for a product card, the collection of a group of products together can consist of several cards that make up an organism. 

<br>

![image](https://user-images.githubusercontent.com/60745347/121580160-b8a31780-ca2c-11eb-8288-46e8ca8d190c.png)
### Templates
This is the first phase within atomic design that breaks with the metaphor of chemistry. Templates consist of groups of organisms that are put together to form pages. This is where much of the design comes together and it is already starting to look more like a real website or app. You can think of it as a blueprint for the future real website. Like wireframes, it does not consist of real data. In the example, you'll again see the organism of the navigation bar reflected. Together with a header and text blocks, for example, this can be part of the homepage template. 

<br> 

![image](https://user-images.githubusercontent.com/60745347/121582361-3405c880-ca2f-11eb-81fb-67c6137bba67.png)
### Pages
The final stage are the pages of your website or app. Pages are the "real" versions of templates. All dummy texts are replaced for real texts and the images are replaced for the images the way they will eventually look.  It is an accurate representation of how the end user will eventually see the site as well. 

<br>

## Project Setup
In the project I am working on now, we are using React in combination with Styled components. This is perfect for using Atomic Design. Below I have a schematic of the folder structure we have maintained for component layout. 

```
components/
├─ atoms/
│  ├─ primaryButton/
│  │  ├─ primaryButton.jsx
│  │  ├─ primaryButton.styles.js
│  ├─ index.js
├─ molecules/
├─ organisms/
├─ templates/
```

Should you end up with many of the same type of atoms, for example because you have many different types of buttons, you can also choose to put them in their own folder. This keeps the folder structure a bit more organized. In our project, we worked with an `index.js` file, so that multiple components can be easily imported on one line later. 

<br>

## More to read
Want to read more about Atomic design? I used the articles below for this article and highly recommend reading them as well. 

- [How to build a webpage following Atomic Design?](https://medium.com/geoblinktech/how-to-build-a-webpage-following-atomic-design-ed81669098cd) By Solène Gardies via Medium.
- [Atomic Design Book](https://atomicdesign.bradfrost.com/table-of-contents/) a Book By Brad Frost.
- [Atomic Design](https://bradfrost.com/blog/post/atomic-web-design/) a blog post By Brad Frost.
- [What Is Atomic Web Design and Do I Need It?](https://speckyboy.com/atomic-web-design/) a blog post By Paul Andrew via Speckyboy.
- [Atomic Design Principles & Methodology 101](https://xd.adobe.com/ideas/process/ui-design/atomic-design-principles-methodology-101/) a blog post By Matt Rae via Adobe XD.