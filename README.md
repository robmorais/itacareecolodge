# Site do Itacaré Ecolodge

Site oficial da pousada: https://www.itacareecolodge.com.br

Primeira vez? Comece por [PRIMEIROS-PASSOS.md](PRIMEIROS-PASSOS.md) para preparar o computador.

## Como funciona

- É um site simples (HTML e CSS), sem banco de dados e sem programa para "compilar".
- Fica hospedado de graça no GitHub Pages.
- Tudo que é enviado (commit + push) para o branch `main` vai ao ar sozinho em 1 a 2 minutos.
- Não existe "área de rascunho": **o que você publicar, os hóspedes veem na hora**.
- Por isso, **teste sempre antes de publicar** (veja abaixo).

## Onde mudar o quê

| Quero mudar... | Onde fica |
| --- | --- |
| Textos da página inicial | `index.html` |
| Fotos | pasta `images/` (e o nome da foto em `index.html`) |
| Cores, fontes, espaçamentos | `assets/css/main.css` e `assets/sass/main.scss` (sempre os dois) |
| Links de reserva (Stays, Airbnb, Booking) e WhatsApp | `index.html`, mas cada link se repete em vários lugares (inclusive nas páginas de parceiros e de aves): peça à IA para trocar todos |
| Imagem que aparece ao compartilhar o link (WhatsApp, redes) | `images/preview-image.jpg` |
| Página para agências (`/parceiros/`) | `parceiros/_src/strings.py` (textos) e depois rodar o build (ver abaixo) |
| PDFs de apresentação para agências | `parceiros/apresentacao/` (manter o mesmo nome de arquivo) |
| Página de observação de aves (`/observacao-de-aves/`) | `observacao-de-aves/index.html` |

## Passo a passo de uma alteração

1. Peça à IA para atualizar o projeto (`git pull`), para começar da versão mais recente.
2. Descreva a mudança para o assistente de IA (Claude ou Gemini) em português, do jeito que você explicaria para uma pessoa.
3. Faça uma mudança por vez. Assim, se algo der errado, é fácil desfazer só ela.
4. **Teste antes de publicar** (passo obrigatório, mesmo que a IA diga que está tudo certo):
   - Dê dois cliques no `index.html` da página que você mudou (o da pasta principal, de `parceiros/` ou de `observacao-de-aves/`) para abrir no navegador.
   - Confira a parte que mudou e passe os olhos pelo resto da página: nada pode ter saído do lugar.
   - Diminua a largura da janela até ficar estreita como um celular e confira de novo.
   - Clique nos botões e links que você mexeu.
5. Só então peça à IA para fazer o commit e o push no `main`.
6. **Confira o site no ar** 2 minutos depois, no computador e no seu celular: https://www.itacareecolodge.com.br (se não aparecer a mudança, atualize a página).
7. Algo quebrou? Peça à IA: "desfaça meu último commit e publique de novo" (`git revert`).
   O site volta ao que era em 1 a 2 minutos.

Exemplo de pedido:

> Leia o README.md e o CLAUDE.md. Depois troque o texto de boas-vindas da página inicial por "...". Não publique ainda: me avise quando eu puder testar.

## Cuidados

- **Textos em português do Brasil**, no mesmo tom acolhedor do resto do site.
- **Fotos leves**: no máximo uns 300 KB e 2000 px de largura. Nome sem espaços nem acentos (ex.: `chale-varanda.jpg`).
- **Página de parceiros**: os arquivos `parceiros/index.html`, `parceiros/en/`, `es/` e `de/` são gerados automaticamente. Não edite direto; altere `parceiros/_src/` e rode `python3 parceiros/_src/build.py`.
- **Não mexa** em `CNAME` (tira o domínio do ar), em `assets/js/` nem nos arquivos de modelo `left-sidebar.html`, `right-sidebar.html`, `no-sidebar.html` e `html5up-helios.zip`.
- **Página nova?** Adicione o endereço dela em `sitemap.xml` para aparecer no Google.

## Para assistentes de IA

As instruções técnicas detalhadas (estrutura, convenções, armadilhas) estão em [`CLAUDE.md`](CLAUDE.md).
Leia esse arquivo antes de fazer qualquer alteração.
