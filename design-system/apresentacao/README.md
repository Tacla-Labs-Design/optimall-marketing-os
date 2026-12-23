# Design System — Apresentação

O sistema visual dos decks e apresentações do Optimall. Canvas fixo **16:9, 1920 × 1080**.

```
tokens.md        Cor, degradês, vidro, Halyard, grafismos, logo
slides/          Os 37 tipos de slide: 14 do deck comercial, 23 de apoio e proposta
guidelines/
  ├── canvas-16-9.md    O canvas fixo, a escala de tela, o export em PDF
  ├── layout-ritmo.md   Hierarquia dentro do slide e ritmo do deck
  └── qa-checklist.md   Checklist obrigatório antes de entregar
```

Shell de montagem: `templates/apresentacao/base.html`. Procedimento: `/apresentacao-optimall`.

## Autoridade

Este design system **obedece** ao [`brand/`](../../brand/README.md) e não pode contradizê-lo.
A cor da marca, a regra de texto branco sobre o roxo e o logo tricolor nascem lá; aqui só são
aplicados a um canvas de 1920 × 1080.

## O que é específico de apresentação

- **O canvas é fixo.** Um slide tem exatamente 1920 × 1080 px. Não existe "rolar a página",
  não existe mobile: o que não cabe vira outro slide.
- **A tipografia é de projeção**, não de leitura de perto. O corpo começa em 24–28px porque a
  pessoa está a metros da tela — os 16px do e-mail seriam ilegíveis.
- **O roxo é campo de cor**, não detalhe: capa, fecho, plataforma e divisor são slides roxos
  inteiros, com texto branco. Os slides de módulo são claros, e os cards brancos estruturam.
- **Pode usar CSS moderno.** Flex, grid, `var()`, degradê, `backdrop-filter` — nada disso passa
  em cliente de e-mail, e tudo isso passa num navegador. As restrições de
  `design-system/newsletter/guidelines/email-compat.md` **não valem aqui**.

## Slides

A biblioteca: os 12 modelos da *Apresentação Comercial 2026* (Figma), mais dois derivados das
mesmas peças. Cada arquivo é um `<style>` + um `<section class="slide">` completo — **se copia**
para dentro de `templates/apresentacao/base.html`, não se edita aqui. Tokens:
[`tokens.md`](tokens.md). Canvas, ritmo e QA: [`guidelines/`](guidelines/).

Os modelos já vêm com o **texto aprovado** do deck comercial (números oficiais, "o Optimall").
Num deck comercial padrão, boa parte fica como está; num deck sob medida, troca-se o texto
mantendo o formato. Os únicos `{{PLACEHOLDER}}` são os de depoimento — depoimento só entra real.

| Arquivo | O que é | Fundo |
|---|---|---|
| `00-capa.html` | Abertura: logo, a frase da marca, a linha dos módulos | Roxo |
| `01-numeros-clientes.html` | Os 4 números oficiais em pílulas + grade de logos de clientes | Roxo + disco claro |
| `02-problema.html` | A dor: título com destaque, texto, nuvem de ícones, faixa com o logo | Claro |
| `03-plataforma-modulos.html` | A plataforma: 4 módulos em cards ao redor do símbolo + White Label | Roxo |
| `04-modulo-notebooks.html` | Um módulo com 4 itens e três notebooks (Campanhas) | Claro |
| `05-modulo-celular-painel.html` | Um módulo com lista e painel + celular (Clube de Benefícios) | Claro |
| `06-modulo-cards-painel.html` | Um módulo com 5 cards em zigue-zague e painel (CRM & Dados) | Claro |
| `07-app-integracoes.html` | App: grade de recursos, celular na mão, coluna de integrações | Claro |
| `08-white-label.html` | White label: canais, lista e a tela com a marca do shopping | Claro 2 |
| `09-cards-complementares.html` | 3 cards de peso igual, com imagem (módulos complementares) | Claro 2 |
| `10-seguranca.html` | LGPD: título centralizado, ícones de vidro, 2 cards | Branco |
| `11-encerramento.html` | Fecho: logo, a frase da marca, contatos comerciais | Roxo |
| `12-titulo-texto.html` | *Derivado.* Uma ideia só; `titulo-texto--roxo` vira divisor de seção | Claro 2 / roxo |
| `13-citacao.html` | *Derivado.* Depoimento real de cliente | Roxo |

### Apoio e proposta comercial

Criados em 2026-12-23 com as peças do próprio sistema, sem frame no Figma. **O texto deles é
exemplo**, não é texto aprovado: troque pelo do roteiro e confirme módulo, prazo e recurso com quem
cuida do produto. O que está entre `[colchetes]` é para preencher, e o `conferir.py` acusa o que
sobrar.

| Arquivo | O que é | Fundo |
|---|---|---|
| `14-agenda.html` | O que a reunião vai cobrir, em até 5 itens | Claro |
| `15-jornada.html` | Um processo em 6 etapas, com linha tracejada | Claro |
| `16-antes-depois.html` | Comparativo: hoje e com o Optimall | Claro 2 |
| `17-quem-usa.html` | O que cada área do shopping ganha, em 6 cards | Claro |
| `18-tabela.html` | Tabela de cruzamento, com check verde | Claro 2 |
| `19-numero-unico.html` | Um número oficial, enorme | Roxo |
| `20-caso.html` | Caso real de cliente, com resultado e 3 números | Claro |
| `21-foto-disco.html` | Foto no disco + título e texto (foto local) | Claro 2 |
| `22-foto-cheia.html` | Foto inteira com card branco (foto local) | Foto |
| `23-tela-anotada.html` | O painel num notebook, com 4 anotações (tela local) | Branco |
| `24-cronograma.html` | Implantação em barras por semana | Roxo |
| `25-capa-proposta.html` | Capa de proposta, com logo do cliente e validade | Roxo |
| `26-o-que-ouvimos.html` | Cada dor do cliente ligada a um módulo | Claro |
| `27-duas-frentes.html` | Dois conjuntos que se cruzam, como no símbolo | Branco |
| `28-grade-modulos.html` | Grade de 8 módulos | Claro |
| `29-ficha-modulo.html` | Ficha de um módulo, qualquer um | Claro |
| `30-fluxo-modulo.html` | Um fluxo em 4 passos, na vertical | Claro 2 |
| `31-indicadores.html` | Seis indicadores numa grade | Claro 2 |
| `32-escopo.html` | O que está incluído e o que é opcional | Claro |
| `33-grupo.html` | Um grupo e até 4 shoppings, por onda | Roxo |
| `34-pacotes.html` | Três pacotes, com um recomendado | Claro 2 |
| `35-investimento.html` | Total mensal, condições e composição | Claro |
| `36-proximos-passos.html` | Quatro passos e o contato do consultor | Roxo |

**Ordem de uma proposta:** `25-capa-proposta` → `14-agenda` → `26-o-que-ouvimos` → `01-numeros-clientes` →
`27-duas-frentes` → `29-ficha-modulo` (um por módulo) → `32-escopo` → `24-cronograma` → `35-investimento` →
`36-proximos-passos` → `11-encerramento`. Para grupo, `33-grupo` entra depois do escopo; `34-pacotes`
entra no lugar do escopo quando o cliente ainda vai escolher.

## Como escolher

Pelo **formato da informação**, não pela vontade de variar:

| A informação é… | Slide |
|---|---|
| A abertura | `00-capa` |
| Prova em número e em logo de cliente | `01-numeros-clientes` |
| O problema do shopping | `02-problema` |
| A plataforma inteira em uma tela | `03-plataforma-modulos` |
| Um módulo com poucos itens e o produto em tela grande | `04-modulo-notebooks` |
| Um módulo com lista e painel + app | `05-modulo-celular-painel` |
| Um módulo com 5 recursos que merecem card | `06-modulo-cards-painel` |
| O app e o que ele integra | `07-app-integracoes` |
| A marca do cliente no produto | `08-white-label` |
| Três coisas de peso igual | `09-cards-complementares` |
| Segurança, conformidade, confiança | `10-seguranca` |
| Uma frase que precisa pousar / mudança de assunto | `12-titulo-texto` (roxo = divisor) |
| Uma prova em pessoa | `13-citacao` |
| O pedido e o contato | `11-encerramento` |
| O que a reunião vai cobrir | `14-agenda` |
| Um processo com etapas | `15-jornada` (6, horizontal) · `30-fluxo-modulo` (4, vertical) |
| Duas situações lado a lado | `16-antes-depois` |
| O ganho de cada área | `17-quem-usa` |
| Um cruzamento de linhas e colunas | `18-tabela` |
| Um número que precisa ficar na cabeça | `19-numero-unico` |
| Um resultado de cliente | `20-caso` |
| O produto no lugar em que é usado | `21-foto-disco` · `22-foto-cheia` · `23-tela-anotada` |
| Prazo | `24-cronograma` |
| Uma proposta com preço | `25` a `36`, na ordem acima |

Os slides de módulo (`04`–`07`) servem para **qualquer** módulo: troca-se a tag, o título, o
texto, os itens e a imagem de produto. Dois seguidos do mesmo tipo são aceitáveis; cinco não.

Se o conteúdo pedir um formato que não está aqui, é proposta — ver `/apresentacao-optimall` §5.

## Imagens

Os modelos referenciam `assets/<arquivo>`. Na montagem, copiar de `brand/assets/`
(`produto/`, `clientes/`, `parceiros/`, `grafismos/`, `fotos/`) para `saida/<slug>/assets/` —
achatado, só o nome do arquivo. O deck precisa abrir sozinho se alguém mandar a pasta.

`produto/` (telas do painel e do app) e `fotos/` (fotos de banco) **não vêm com o padrão**:
ficam numa pasta local, entregue por quem cuida do repositório. Os slides `03` a `09` e `23`
usam telas; `21` e `22` usam fotos.

## Logo e ícones

- Logo: os `<symbol>` do template — branco sobre roxo, colorido sobre claro. Nunca PNG, nunca
  `filter`, nunca recolorir.
- Ícones: HugeIcons bulk, inline, em `currentColor`. Biblioteca em `brand/assets/icones-ui/`;
  trocar pelo glifo do assunto mantendo `currentColor`.

## Alterar isto

Só maintainer. Ver [`docs/governanca.md`](../../docs/governanca.md).
