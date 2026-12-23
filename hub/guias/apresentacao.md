# Optimall · apresentação 16:9

Deck comercial, proposta com preço, reunião com shopping, apresentação de módulo. B2B: fala com quem decide no
shopping. Sai em PDF (uma página por slide) a partir do HTML.

Regras da marca: `https://marcas.taclalabs.workers.dev/optimall/BRAND.md`.

## Briefing

Obrigatório: o objetivo do deck, o público (qual shopping ou grupo, quem estará na sala) e o
que cada slide precisa dizer (tópicos).

Padrão se faltar:
- Duração: 5 minutos ≈ 8 slides; 20 minutos ≈ 20 slides (o máximo).
- Ordem do deck comercial: **capa → números e clientes → problema → (plataforma e módulos) →
  segurança → encerramento**.
- Ordem da proposta: **capa de proposta → agenda → o que ouvimos → números e clientes → duas frentes →
  ficha de módulo (uma por módulo) → escopo → cronograma → investimento → próximos passos →
  encerramento**. Para grupo, o slide de grupo entra depois do escopo; os três pacotes entram no lugar do
  escopo quando o cliente ainda vai escolher.
- Preço, prazo, condição, caso e dor do cliente: só os que vierem no briefing. Nunca invente.
- Nome do shopping que não pode aparecer: capa padrão, sem nome.
- Números: só os oficiais do `BRAND.md`. Depoimento: só real, com nome e cargo, confirmado.

Antes de montar, escreva o roteiro (número, slide, o que ele diz em uma frase) e confirme com
quem pediu. Refazer 15 slides custa mais que discordar de uma lista.

## Modelo

O deck sai em partes, 1920 × 1080 por slide, Halyard pelo kit do Adobe Fonts: `cabecalho` (fonte,
estilos e a regra de impressão), um arquivo por slide e `fim`. Leia só os slides do roteiro. Para ver
todos de uma vez, abra `https://marcas.taclalabs.workers.dev/optimall/modelos/apresentacao-16x9.html`
no navegador. Slides:

| Slide | Quando usar | Limites |
|---|---|---|
| `00-capa` · capa (roxo) | primeiro slide, sempre | `frase` até 3 linhas curtas (padrão: a tagline); `linha-fina` até 110 caracteres |
| `01-numeros-clientes` · números e clientes | a prova: logo depois da capa | fixo: os 4 números oficiais e os 15 clientes |
| `02-problema` · problema (claro) | a dor que o Optimall resolve | `titulo` até 80; `lead` até 220; `texto` até 260; `faixa` até 200 |
| `10-seguranca` · segurança (branco) | LGPD, dados, criptografia | `titulo` até 70; os 2 cards até 60 cada |
| `12-titulo-texto` · título e texto | uma ideia só; com a classe `titulo-texto--roxo` vira divisor de seção | `tag` até 20; `titulo` até 70; `texto-1` e `texto-2` até 180 |
| `13-citacao` · citação (roxo) | depoimento real de cliente | `depoimento` até 200; `nome`; `cargo` |
| `11-encerramento` · encerramento (roxo) | último slide, sempre | fixo: tagline, *Fale com um consultor* e os contatos |

Apoio e proposta. Aqui **todo texto é exemplo**, inclusive o que está fora dos colchetes: troque pelo
do roteiro e confirme módulo e recurso com quem pediu. Mantenha o tamanho do exemplo (até uns 10% a
mais); o comentário antes de cada slide traz os limites.

| Slide | Quando usar | Limites |
|---|---|---|
| `14-agenda` · agenda | o que a reunião vai cobrir | 5 itens |
| `15-jornada` · jornada | um processo com etapas | 6 etapas |
| `16-antes-depois` · antes e depois (claro 2) | hoje × com o Optimall | 4 itens de cada lado |
| `17-quem-usa` · quem usa | o ganho de cada área | 6 cards |
| `18-tabela` · tabela (claro 2) | cruzar módulo e canal, ou plano e recurso | 6 linhas, 4 colunas |
| `19-numero-unico` · número único (roxo) | um número oficial do `BRAND.md` | 1 número |
| `20-caso` · caso | resultado real e autorizado de cliente | 1 resultado e 3 números |
| `24-cronograma` · cronograma (roxo) | implantação por semana | 6 colunas, 4 barras |
| `25-capa-proposta` · capa de proposta (roxo) | primeiro slide de uma proposta | logo do cliente no disco |
| `26-o-que-ouvimos` · o que ouvimos | cada dor ligada a um módulo | 4 pares |
| `27-duas-frentes` · duas frentes (branco) | dois conjuntos que se cruzam | 4 e 8 itens |
| `28-grade-modulos` · módulos em grade | uma família de módulos | 8 cards |
| `29-ficha-modulo` · ficha de módulo | um módulo em detalhe | 4 recursos |
| `30-fluxo-modulo` · fluxo (claro 2) | um processo na vertical | 4 passos |
| `31-indicadores` · indicadores (claro 2) | o que a gestão acompanha | 6 |
| `32-escopo` · escopo | incluído e opcional | 4 e 8 itens |
| `33-grupo` · grupo (roxo) | proposta para grupo de shoppings | 4 shoppings |
| `34-pacotes` · pacotes (claro 2) | três opções com preço | 4 itens cada |
| `35-investimento` · investimento | total, condições e composição | 4 linhas e o total |
| `36-proximos-passos` · próximos passos (roxo) | fecha a proposta, antes do encerramento | 4 passos |

### Montar o arquivo

Junte as partes na ordem do roteiro num arquivo `apresentacao.html`. No exemplo, o roteiro é capa,
agenda e encerramento; troque pelos nomes do roteiro (o mesmo slide pode repetir):

```sh
HUB=https://marcas.taclalabs.workers.dev
for p in cabecalho 00-capa 14-agenda 11-encerramento fim; do curl -fsSL "$HUB/optimall/modelos/apresentacao/$p.html"; done > apresentacao.html
```

No Windows (Prompt de Comando), numa pasta sem outro `apresentacao.html`:

```bat
set HUB=https://marcas.taclalabs.workers.dev
for %p in (cabecalho 00-capa 14-agenda 11-encerramento fim) do curl -fsSL %HUB%/optimall/modelos/apresentacao/%p.html >> apresentacao.html
```

Pelo conector do Claude, sem baixar nada: a ferramenta `modelo` entrega as mesmas partes.

No cabeçalho, troque só o `<title>`: é o nome que o PDF mostra na janela. Nos slides, troque só os
`data-slot`. O resto do cabeçalho e o fim ficam como estão. Não crie slide novo nem mude cor, fonte, tamanho ou posição. `numero` é o número do slide no rodapé, em sequência (capas,
cronograma e encerramento não têm).

- **Uma ideia por slide**, até ~60 palavras. Estourou: vira dois slides. Nunca fonte menor que
  24 px, nunca margem menor que 64 px.
- Linhas: a do título é mais grossa, as de lista e tabela são finas e em degradê. Já vêm nos modelos.
- O check verde é só da tabela.
- Alterne o fundo: roxo marca a virada; claro, claro-2 e branco dão respiro.
- Logo: branco sobre o roxo, colorido sobre claro — já estão nos slides. Nunca recolorir.
- Texto sobre o roxo é sempre branco. Texto roxo sobre claro é `#9025F4`.
- **Telas do produto** (plataforma, módulos, app, white label) não estão no hub: esses slides
  existem só no repositório da marca. Num deck que precise mostrar o produto, a tela vem do
  arquivo que o time recebe por fora, num `<img>` dentro de um card branco com raio de 40 px.
  Nunca gere nem redesenhe tela.

## Gerar o PDF

Abra o HTML no navegador para conferir (precisa de internet: a fonte vem do kit). Para o PDF:

```sh
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --no-pdf-header-footer \
  --virtual-time-budget=8000 --print-to-pdf="apresentacao.pdf" "file://$PWD/apresentacao.html"
```

No Windows, o caminho do Chrome é `C:\Program Files\Google\Chrome\Application\chrome.exe`.
O PDF sai em paisagem, uma página por slide. Se a letra sair diferente da Halyard, a fonte não
carregou: confira a internet e gere de novo — não entregue com outra letra.

## Conferência

- [ ] Roteiro confirmado; capa primeiro, encerramento por último.
- [ ] Nenhum texto entre colchetes sobrou, nem no `<title>`; nenhum texto estourando a área.
- [ ] Até ~60 palavras por slide; nenhuma fonte abaixo de 24 px.
- [ ] Números só os oficiais, com "+" e a legenda. Depoimento só real e autorizado.
- [ ] Logo branco sobre roxo, colorido sobre claro; texto sobre o roxo sempre branco.
- [ ] Encerramento com *Fale com um consultor* e os contatos oficiais.
- [ ] "o Optimall", nunca "a Optimall"; nada do Podi nem da Tacla Labs.
- [ ] Halyard em todo o texto; PDF com uma página por slide, em 16:9.
