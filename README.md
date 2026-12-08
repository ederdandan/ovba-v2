# OVBA — site oficial (versão do Claude, revisada)

Orquestra de Viola Brasileira de Atibaia · Atibaia/SP · desde 2005
Single-file (`index.html`) + dados em `data/`, pronto para GitHub Pages.

## O que já está neste pacote

- `index.html` — versão do Claude, com o WhatsApp novo **(11) 98181-4474**
  (`wa.me/5511981814474`) em todos os lugares.
- Notas internas removidas da tela (“ilustrativa, troque…”, “Coloque o ID…”).
- Agenda com as datas inventadas de 2027 removidas — agora mostra
  “Datas a confirmar” até as datas reais serem preenchidas no array `AGENDA`.
- Vídeos: `index.html` lê `data/videos.json` e mostra os 4 últimos vídeos
  do canal. Se o JSON falhar, usa os 4 últimos reais como reserva
  (Violerim / Projeto Culturando OVBA, jul/2026).
- YouTube em modal: qualquer link de vídeo abre um modal no site, sem sair
  para o YouTube; no modal há “só ouvir em segundo plano”.
- Só ouvir: botão “▶ só ouvir as últimas do YouTube” toca as 4 últimas
  publicações do canal em sequência numa barra fixa no rodapé (pausar,
  próxima, ver vídeo, fechar), enquanto a pessoa navega no site.
- Repertório: cada música tem “▶ ouvir 30s” (prévia de referência no
  iTunes, não gravação da OVBA) e link do vídeo no YouTube; “ouvir todas
  no YouTube” abre a playlist das 8 em modal.
- Menu (programa): além dos 3 temas, tamanho da letra de 85% a 130%
  (A− / A+, salvo no aparelho).
- Fotos: `data/photos.json` e `data/videos.json` são buscados com
  `?v=20261208e` para o celular não servir a versão antiga em cache.
- Próximos eventos: seção “Onde a viola vai tocar”, preenchida a partir
  do Instagram (`data/events.json`). Cada evento vem de um post do
  @ovba.atibaia, com data, hora, local, cartaz e link do post. O site
  mostra só os eventos futuros, em ordem, com “faltam N dias”, e esconde
  os passados sozinho. Para adicionar um evento novo: copie data, hora,
  local e link do post do Instagram, salve a imagem do cartaz em
  `assets/instagram/` e adicione uma entrada no início de
  `data/events.json`. Hoje só há 1 futuro: Violerim, 18/12/2026 às 09h,
  na EMEF Rita Lourdes Cardoso de Almeida Alvim (São Roque, Atibaia).
- **Identidade visual (v2, 08/12/2026):** cores e logos do Kit de Marca
  OVBA (Canva), enviados pelo Eder. Ponto de Cultura: #000000, #258e54,
  #8ebf21. OVBA: #2f8e54, #f8ffe3, #a9ca47, #95c2a5. Logos em `assets/`:
  `ovba-logo.png` (logo OVBA, fundo branco removido, usado no hero, no
  rodapé e como favicon) e `ponto-cultura/ponto-de-cultura-ovba.png`
  (logo Ponto de Cultura OVBA Atibaia SP, usado no bloco Ponto de Cultura
  da história, junto com o logo Cultura Viva do MinC em tamanho menor).
  Os 3 temas usam agora essas cores (destaque dourado/terracota trocado
  por verdes da marca). A v1 continua em
  https://ederdandan.github.io/ovba-v1/ sem essas mudanças.
- Versão no menu: rodapé do programa (MENU) mostra “Versão 2.0 · publicada
  em 08/12/2026” — serve para identificar qual publicação a pessoa está
  vendo quando reportar um problema (e se mostrar versão antiga, é cache
  do celular/navegador).
- Fotos do Instagram: clicar numa polaroid abre um modal com a foto grande,
  a descrição completa do post e, no rodapé, o link “ver a publicação no
  Instagram ↗”. Descrições completas em `data/photos.json` (campo
  `description`), conferidas nos posts em 08/12/2026.
- Integrantes: seção “Quem faz a OVBA” com os 23 membros do site original
  (`data/members.json`, conferido em 08/12/2026), miniaturas que abrem no
  modal com foto grande, função e link do Instagram do integrante. As fotos
  são carregadas direto do servidor do Google Sites (hotlink das URLs
  lh7-us.googleusercontent.com) — o download direto é bloqueado pelo Google
  (403), por isso não há cópia local. Se uma foto falhar, aparece as
  iniciais do nome. Atenção: a foto de Bruno Papini já está quebrada no
  site original, e a de Silvia Cintra é um avatar genérico.
- Fotos: `index.html` lê `data/photos.json`, já preenchido com os 4 posts
  mais recentes do @ovba.atibaia conferidos em 08/12/2026 —
  ver “Instagram” abaixo.

## Publicado

- Repo: https://github.com/ederdandan/ovba-v2
- Site no ar: https://ederdandan.github.io/ovba-v2/ — conferido em 08/12/2026,
  HTTP 200, `data/videos.json` e `data/photos.json` retornando, WhatsApp
  novo e links das redes ok.
- **Decisão em 08/12/2026:** atualizações ficam manuais por enquanto (vídeos
  do YouTube e posts do Instagram). Quando sair vídeo/post/evento novo, é
  só avisar que eu atualizo `data/videos.json` / `data/photos.json` /
  `data/events.json`. As Actions prontas estão guardadas em
  `update-videos-workflow.yml` e `update-instagram-workflow.yml` para
  ativar no futuro.
- **Pendente:** a Action de atualização diária dos vídeos ainda não está
  no repo. O token do GitHub aqui não tem a permissão `workflow`, então o
  push de `.github/workflows/update-videos.yml` foi recusado. O arquivo
  está pronto; para ativar, crie-o pelo site do GitHub em
  `.github/workflows/update-videos.yml` com o conteúdo do arquivo local
  de mesmo nome, ou reautorize o `gh` com a permissão `workflow`.
  Até lá, `data/videos.json` é atualizado manualmente — o site continua
  mostrando os últimos vídeos, só não atualiza sozinho.

## Vídeos sempre atualizados — como funciona

O YouTube tem RSS público, sem chave de API:
`https://www.youtube.com/feeds/videos.xml?channel_id=UC9Tu4fLFJg42OkiFVKhmjgA`
(canal “Ponto de Cultura OVBA”).

A Action `.github/workflows/update-videos.yml` (quando ativada, ver
“Publicado” acima) roda todo dia às 09h
(Brasília), lê esse RSS e atualiza `data/videos.json` com os 4 vídeos
mais recentes. O site lê o JSON local — sem CORS, sem chave, sem
depender de serviço de terceiro. Para testar agora: Actions > Run workflow.

Últimos vídeos conferidos em 08/12/2026 (RSS):
1. A Barata Diz que Tem | Violerim — 01/07/2026 — `2qXk-Lxwx4s`
2. Peixe Vivo | Violerim — 01/07/2026 — `GOCaVJFZgdM`
3. Andorinha Preta | Violerim — 30/06/2026 — `cWKjmMRLLlE`
4. Estória da Coca (Abóbora) | Violerim — 30/06/2026 — `33-WmsDl0rs`

## Fotos do Instagram sempre atualizadas — o limite real

O Instagram **não tem feed público** como o YouTube. Não há RSS, e
raspar `instagram.com` é bloqueado. O automático só funciona com:

1. A conta @ovba.atibaia como conta profissional/business, ligada a uma
   Página do Facebook;
2. Um token de acesso da Meta Graph API (`instagram_basic` /
   `instagram_manage_insights`), salvo como secret no repo;
3. Uma Action que chama
   `https://graph.instagram.com/me/media?fields=id,caption,media_url,permalink,timestamp`
   e grava `data/photos.json` no formato:
   `{"photos": [{"caption": "...", "url": "https://www.instagram.com/p/...", "img": "https://...jpg"}]}`.

Enquanto não houver esse token, `data/photos.json` é atualizado manualmente
a cada post — já está preenchido com os 4 posts mais recentes conferidos
em 08/12/2026, com a foto de cada post salva em `assets/instagram/` e o
cartão com link direto para o post no Instagram. Para adicionar um post
novo: baixe a imagem de capa do post, salve em `assets/instagram/`,
adicione uma entrada no início de `data/photos.json` (`title` curto,
`caption`, `url`, `img`, `d`, `type`) e suba — o site mostra os 4
primeiros da lista.

## Links das redes no site — conferidos

- YouTube: https://www.youtube.com/@ovba.atibaia ✓ (canal Ponto de Cultura OVBA)
- Instagram: https://www.instagram.com/ovba.atibaia ✓ (1.484 seguidores, 411 seguindo em 08/12/2026)
  Últimos posts conferidos: 23/11/2026 Violerim (18/12), 20/11/2026 Domingo Livre
  (06/12), 15/09/2026 Artesanato no Festival de Artes, 13/09/2026 JSG Classic.
  Estão em data/photos.json, com link direto para cada post.
- Facebook: https://www.facebook.com/ovba.atibaia ✓
- WhatsApp: https://wa.me/5511981814474 (novo, trocado em 08/12/2026)
