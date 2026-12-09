# Studio Vitu · link na bio

Página única (`index.html`) para o link da bio do @studiovitu.

## Trocar a logo PNG pelo SVG
Em `index.html`, troque a linha
`<h1 class="logo-h1 logo-crop ..."><img src="assets/logo.png" ...></h1>`
por
`<h1 class="logo-h1 in" style="--i:1"><img class="logo" src="assets/logo.svg" alt="vitu"></h1>`
(o modelo da linha nova está no comentário logo acima dela).

## Publicar no GitHub Pages
Settings → Pages → Source: *Deploy from a branch* → branch `main`, pasta `/ (root)`.
