# Changelog

Mudanças no padrão — templates, tokens, regras e assets fixos.

Mantido pelo dono do repositório. Quem monta material lê para saber o que mudou desde a
última peça; as skills avisam quando a cópia local está atrás.

**Ação necessária** marca o que exige refazer ou revisar algo já montado. O resto
entra sozinho na próxima peça.

---

## 2026-12-23 — Hub: o deck sai em partes, um arquivo por slide

Quem monta pelo hub lê só os slides do roteiro, não mais o arquivo inteiro de 223 KB.

- `scripts/publicar` gera `optimall/modelos/apresentacao/` (`cabecalho`, um arquivo por slide e `fim`) a
  partir de `hub/modelos/apresentacao-16x9.html`, que segue sendo o único editado à mão e continua
  publicado inteiro, para ver todos os slides no navegador. Para se as partes não somarem o original
  ou se um slide estiver só no guia ou só no modelo.
- `hub/guias/apresentacao.md`: os slides têm o nome do arquivo e o guia ensina a juntar as partes.
- A descrição da apresentação no manifesto inclui proposta comercial com preço.

---

## 2026-12-23 — Deck: 23 slides novos, de agenda a proposta com preço

A biblioteca vai de 14 para 37 slides e passa a montar proposta comercial, para um shopping ou para um
grupo. As linhas e os títulos do deck inteiro ganham um acabamento só.

### Novo

- **Apoio** (`14` a `24`): agenda, jornada, antes e depois, quem usa, tabela, número único, caso, foto no
  disco, foto cheia, tela anotada e cronograma.
- **Proposta** (`25` a `36`): capa, o que ouvimos, duas frentes, grade de módulos, ficha de módulo, fluxo,
  indicadores, escopo, grupo, pacotes, investimento e próximos passos. A ordem está no README do design
  system.
- O texto desses slides é exemplo. O modelo do hub traz os 20 que não usam foto nem tela do produto; `21`,
  `22` e `23` pedem a pasta local (`fotos/deck-quiosque.jpg`, `fotos/deck-macbook-mesa.jpg`,
  `produto/deck-macbook-frente.png`).
- **Verde de confirmação** (`--sucesso`, `--sucesso-claro`): só no check da tabela.
- `scripts/conferir.py` acusa campo entre `[colchetes]` que ficou por preencher no deck e no post.

### Mudado

- **Linhas:** duas espessuras no deck inteiro, 3px sob o título (`--linha-titulo`) e 1px no resto
  (`--linha`). Divisória é degradê com opacidade (`--div`, `--div-centro`, `--div-branca`).
- **Títulos:** letras mais próximas, −0,03em no título do slide e −0,02em no de card.

---

## 2026-12-23 — Deck: o PDF abre certo no Mac e no iPhone

No leitor de PDF do Mac, os títulos com degradê saíam cobertos por um bloco escuro, as sombras
viravam caixas cinza e os pontos do fundo ficavam gigantes. Em qualquer leitor, os círculos grandes
perdiam a curva na metade de baixo.

**Ação necessária:** deck exportado antes desta data precisa ser montado e exportado de novo pelo
modelo atual. Confira primeiro os que já foram enviados a alguém.

### Mudado

- `templates/apresentacao/base.html` e `hub/modelos/apresentacao-16x9.html`: regras só do PDF
  (`@media print`). Título sobre claro em cor sólida (`--titulo-1`), sombra por `filter`,
  slide como bloco inteiro. Na tela nada muda.
- `design-system/apresentacao/slides/07-app-integracoes.html`: a mesma troca de sombra nos logos das
  integrações e no ícone da legenda.
- Pontos do fundo (`.pontos`) e borda de "Clientes que confiam no Optimall": viraram SVG com o
  degradê na própria cor, sem máscara. No PDF, os pontos somem aos poucos, como na tela, em vez de
  formar um retângulo. O uso nos slides mudou de `<div class="pontos">` para
  `<svg class="pontos"><use href="#grade-pontos"/></svg>`: slide antigo colado na base nova precisa
  dessa troca.
- Slide de depoimento (`13-citacao.html`): sai o símbolo gigante do fundo. Ficam o roxo, os pontos e o
  logo no canto da caixa.

---

## 2026-10-27 — Logo pack e guia visual do Optimall no hub

O time ganha um lugar só para baixar os arquivos da marca e ver as regras de uso, sem abrir o
repositório: `https://marcas.taclalabs.workers.dev/optimall/guia/`.

### Novo

- **Logo pack** (`optimall-logo-pack/` + `.zip`): logo colorido, branco e preto, símbolo e
  assinatura "Uma solução Optimall", em SVG e PNG transparente em várias larguras, mais os PNGs 2x
  do e-mail. São os mesmos arquivos oficiais do hub, sem nenhuma alteração.
- **Página de diretrizes** (`hub/logo-pack.html`, vira o `index.html` do pack): estrutura, logo,
  símbolo, assinatura, cores, tipografia, onde usar e o que não pode. Só regra que já está em
  `brand/`.
- **`scripts/logo-pack`** gera o pack em `saida/_logo-pack/`. O `scripts/publicar` gera de novo a
  cada publicação e envia a pasta para `optimall/guia/` e o zip para `optimall/optimall-logo-pack.zip`;
  o manifesto ganha `guia_visual` e `arquivos.logo_pack`.

### Mudado

- `scripts/publicar`: o Chrome que gera os PNGs roda com perfil próprio e sem prender a saída, para
  não travar quando o Chrome da máquina está aberto ou acabou de se atualizar.

---

## 2026-10-27 — E-mail: página branca, gradient mesh no topo e na faixa de CTA

O maintainer trocou o desenho do e-mail por um layout de newsletter de produto: página branca,
topo com gradient mesh, títulos grandes, conteúdo solto e alinhado à esquerda, imagens em
painéis e uma faixa de CTA no fim. O mesh usa só cores da paleta. Aprovado na prévia em 2026-10-27.

**Ação necessária:** e-mail montado antes desta data está no desenho antigo (faixa roxa com logo
branco + card de conteúdo). Os que ainda não foram enviados precisam ser remontados com
`/newsletter-optimall` a partir do briefing.

### Novo

- **Gradient mesh** — `mesh-claro` (topo, texto escuro por cima) e `mesh-roxo` (faixa de CTA,
  texto branco), com as receitas e as regras de contraste em `design-system/newsletter/tokens.md`.
  As imagens estão em `brand/assets/grafismos/mesh-email-topo.png` (600 × 400, some para
  transparente) e `mesh-email-cta.png` (600 × 240). No e-mail o mesh vai como imagem, porque
  Gmail e Outlook ignoram degradê em CSS.
- **`scripts/gerar-mesh.py`** gera as duas imagens pelo Chrome, sem nada para instalar, e
  imprime as receitas em CSS para deck, post ou web (`css`).
- **`89-faixa-cta-mesh`** — o fecho do conteúdo e o lugar do único CTA da peça: mesh roxo,
  título e frase em branco, botão branco.
- **Botão variante C** em `_button.html`: branco com texto `#9025F4`, só sobre o mesh roxo.

### Mudado

- **`01-header`**: em vez da faixa roxa com logo branco, o topo com o mesh claro, o logo
  colorido, o título da edição (46px), a linha de data e a imagem de abertura com borda fina,
  entrando no degradê. Componente com dois campos novos: `{{TITULO_EDICAO}}` e `{{LINHA_DE_DATA}}`.
- **Página** `#FFFFFF` (era `#FAF5FF`) e **tudo alinhado à esquerda** — fora o `06`, que é
  vitrine. Headline de abertura 26/32, título de seção 30/36.
- **`11-card-noticia`**: a imagem vai num painel de raio 20px — lavanda para arte, `#F9F8FC`
  com borda para print de tela, lavanda sem padding embaixo para PNG recortado —, com o texto
  solto embaixo e link opcional.
- **`08-destaque-numeros`** variante A: lista, um número por linha, número à esquerda e rótulo à
  direita, empilhando no mobile. Números por extenso, como em `brand/mensagens.md`. Saiu a
  exceção do rótulo de 14px.
- **`05` e `06`** em painel lavanda; **`12`** solto na página; **`13`** branco com borda.
- **Rodapé** (`90` + `91`) numa faixa lavanda `#FAF5FF`, alinhado à esquerda.
- `templates/newsletter/base.html`, a skill `/newsletter-optimall`, as guidelines
  (`layout-ritmo`, `email-compat`, `qa-checklist`), `brand/README.md` e, no hub, `BRAND.md`,
  `guias/email.md` e `modelos/email.html` (campos novos: `titulo-edicao`, `data`,
  `titulo-secao`, `titulo-cta`, `frase-cta`; imagem de artigo agora 800 × 800).
- `scripts/publicar` ignora a crase em volta de um endereço citado em Markdown — antes ela
  entrava no nome do arquivo e a publicação parava.

### Removido

- **`00-moldura-conteudo`**: não há mais card branco em volta do conteúdo.

---

## 2026-10-27 — O Optimall no hub de marcas, com a assinatura "Uma solução Optimall"

O time passa a usar a marca também pelo hub (`https://marcas.taclalabs.workers.dev/optimall/`),
que qualquer ferramenta lê sem clonar o repositório. Até aqui o Optimall estava no hub só de
forma provisória, com o logo antigo e a assinatura publicados a partir de outro repositório.

### Novo

- **Assinatura "Uma solução Optimall"** em `brand/assets/assinatura/` (preto, branco e colorido)
  e as regras dela em `brand/README.md`. A colorida usa no símbolo o lilás do logo oficial
  (`#BD7CFF`), no lugar do `#C084FC` da versão anterior.
- **`hub/`**: `BRAND.md`, guias de e-mail, apresentação, post e foto, e modelos HTML com
  `data-slot` (e-mail, deck com os slides que não usam tela, post com os cards que não usam tela).
- **`scripts/publicar`**: monta a pasta da marca, gera os PNGs dos logos e da assinatura, confere
  que todo endereço citado existe e que nenhuma tela ou foto de banco vai junto, e envia ao bucket
  com o manifesto por último. As chaves da assinatura são as mesmas que o Byfrost já usa.

### Mudado

- `scripts/conferir.py` aceita imagem pelo endereço do hub e campo de imagem vazio com
  `data-slot`, e conta os condicionais do Outlook só fora dos comentários.

---

## 2026-10-27 — E-mail: logo e imagem de abertura num card só, conteúdo num card

O desenho do e-mail ficou fixo em três partes, a pedido do maintainer na revisão da primeira
peça: o **card do header** (faixa roxa com o logo branco e a imagem de abertura colada nela), o
**card de conteúdo** (do título ao último bloco) e o **rodapé solto** sobre o fundo lavanda.

### Mudado

- `01-header`: faixa roxa da marca (`#9934FF`) com o logo **branco** oficial no topo e, colada
  nela, a imagem de abertura (`capa` do briefing), nas bordas do card, com raio só nos cantos
  de baixo. Sem imagem de abertura, o card fica só com a faixa. A faixa não muda no dark mode.
- `03-hero-image` deixa de ser a abertura da peça: serve para imagem em largura inteira no
  meio do conteúdo.

### Novo

- `00-moldura-conteudo`: o card branco (escuro no dark mode) que envolve todos os blocos de
  conteúdo, com as partes ABRE e FECHA. Obrigatório.

**Ação necessária:** e-mail montado antes disto, se ainda não saiu, ganha o novo header e a
moldura de conteúdo.

---

## 2026-10-27 — Repositório próprio do Optimall

O Optimall passa a ter um Marketing OS só dele: identidade, design system, templates e skills
de uma marca só, sem passo de escolha de marca e sem nada que não seja do Optimall. O
repositório é **público** — por isso algumas pastas ficam fora dele (abaixo).

### O que tem

- **Brand** (`brand/`): identidade; tipografia Halyard Text, carregada pelo kit web do Adobe
  Fonts (não precisa instalar, precisa de internet para exportar); logos oficiais do Figma
  *[BRAND] Optimall – ID Assets* — colorido, branco e preto, em SVG e PNG 2x (o branco é o logo
  sobre roxo no deck e no post); grafismos, `mensagens.md` (público B2B, módulos, números oficiais, voz, frases
  aprovadas), `links-oficiais.md` e `marca.json`. Marca aprovada pelo maintainer em
  2026-09-30.
- **E-mail** (`design-system/newsletter/`, `/newsletter-optimall`): 20 blocos e o botão VML,
  **já escritos na paleta do Optimall** — roxo `#9934FF` com texto branco no botão, lavandas
  nos fundos, `#9025F4` para link e destaque sobre claro, dark mode próprio. Header com o logo
  do Optimall, rodapé social com Instagram e LinkedIn, rodapé legal com `© Optimall` e só a
  Política de Privacidade. Não existe passo de troca de cor no fim da montagem.
- **Apresentação** (`design-system/apresentacao/`, `/apresentacao-optimall`): os 14 tipos de
  slide da *Apresentação Comercial 2026*, canvas 1920×1080, export em PDF.
- **Post** (`design-system/post/`, `/post-optimall`): os 7 modelos do *Social Media –
  Optimall*, canvas 1080×1350, export em PNG e legenda.
- **Foto** (`brand/photography/`, `/foto-optimall`): Style Lock novo — a mesma luz natural,
  lente e composição de sempre, em tons de roxo; o celular deixa de ser obrigatório no
  quadro; o elenco vai além do cliente do shopping, com lojistas, gerentes e equipe, num
  registro de negócio sem exagero.
- **Scripts**: `conferir.py` (paleta, sobras, variáveis e a própria marca), `exportar.py`
  (PNG e PDF, conferindo antes se a Halyard carregou) e `check-atualizacao.sh`. O `conferir.py`
  ignora os comentários do HTML e, no e-mail, acusa botão quebrado fora do Outlook.

### Fora do repositório

- **Telas do produto** (`brand/assets/produto/`) e **fotos dos posts** (`brand/assets/fotos/`,
  de banco de imagem) ficam só no computador de quem monta, no `.gitignore`. Os slides e
  posts apontam para elas pelo nome; o maintainer passa a pasta ao time por fora. Sem ela, a
  skill para e diz o que fazer.

### Pendente

- **Regra de envio do e-mail.** O sistema que dispara o e-mail ainda não passou as variáveis
  que aceita. Até lá, a peça sai **sem nenhuma variável `{{...}}`** — nem `{{email}}` no
  rodapé — e a entrega avisa.
- **Refs fotográficas próprias.** O Style Lock ainda não tem imagens de referência
  aprovadas; até lá, o prompt sai sem `--sref`.
