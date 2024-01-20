# Out of the Box Behavior
By default, the minima theme trawls through all "pages" and puts them into the navbar. This may be undesirable depending on your desired layout.

> [!WARNING] 
> The markdown files draw from a configured _layout in their frontmatter. One _layout is titled "page", do not confuse this with the liquid variable *site.pages*, they share no association.

**header.html**
```liquid
    {%- assign default_paths = site.pages | map: "path" -%}
    {%- assign page_paths = site.header_pages | default: default_paths -%}
```
These two statements control which files get added to the navbar in header.html. What's happening is as follows:
- default_paths equals a list of all .md files in the root directory
- if site.header_pages doesn't exist, use default_paths instead to generate the navbar

# Explicit Declaration of Navigation Pages
Go into your config.yml and create a new variable
**config.yml**
```yaml
header_files:
  - projects.md
  - blog.md
  - about.md
```
In my case, Jekyll will only link those three files in my navbar. If your file structure is nested, you will need to include the path too.

> [!NOTE]
> My original solution involved attaching an "order" variable to every page's frontmatter. The header would then sort the pages based on order and would discard any unordered pages from the list. Not ideal for this application.