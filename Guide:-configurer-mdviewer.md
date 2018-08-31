L'extention firefox [Markdown Viewer](https://addons.mozilla.org/fr/firefox/addon/markdown-viewer) fonctionne plutot bien pour afficher des fichiers markdown avec la mise en page. Par contre il peut que les charactères avec accents ne s'affichent pas bien. Pour corriger cela modifier les configurations de firefox ainsi:
1. dans la bar d'adresse, mettez: `about:config`
2. confirmez que vous voulez vraiment les changer
3. mettez `intl.charset.fallback.utf8_for_file` dans le champs de recherche en haut
4. double cliquez pour changer la valeur à `true`

Il y a moyen de configurer [Markdown Viewer](https://addons.mozilla.org/fr/firefox/addon/markdown-viewer) avec du CSS pour rendre plus agréable la lecture des codes. Ci-dessous un exemple qui peut être activer grace à une autre extension qui s'appelle [Stylish](https://addons.mozilla.org/en-US/firefox/addon/stylish).

L'exemple ici fera un arrière plan noir avec du texte légér, mais il est facil de changer les couleurs pour garder juste la mise en page.

```css

@namespace url(http://www.w3.org/1999/xhtml);

@-moz-document regexp("file:///.+\\.md(#.*)?") {

  body
  {
    max-width: 80rem;
    background: black;
    color: whitesmoke;
    font-family: "Century Schoolbook L";
    text-align: justify;
  }

  pre
  {
    background: black;
    line-height: 1em;
  }

  h1, h2, h3, h4, h5, h6
  {
    text-align: left;
    font-weight: bold;
    color: cornsilk;
  }

  h6
  {
    font-weight: normal;
    color: cadetblue;
  }

  /* Rust gentle intro */
  code
  {
    color: black;
  }

  .hljs-keyword
  {
    color: darkorchid;
  }

  ul
  {
    padding: .5rem 0 .5rem 2rem;
  }
}
```
