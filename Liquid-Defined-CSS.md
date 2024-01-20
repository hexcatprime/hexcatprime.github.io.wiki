# Dynamic CSS Based on Active Page

**header.html**
```html
{%- for path in page_paths -%}
{%- assign my_page = site.pages | where: "path", path | first -%}
    {%- if my_page.title and page.url == my_page.url -%}
        <a class="page-link active" class="author"href="{{ my_page.url | relative_url }}">{{ my_page.title | escape }}</a>
    {%- elsif my_page.title -%}
        <a class="page-link" class="author"href="{{ my_page.url | relative_url }}">{{ my_page.title | escape }}</a>
    {%- endif -%}
{%- endfor -%}
```
This augments the existing part of the navbar generation by introducing an if statement. It compares the nav element link url we're building to the page url we are currently on. I realize I'm revisiting the topic of my first blogpost [here][here].

## SCSS File Structure
- main.scss (imports minima)
- _sass
    - minima
        - _base.scss (body + tag rules)
        - _layout.scss (class rules)
        - syntax-highlighting.scss (idk)
    - minima.scss (color and text variables)

[here]: https://www.hexcat.net/tech/2023/12/26/pilot.html