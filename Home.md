[githubFavicon]: https://assets-cdn.github.com/favicon.ico
[oujsFavicon]: https://raw.githubusercontent.com/wiki/OpenUserJS/OpenUserJS.org/images/favicon16.png

## Welcome

Welcome to the ![icon](https://raw.githubusercontent.com/wiki/OpenUserJS/OpenUserJS.org/images/favicon16.png) OpenUserJS.org wiki!

### Guidelines for contributing

* Please do use absolute urls for GitHub references and don't use wiki urls or relative urls e.g.

`[githubFavicon]: https://assets-cdn.github.com/favicon.ico`
<br />
`[oujsFavicon]: https://raw.githubusercontent.com/wiki/OpenUserJS/OpenUserJS.org/images/favicon16.png`
<br />
`[![][oujsFavicon]](/about/someDocument) [some name ![on GitHub][githubFavicon]](https://github.com/OpenUserJs/OpenUserJS.org/wiki/someDocument)`

... so it looks like this... [![][oujsFavicon]](/about/someDocument) [some name ![on GitHub][githubFavicon]](https://github.com/OpenUserJs/OpenUserJS.org/wiki/someDocument) ... with the hopeful intention of this...
[some name ![on OpenUserJS][oujsFavicon]](/about/someDocument) [![on GitHub][githubFavicon]](https://github.com/OpenUserJs/OpenUserJS.org/wiki/someDocument)

... instead of...

```
[[some name | someDocument]]
```
The above could be subject to change... figuring out how to manage this on multiple sites still since GitHub via Gollum does a ton of rewrites that affects normal operations of markdown.

* Always use h2 through h6 and never use h1.
* First line should always be a h2 with the document title and should be the only h2. e.g.
```
## Some Title
```

* Images should always go in the images subfolder and never attached.
* All .md files should be in the first tier and never in a subfolder.
* Link and Image references should be camel-cased
* .md Links should not include the `.md`

