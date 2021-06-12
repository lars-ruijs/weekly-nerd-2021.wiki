# Design With Accessibility In Mind.
![css code](https://images.unsplash.com/photo-1600202751116-3e0226e1e7a0?ixid=MnwxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8&ixlib=rb-1.2.1&auto=format&fit=crop&w=1349&h=450&q=80)
_**Article by** Lars Ruijs  • **Image by** Daniel Ali via [Unsplash](https://unsplash.com/photos/ju1yFZkrxVg)_

<br>

The web is there for everyone. But not everyone is the same; many use their computer or browser in a different way than you may do yourself. For example, someone with a visual impairment might use a screen reader, and someone with a physical impairment might prefer to navigate the web with their keyboard instead of a mouse. In the Netherlands alone, one in eight people have a permanent disability. I am convinced that digital interactive products can make the lives of people with disabilities a lot more fun and independent. We as web developers have the task to create these experiences. You might expect that by now the open internet has become such an important necessity of life that accessibility would be fine. Yet there is still much to be gained, because too little attention is paid to the users of websites that do not resemble the web developer themselves. Exclusion happens when we solve problems using our own biases. We need to seek out those people who are excluded and use their experiences as opportunities to create new ideas and inclusive designs. 

In this article I will explain some tips that can already contribute a lot to the usability of your website for all types of users. 

<br>

## Effectively, we all have some sort of disability. 
When you think of someone with a disability you may quickly think of someone who is in a wheelchair, someone who is blind or deaf. Sure these are people with disabilities, but actually there are many more situations where someone has a disability, albeit temporary. The design team at Microsoft has made a short overview of situations in which someone can have a disability. This can be a permanent disability, which may have been there from birth or may have arisen later, such as after an accident. There are also temporary forms of a disability, for example when your arm is in a cast or when your hearing is impaired due to infected ears. Another form is the situational disability. This occurs on a daily basis for almost everyone. For example, while driving you may need to keep your focus on the road and as a result you cannot look at the screen of an app for a while. But also in situations where many people are present and it is noisy, it is very difficult to hear sounds well or to understand someone properly. 

<br>

> Everyone has abilities, and limits to those abilities. <br>
> -- Microsoft

<br>

By realizing that, in fact, anyone can have a disability at some point, it is also much more likely that you will take it into account. Therefore, designing for people with disabilities can help you create better designs that benefit everyone. 

![img](https://miro.medium.com/max/687/1*O_uTiQEz-z0XBX_lYSpceA.png)

_**Image by** Microsoft Inclusive Design Toolkit_

<br>

## Talk with your users
One of the most important steps in designing a good interface is talking with your users. In particular, start talking to people who are nothing like the people who are currently on your team. That way you'll get in touch with other ideas and get inspired to make your design even better. When talking to users with disabilities, pay extra attention to the situation in which someone uses your product. What is their posture, where is someone looking at, how does someone move their hands? Listen carefully to what someone has to say and ask the questions you want to know. 

In a recent project, I created an exclusive design for someone with a motor impairment. Before we could have a conversation with this person, we all had to make a first draft. This design was completely based on assumptions and did not appear to be the right solution for this person at all. If I had never talked to this person, I would probably have come up with a solution that would not have been useful. 

<br>

## Test early and often
The only way to be sure that what you have created is actually in line with what someone needs, is by testing. Especially when you are designing something for someone who uses their computer in a completely different way than you do. In my previous project, we had a testing moment with our user every week. This forces you to create a new prototype every week and then immediately test if this prototype works well. Because you only have a week, you can't make the prototypes perfect, but this allows more room for experimentation. If you can manage it, it is even better to test multiple versions of your prototype. For example, testing whether layout A works better than layout B. _Show don't tell_ is important here. If you only tell the user how you envision a different layout, chances are that the test person will not envision the same image as what you have in mind. This can lead to the test person saying they don't like the idea, even though the idea might have been good. 

When testing, it is again important that you look closely at your test subject's situation. How does he/she navigate through your site? How does the test subject sit in front of the computer? What does the test person do easily and what takes (too much) effort? Here it is sometimes important to keep your mouth shut. It is understandable that you want to help the test person along, but it does affect the test results. A test subject with a disability may simply take more time to complete certain tasks than you would. So allow someone to take time as well.

<br>

## Tools that can help you during the development process
You can test a number of things that are important for the accessibility of your website yourself. Below I have listed a few tools that can help you:

### Check color contrast
Use this tool to test if the contrast between two colors is sufficient. We all like white text on a colored background, but often the contrast is insufficient. This can lead to people not being able to read the text on your site properly. Think of the times you use your phone while the sun is shining brightly. You can use the tool here: [https://webaim.org/resources/contrastchecker/](https://webaim.org/resources/contrastchecker/)

### Simulate color blindness
Color blind people can sometimes not see certain colors well or in very rare cases cannot see colors at all. You can use a simulator to test color blindness. Use this to check if the visual hierarchy of your design is still sufficient if the colors suddenly look completely different, or perhaps the same. Google Chrome has this tool built in automatically. To use it, open the Developer tools by pressing F12. In the panel on the side, choose "Rendering" and choose "Emulate vision deficiencies". 

### Simulate vision problems
It is important that the website you create is also easy to use for people with poor vision. Therefore, test your site when it is zoomed 200%. Do the texts enlarge properly? Does the site still look good? You can also test blurry vision by using the same tools I described above. In Chrome, open the Developer tools by pressing F12. In the side panel, choose "Rendering" and choose "Emulate vision deficiencies". Choose "blurry vision".

### Validate your HTML
Valid HTML is always very important, but especially so for people who use a screen reader. Make sure you use elements that have the correct semantic value and provide clear alt texts for images whose content is important. You can check the validity of your HTML with a validator, such as [this one](https://validator.w3.org/) from W3.   

<br> 

## More to read
There is much more to read about accessibility. I used the resources below for this article and recommend you read them too!

- [Inclusive Design](https://www.microsoft.com/design/inclusive/) a set of principles and tools made by Microsoft.
- [Inclusive Design Toolkit](http://www.inclusivedesigntoolkit.com/whatis/whatis.html) by the University of Cambridge.
- [9 Ways You Can Make Your Website More Accessible](https://www.searchenginejournal.com/make-website-more-accessible/347450/) by Manish Dudharejia. 
