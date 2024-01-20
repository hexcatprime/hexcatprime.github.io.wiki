Welcome to the hexcatprime.github.io wiki!
```bash
#run the following to host the site locally and update on file changes
bundle exec jekyll serve --incremental
```
    [localhost][localhost]

### Useful links
- [Github Pages][github]
- [Domain redirect][dns]
- [Jekyll][jekyll]
- [Jekyll Themes][themes]
- [Kramdown syntax][kramdown]
- [Liquid syntax][liquid]

> [!CAUTION]
> SCSS variables do not seem to work with @media queries. I encountered this when implementing dark mode with @media (prefers-color-scheme: dark). I had to switch back to CSS variables and then encountered some dependency issues, as the SCSS variables were referenced elsewhere and utilized methods not applicable to CSS color variables.

[github]:https://docs.github.com/en/pages/getting-started-with-github-pages/about-github-pages
[dns]:https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/about-custom-domains-and-github-pages
[jekyll]:https://jekyllrb.com/docs/
[themes]:https://jekyllrb.com/docs/themes/
[kramdown]:https://kramdown.gettalong.org/syntax.html#headers
[liquid]:https://shopify.github.io/liquid/basics/introduction/
[localhost]: http://localhost:4000/