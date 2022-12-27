# Overview
The term "CSS Isolation" used by this topic is mean to isolate the content of HTML files against other parts of Obsidian, not mean the [isolation CSS property](https://developer.mozilla.org/en-US/docs/Web/CSS/isolation) or [CSS isolation Property](https://www.w3schools.com/cssref/css3_pr_isolation.php).

In the viewpoint of this plugin "HTML Reader", it has to load the content of a HTML file to a content view element of Obsidian. Without CSS Isolation, the CSS styles of HTML files would affect overall Obsidian, so you may see some font faces become ugly.

# Possible Technologies
There are some technologies can apply CSS Isolation:
1. [Shadow DOM](https://developer.mozilla.org/en-US/docs/Web/Web_Components/Using_shadow_DOM)
2. `<iframe>`
3. CSS isolating packages

In my evaluating results inside Obsidian, I got:
1. "Shadow DOM" solution would has less side effects.
2. `<iframe>` solution is almost perfect but <ins>internal links cannot work normally</ins>.
3. Cannot find any properly CSS isolating package to apply.

Therefore, I take "Shadow DOM" as the implementation technology as CSS isolation mechanism for Obsidian.

# Shadow DOM

> _Shadow_ DOM allows hidden DOM trees to be attached to elements in the regular DOM tree — this shadow DOM tree starts with a shadow root, underneath which you can attach any element, in the same way as the normal DOM.

> ![](https://developer.mozilla.org/en-US/docs/Web/Web_Components/Using_shadow_DOM/shadowdom.svg)

> There are some bits of shadow DOM terminology to be aware of:
> * **Shadow host**: The regular DOM node that the shadow DOM is attached to.
> * **Shadow tree**: The DOM tree inside the shadow DOM.
> * **Shadow boundary**: the place where the shadow DOM ends, and the regular DOM begins.
> * **Shadow root**: The root node of the shadow tree.
>     <br /> --- from [Using shadow DOM - Web Components | MDN](https://developer.mozilla.org/en-US/docs/Web/Web_Components/Using_shadow_DOM)

## Implementation status
The code used in obsidian-html-plugin 1.0.6:

```typescript
const contentDiv = this.contentEl.createDiv();
contentDiv.setAttribute( 'style', 'transform: scale(1);' );
const shadow = contentDiv.attachShadow( {mode: 'open'} );
shadow.addEventListener( 'click', sdFixAnchorClickHandler );
...

let domW = parserW.parseFromString( cleanHtmlText, 'text/html', { includeShadowRoots: true } );

...
shadow.appendChild( domW.documentElement );

```
The `contentDiv.setAttribute( 'style', 'transform: scale(1);' );` would occupy isolating the CSS styles inside the Shadow Root. That means Shadow DOM cannot isolate all CSS styles very well.

The event handler `sdFixAnchorClickHandler` would scroll to the internal link target anchors while clicking them. Because <ins>the internal links inside Obsidian would be added some prefix string before "#"</ins>.

Side effects:
1. Some CSS effects cannot work properly
    1. `:target` pseudo-class event would never be fired (the target anchor is scrolled into, so `:target` would never be fired!)

## Some useful links

1. [Encapsulating Style and Structure with Shadow DOM ](https://css-tricks.com/encapsulating-style-and-structure-with-shadow-dom/) by [Caleb Williams](https://css-tricks.com/author/calebdwilliams/)
2. [Scoping CSS using Shadow DOM](https://blog.bitsrc.io/scoping-css-using-shadow-dom-a548985b73af) by [Viduni Wickramarachchi](https://viduniwickramarachchi.medium.com/?source=post_page-----a548985b73af--------------------------------)
3. [Shadow DOM ：獨立的Web組件](https://www.gss.com.tw/blog/shadow-dom-%EF%BC%9A%E7%8D%A8%E7%AB%8B%E7%9A%84web%E7%B5%84%E4%BB%B6) by [叡揚資訊](https://www.gss.com.tw/)

# CSS isolating packages
I tried to evaluating some CSS isolating packages.

## Cleanslate
[Cleanslate](https://github.com/premasagar/cleanslate) site
> **Cleanslate** is an extreme CSS reset stylesheet. It is used to reset the styling of an HTML element and all its children, back to default CSS values. It is composed exclusively of [!important rules](http://www.w3.org/TR/CSS2/cascade.html#important-rules), which override all other types of rules.

> It does not require any JavaScript – it’s just a CSS stylesheet. However, you may find it useful when used within JavaScript widgets, such as those created by [Sqwidget](https://github.com/premasagar/sqwidget).

This package reset many CSS styles to their default values, that means many CSS visual effects would different with original pages.
