# Studio Vitu · link na bio

Site do link da bio do @studiovitu, em duas páginas:

- `index.html`: página inicial, com orçamento no WhatsApp, Behance, vaga da ideia e Instagram.
- `ideia/index.html`: formulário "Tem uma ideia?" (https://studiovitu.com.br/ideia/).

O estilo das duas fica em `assets/site.css`. Mudou o CSS? Aumenta o número em `site.css?v=1` nas duas páginas, senão o celular de quem já visitou continua com o antigo.

## Formulário de ideias
Guarda a ideia num banco no Cloudflare (`var API` em `ideia/index.html`). Se o banco falhar, oferece mandar pelo WhatsApp. Com `API` vazio, volta a mandar só pelo WhatsApp.
O que a pessoa digitou fica guardado só na aba dela, pra não perder se ela voltar.

## Trocar o número do WhatsApp
São dois lugares:
- `index.html`: link do botão "Pedir orçamento" (`https://wa.me/...`).
- `ideia/index.html`: `var WHATSAPP = '...'`.

## Navegador do Instagram
A maioria abre por ele. Por isso os links abrem na mesma aba (sem janela nova), as imagens são leves e as fontes ficam no próprio site.

## Capas do cartaz
São as imagens `assets/capa-*.webp`, listadas em `index.html` dentro de `id="capas"`.

## Logo
`assets/logo.svg` é a logo do site (já com o "studio" sobre o "v").
`assets/logo.png` fica só como ícone da aba e imagem de prévia do link.

## Publicação
GitHub Pages (branch `main`, pasta raiz), no domínio https://studiovitu.com.br (arquivo `CNAME`).
Settings → Pages → Source: *Deploy from a branch* → branch `main`, pasta `/ (root)`.
