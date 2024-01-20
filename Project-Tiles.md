#Motivation
I wanted a page to aggregate the projects I've been working on. A simple list would do, but I liked the idea of little tiles with a caption beneath.

Kramdown supports inline html, so I had a markdown file with html in it. For every project I wanted to add, I would have to write an additional 8 lines of html. The outcome wasn't especially readable.

#Solution
You can pass variables from the liquid include statement into the html. My markdown now has an include statement pointing to an html file.
**projects.md**
```liquid
{% include project.html url="https://github.com/hexcatprime/radialchord/" image="/assets/chord.jpg" description="radial chord" %}
```
Which points to:
**project.html** *sitting in _includes/*
```html
<figure>
    <a href="{{ include.url }}" target="_blank" rel="noopener noreferrer">
    <img 
    src="{{ include.image }}"
    alt="{{ include.url }}">
    <figcaption>{{ include.description }}</figcaption>
    </a>
  </figure>
```
Notice the include.x variables, they are pulling from markdown include statement. I'm using a figure in this example because it plays nice with my css rules.

target="_blank" in the "a" tag opens the page in a new window.



